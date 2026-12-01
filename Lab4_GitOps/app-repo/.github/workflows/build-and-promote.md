# GitHub Actions 빌드 · 승격 워크플로 설명 (`build-and-promote.yml`)

이 문서는 `.github/workflows/build-and-promote.yml`의 구조와 각 설정·단계의 역할을 정리한 문서입니다.

---

## 1. 이 워크플로의 역할 — GitOps(Pull) 방식의 CI 마지막 단계

`ci.yml`이 **코드를 검사**한다면, 이 워크플로는 검사를 통과한 코드를 **배포 가능한 이미지로 만들고, 배포 요청(PR)을 올리는 것**까지만 합니다.

- **하는 일**: 이미지 빌드 → `ghcr.io`에 push → Config 저장소(`todo-lab-config`)에 "이 이미지로 바꿔 달라"는 PR 생성
- **하지 않는 일**: 클러스터 접속, `kubectl apply`. 클러스터 자격 증명이 GitHub에 없습니다.
- **실제 배포**: PR 이 머지되면 클러스터 **안**의 Argo CD 가 Config 저장소 변경을 감지해 스스로 동기화합니다 (Pull 방식).

```mermaid
flowchart LR
    A["app 저장소<br/>main push"] --> B["build job<br/>final 이미지 빌드<br/>(test 스테이지 pytest 포함)"]
    B --> R[("ghcr.io<br/>:커밋SHA · :main")]
    B --> P["promote job<br/>newTag 수정 → PR"]
    P --> C["todo-lab-config<br/>승격 PR"]
    C -- "사람이 리뷰 · 머지" --> M["config main"]
    M -- "변경 감지 (Pull)" --> ARGO["Argo CD<br/>(클러스터 안)"]
    ARGO --> K["todo-dev / stg / prod"]
    R -. "이미지 pull" .-> K
```

### 승격 흐름 (dev → stg → prod)

| 상황 | 트리거 | build | promote |
|---|---|---|---|
| 새 코드가 main 에 들어옴 | `push` (main) | 새 이미지 빌드 · push | **dev** 승격 PR (자동) |
| dev 에서 검증한 이미지를 stg/prod 로 | 수동 실행, `target_env=stg\|prod`, `image_tag=<SHA>` | **건너뜀** | 해당 환경 승격 PR |
| 현재 커밋을 새로 빌드해 dev 로 | 수동 실행, `target_env=dev`, `image_tag` 비움 | 새 이미지 빌드 · push | dev 승격 PR |
| (거부) 새로 빌드해 stg/prod 로 | 수동 실행, `target_env=stg\|prod`, `image_tag` 비움 | **Guard 단계에서 실패** | 실행 안 됨 |

핵심 원칙은 **"한 번 빌드한 이미지를 그대로 승격"** 입니다. stg · prod 에는 새로 빌드하지 않고, dev 에서 검증된 **같은 SHA 이미지**를 올립니다. 그래야 dev 에서 확인한 것과 prod 에서 도는 것이 바이트 단위로 같습니다.

---

## 2. 워크플로 전역 설정

### `on` (트리거)
```yaml
on:
  push:
    branches: [main]
    paths: ["backend/**", "client/**", "Dockerfile", ".dockerignore", ".github/workflows/build-and-promote.yml"]
  workflow_dispatch:
    inputs:
      target_env: { type: choice, options: [dev, stg, prod], default: dev }
      image_tag:  { type: string, required: false, default: "" }
```
- `push` + `paths`: 앱 코드 · 이미지 빌드에 영향을 주는 파일이 바뀐 경우에만 실행합니다. README 수정 같은 커밋으로 불필요한 이미지 · 승격 PR 이 생기지 않습니다.
  - `ci.yml`은 `paths` 필터를 쓰지 않는데, 이 워크플로는 써도 됩니다. **필수 검사(required status check)가 아니기** 때문입니다. 필수 검사에 `paths`를 걸면 PR 이 영원히 대기하는 문제가 생깁니다.
- `workflow_dispatch`: Actions 탭의 **Run workflow** 버튼으로 수동 실행합니다.
  - `target_env`: 드롭다운(`choice`)으로 dev · stg · prod 중 선택 — 오타가 들어올 수 없습니다.
  - `image_tag`: 승격할 기존 이미지의 커밋 SHA. 비워 두면 현재 커밋을 새로 빌드합니다.

### `permissions` (권한)
```yaml
permissions: {}
```
- 워크플로 전체의 `GITHUB_TOKEN` 권한을 **모두 비우고**, 필요한 권한을 job 마다 따로 줍니다 (Lab 3 최소 권한 원칙).
  - `build`: `contents: read` + `packages: write` (ghcr.io push)
  - `promote`: `{}` — `GITHUB_TOKEN`을 아예 쓰지 않습니다.

### `concurrency` (동시성 제어)
```yaml
concurrency:
  group: build-and-promote
  cancel-in-progress: false
```
- 이 워크플로의 실행은 **한 번에 하나씩, 순서대로** 진행됩니다.
- `ci.yml`과 달리 `cancel-in-progress: false`입니다. 승격은 취소되면 안 되는 작업이기 때문입니다. main 에 커밋 두 개가 연달아 들어오면 두 번째 실행은 첫 번째가 끝날 때까지 **대기**하고, 승격 PR 도 커밋 순서대로 만들어집니다.

### `env` (공통 값)
```yaml
env:
  IMAGE: ghcr.io/cstpeace0191/todo-lab
  CONFIG_REPO: cstpeace0191/todo-lab-config
```
- `IMAGE`: 이미지 이름. Config 저장소 `kustomization.yaml`의 `images[].name`과 **정확히 같아야** 합니다 (promote 단계에서 이 이름으로 항목을 찾습니다).
- `CONFIG_REPO`: 승격 PR 을 올릴 Config 저장소.
- 실습 시 `cstpeace0191` 부분을 **자신의 GitHub 계정**으로 바꿉니다.

### 필요한 설정 (Settings → Secrets and variables → Actions)

| 이름 | 종류 | 용도 |
|---|---|---|
| `GITHUB_TOKEN` | 자동 생성 | 이 저장소 범위 토큰. ghcr.io push 에 사용 (`packages: write`) |
| `CONFIG_REPO_TOKEN` | 직접 등록하는 Secret | `todo-lab-config` **한 저장소만** 접근하는 Fine-grained PAT. 권한 Contents · Pull requests = Read and write, 만료 90일 등 |

`GITHUB_TOKEN`은 워크플로가 도는 **자기 저장소**에만 권한이 있어서 다른 저장소(`todo-lab-config`)에 push · PR 을 할 수 없습니다. 그래서 별도 PAT 가 필요합니다.

---

## 3. Job 상세 설명

### 3.1 `build` — 이미지 빌드 · push

```yaml
if: github.event_name == 'push' || inputs.image_tag == ''
```
- **실행 조건**: main push 이거나, 수동 실행에서 `image_tag`를 비운 경우. 기존 이미지를 승격할 때(`image_tag` 지정)는 빌드할 필요가 없으므로 건너뜁니다.
- **실행 환경**: `ubuntu-latest`, 제한 시간 `30분`
- **권한**: `contents: read`, `packages: write`
- **출력 (`outputs.tag`)**: 빌드한 이미지 태그(커밋 SHA)를 `promote` job 에 넘깁니다.

**실행 단계 (`steps`)**
0. **Guard (stg · prod 는 image_tag 필수)**
   ```bash
   if [ "$TARGET_ENV" != "dev" ]; then echo "::error::..."; exit 1; fi
   ```
   - build 는 "push" 또는 "`image_tag`를 비운 수동 실행" 에서만 돕니다. 이때 대상 환경이 dev 가 아니면 **dev 를 거치지 않은 새 이미지**가 stg · prod 로 올라가게 되므로, 빌드 전에 실패시킵니다.
   - build 가 실패하면 promote 도 실행되지 않으므로 승격 PR 이 생기지 않습니다. 빌드 시간도 낭비하지 않습니다.
   - push 로 실행되면 `inputs`가 비어 `TARGET_ENV=dev`이므로 항상 통과합니다.
1. **체크아웃** — `actions/checkout@<SHA> # v7.0.1`
   - `persist-credentials: false`: 토큰을 `.git/config`에 남기지 않습니다. 이후 단계에서 git push 를 하지 않으므로 필요 없습니다.
   - Action 을 태그(`@v7`)가 아닌 **커밋 SHA 로 고정**합니다. 태그는 옮겨질 수 있지만 SHA 는 바뀌지 않으므로 공급망 공격을 막습니다 (Lab 3). 뒤의 주석이 사람이 읽기 위한 버전 표시입니다.
2. **태그 결정 (`id: meta`)** — `echo "tag=${GITHUB_SHA}" >> "$GITHUB_OUTPUT"`
   - 이미지 태그 = **커밋 SHA 전체(40자)**. 같은 태그가 다른 이미지를 가리킬 일이 없는 **불변 태그**입니다.
3. **Buildx 설정** — `docker/setup-buildx-action`
4. **ghcr.io 로그인** — `docker/login-action`
   - `username: ${{ github.actor }}`, `password: ${{ secrets.GITHUB_TOKEN }}` — 위의 `packages: write` 권한으로 push 합니다.
5. **빌드 · push** — `docker/build-push-action`
   - `target: final`: `Dockerfile`의 `final` 스테이지는 `test` 스테이지(pytest)를 거칩니다. **테스트가 깨지면 이미지 자체가 만들어지지 않으므로** 승격도 일어나지 않습니다.
   - 태그 2개를 붙입니다.
     - `:<커밋SHA>` — 승격 · 롤백에 쓰는 **불변** 태그
     - `:main` — "main 의 최신" 을 가리키는 **움직이는** 태그. 사람이 확인용으로 pull 할 때 편하지만, 배포(Config 저장소)에는 쓰지 않습니다.

### 3.2 `promote` — Config 저장소에 승격 PR

```yaml
needs: build
if: ${{ !cancelled() && (needs.build.result == 'success' || (needs.build.result == 'skipped' && github.event_name == 'workflow_dispatch')) }}
```
- **실행 조건**: build 가 성공했거나, 수동 실행에서 build 를 일부러 건너뛴 경우.
  - `needs`로 연결된 job 은 기본적으로 앞 job 이 `skipped`이면 같이 건너뜁니다. `!cancelled()`를 넣어야 "build 건너뜀 + promote 실행" 이 가능합니다.
  - build 가 **실패**하면 promote 는 실행되지 않습니다.
- **실행 환경**: `ubuntu-latest`, 제한 시간 `10분`
- **권한**: `permissions: {}` — 이 job 은 `CONFIG_REPO_TOKEN`만 사용합니다.
- **환경 변수**
  ```yaml
  TARGET_ENV: ${{ inputs.target_env || 'dev' }}
  IMAGE_TAG:  ${{ inputs.image_tag || needs.build.outputs.tag }}
  ```
  - push 로 실행되면 `inputs`가 비어 있으므로 `TARGET_ENV=dev`, `IMAGE_TAG=방금 빌드한 SHA`.
  - 수동 실행이면 입력값을 쓰고, `image_tag`가 비어 있으면 방금 빌드한 SHA 를 씁니다.

**실행 단계 (`steps`)**
1. **입력 검사 (`Check inputs`)**
   ```bash
   [[ "$IMAGE_TAG" =~ ^[0-9a-f]{7,40}$ ]] || { echo "::error::..."; exit 1; }
   ```
   - 태그가 **16진수 7~40자(커밋 SHA 형식)** 인지 확인합니다. `main`, `latest` 같은 움직이는 태그나 오타를 막습니다.
   - 사람이 입력한 값이 뒤에서 브랜치 이름 · 커밋 메시지 · 셸 명령에 들어가므로, 형식을 먼저 제한해 **명령 주입**도 막습니다. 입력값을 `${{ }}`로 스크립트에 직접 넣지 않고 `env`를 거쳐 `$IMAGE_TAG`로 쓰는 것도 같은 이유입니다 (Lab 3).
2. **Config 저장소 체크아웃**
   - `repository: ${{ env.CONFIG_REPO }}`, `token: ${{ secrets.CONFIG_REPO_TOKEN }}`, `path: config` — 다른 저장소를 `config/` 폴더에 받습니다.
   - `persist-credentials: false`: PAT 를 `.git/config`에 남기지 않습니다. push 는 아래 단계에서 `gh`로 인증합니다.
3. **newTag 수정 (`Update newTag`)**
   ```bash
   F="overlays/${TARGET_ENV}/kustomization.yaml"
   N=$(yq '[.images[] | select(.name == strenv(IMAGE))] | length' "$F")
   [ "$N" != "1" ] && { echo "::error file=${F}::..."; exit 1; }
   yq -i '(.images[] | select(.name == strenv(IMAGE))).newTag = strenv(IMAGE_TAG)' "$F"
   ```
   - **이름 확인**: 먼저 `images[]` 중 `name`이 `IMAGE`와 같은 항목이 **정확히 1개**인지 셉니다. 0개면 `yq`가 아무것도 바꾸지 못해 다음 단계가 "이미 최신" 으로 오인하고 조용히 성공해 버리므로, 여기서 원인을 밝혀 실패시킵니다. `file=` 덕분에 오류가 해당 파일에 표시됩니다.
   - 대상 파일 예: `overlays/dev/kustomization.yaml`
     ```yaml
     images:
       - name: ghcr.io/cstpeace0191/todo-lab
         newTag: main        # ← 이 값을 커밋 SHA 로 바꾼다
     ```
   - `yq`(ubuntu 러너에 기본 설치)로 `images[]` 중 `name`이 `IMAGE`와 같은 항목의 `newTag`**만** 바꿉니다. 파일의 다른 내용은 건드리지 않습니다.
   - `strenv()`로 환경 변수를 읽어 YAML 식에 문자열로 안전하게 넣습니다.
   - `cat "$F"`로 바뀐 결과를 로그에 남깁니다.
4. **승격 PR 생성 (`Open pull request on Config repository`)**
   - `git status --porcelain`이 비어 있으면(이미 같은 태그) **아무것도 하지 않고 성공 종료**합니다. 같은 이미지를 두 번 승격해도 빈 PR 이 생기지 않습니다.
   - 브랜치 이름: `promote/<env>-<SHA 앞 7자>` (예: `promote/dev-ad68c66`)
   - 커밋 작성자를 `github-actions[bot]`으로 설정합니다.
   - `gh auth setup-git`: 이 step 의 `GH_TOKEN`(=`CONFIG_REPO_TOKEN`)으로 git push 를 인증합니다. 토큰이 이 step 안에서만 쓰입니다.
   - `git commit -am` → `git push` → `gh pr create`
     - 제목: `promote(dev): todo-app ad68c66`
     - 본문: 원본 커밋 링크 + "머지하면 Argo CD 가 `todo-<env>`에 동기화, 롤백은 이 PR 의 머지 커밋 revert"

---

## 4. 머지 이후 — 배포와 롤백

- **배포**: 사람이 승격 PR 을 리뷰 · 머지 → Argo CD 가 Config 저장소 main 의 변경을 감지 → 해당 네임스페이스(`todo-dev` 등)를 새 이미지로 동기화.
  - Config 저장소에 브랜치 보호(리뷰 필수)를 걸면 **prod 배포에 사람의 승인**이 자동으로 들어갑니다.
- **롤백**: 승격 PR 의 머지 커밋을 `git revert` → `newTag`가 이전 SHA 로 돌아감 → Argo CD 가 이전 이미지로 동기화.
  - 이미지를 다시 빌드할 필요가 없습니다. 이전 SHA 이미지가 ghcr.io 에 그대로 있기 때문입니다 (불변 태그의 장점).
- **이력**: "언제 · 누가 · 어떤 이미지를 · 어느 환경에" 올렸는지가 Config 저장소의 PR · 커밋 기록으로 남습니다.

---

## 5. 주의할 점 · 자주 만나는 실패

| 증상 | 원인 | 해결 |
|---|---|---|
| `denied: permission_denied` (build, push) | `packages: write` 권한 없음, 또는 패키지가 다른 저장소에 연결됨 | job 권한 확인, ghcr 패키지 설정의 *Manage Actions access* 에 이 저장소 추가 |
| 같은 SHA 로 promote 재실행 시 `git push` 거부 (구버전) | 이전 실행이 만든 `promote/<env>-<sha>` 브랜치가 남아 있음 | 현재 워크플로는 봇 브랜치를 `--force` 로 덮어쓰고, 열린 PR 이 있으면 새로 만들지 않고 그 PR 링크만 출력 |
| `Repository not found` / `Bad credentials` (promote, checkout) | `CONFIG_REPO_TOKEN` 미등록 · 만료 · 대상 저장소 미포함 | PAT 재발급 (대상: `todo-lab-config`, Contents · Pull requests 쓰기) 후 Secret 갱신 |
| `::error::image_tag 는 커밋 SHA` (promote) | `image_tag`에 `main` 등 SHA 가 아닌 값 입력 | ghcr.io 또는 dev 승격 PR 에서 SHA 를 복사해 입력 |
| `::error::stg 승격에는 dev 에서 검증한 image_tag...` (build, Guard) | stg · prod 수동 실행에서 `image_tag`를 비움 | dev 승격 PR 의 SHA 를 `image_tag`에 입력 |
| `::error file=overlays/...::images[].name 이 ... 정확히 1개여야` (promote) | `env.IMAGE`와 `kustomization.yaml`의 `images[].name`이 다르거나 중복 | 두 이름을 똑같이 맞춤 (계정명 · 저장소명 오타 확인) |
| PR 없이 "이미 `<SHA>` 입니다" 로 끝남 | 이미 그 태그로 승격되어 있음 | 정상 동작 |
| `git push` 거부 (promote) | 같은 SHA · 환경으로 재실행해 `promote/<env>-<SHA>` 브랜치가 이미 존재 | 기존 PR 을 머지 · 닫고 브랜치 삭제 후 재실행 |
| 코드를 고쳤는데 실행되지 않음 | `paths` 필터 밖의 파일만 바뀜 | 의도된 동작. 필요하면 수동 실행 |
