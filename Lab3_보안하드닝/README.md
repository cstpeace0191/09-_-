# Lab 3 — GitHub Actions 보안 하드닝

| 덱 | 슬라이드 |
|---|---|
| 보충자료 | 126 표지 · 127 permissions · 128 SHA 고정 · 129 pull_request_target · 130 Dependabot · 131 CodeQL · 132 actionlint · zizmor (개념: 106 위협 모델, 107~110 permissions · Secrets · 인젝션 · 공급망, 115~124 OIDC · WIF) |
| 강의노트 | 41 실습 3-1 (Lab 3 순서) · 42 실습 3-2 (하드닝 전후) · 54 과제 2 |

**목표:** Lab 2 의 워크플로를 최소 권한 · SHA 고정 · 의존성/코드 스캔 · 워크플로 정적 검사로 하드닝한다.
**전제:** Lab 2 완료 (todo-app 에 ci.yml · release.yml, 필수 검사 4개)

## 파일

```
Lab3_보안하드닝/
├── files/.github/                 ← 저장소에 그대로 복사 (Lab 2 의 ci.yml · release.yml 을 덮어씀)
│   ├── dependabot.yml             # github-actions · pip(/backend) · npm(/client) · docker 주간 PR   (보충 130)
│   └── workflows/
│       ├── ci.yml                 # permissions: {} + job 별 contents: read · SHA 고정 · persist-credentials: false (보충 127 · 128)
│       ├── codeql.yml             # python · javascript-typescript · actions, security-extended      (보충 131)
│       ├── workflow-lint.yml      # actionlint · zizmor                                              (보충 132)
│       ├── release.yml            # permissions: {} + job 별 contents: write                         (보충 90)
│       └── python-test.yml        # 재사용 워크플로 하드닝판 (Lab 2 심화를 썼다면)                    (보충 89)
└── 예제/
    ├── injection-before.yml       # ❌ ${{ }} 를 run 에 직접 → 인젝션            (보충 109)
    ├── injection-after.yml        # ✅ env 경유
    └── pr-target-unsafe.yml       # ❌ pull_request_target + 포크 코드 실행        (보충 129, 읽기 전용)
```

`files/` 는 todo-app 저장소의 현재 파일과 같습니다. 고정한 SHA (2026-11-28 `gh api` 로 확인):

| Action | 태그 | 커밋 SHA |
|---|---|---|
| actions/checkout | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| actions/setup-python | v7.1.0 | `6d4fd22b20465ccc0f7354476588e8df7c9ca0e0` |
| actions/setup-node | v7.1.0 | `949feb2413d6458794dcd2491c4babbbce0c15c1` |
| actions/upload-artifact | v7.0.2 | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` |
| docker/setup-buildx-action | v4.4.1 | `f87e5991a6d7451dcb8d9637bfbc97413f497069` |
| docker/build-push-action | v7.4.0 | `c3c9e263c25d99ce0380d002d59b67737d91b0dc` |
| docker/login-action (Lab 4) | v4.8.0 | `8aa5831fb8d48d8f76594c7ddde61ae58019f550` |
| github/codeql-action | v4.39.5 | `915412ff23e8b7659517e607487dbeae018f2934` |
| actions/download-artifact (Lab 4) | v7.0.0 | `37930b1c2abaa49bbe596cd826c3c89aef350131` |
| google-github-actions/auth (Lab 4, GAR) | v3.0.0 | `7c6bc770dae815cd3e89ee6cdf493a5fab2cc093` |

더 새 버전은 Dependabot PR(`ci:` 접두사, Actions 는 한 PR 로 묶음)로 올립니다.

## 실습 순서 (Git Bash, todo-app 폴더에서)

```bash
git switch main && git pull && git switch -c ci/harden

# 1) 권한 최소화 + 2) SHA 고정 — 하드닝된 ci.yml · release.yml 로 교체 (보충 127 · 128)
cp <이 폴더>/files/.github/workflows/{ci,release}.yml .github/workflows/
gh api repos/actions/checkout/git/ref/tags/v7.0.1 --jq .object.sha   # SHA 직접 확인해 보기

# 저장소 기본 토큰 권한도 읽기 전용으로
gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow -f default_workflow_permissions=read

# 3) 의존성 · 코드 스캔 (보충 130 · 131)
cp <이 폴더>/files/.github/dependabot.yml .github/
cp <이 폴더>/files/.github/workflows/codeql.yml .github/workflows/

# 4) 워크플로 자체 검사 (로컬 → CI, 보충 132)
pipx run zizmor .github/workflows/
docker run --rm -v "$PWD:/repo" --workdir /repo rhysd/actionlint -color
cp <이 폴더>/files/.github/workflows/workflow-lint.yml .github/workflows/

# 5) 스크립트 인젝션 실험 (별도 브랜치): before → zizmor 경고 → after 로 수정 → 경고 0
cp <이 폴더>/예제/injection-before.yml .github/workflows/issue-title.yml
pipx run zizmor .github/workflows/issue-title.yml
cp <이 폴더>/예제/injection-after.yml  .github/workflows/issue-title.yml
pipx run zizmor .github/workflows/issue-title.yml

git add .github && git commit -m "ci: harden workflows" && git push -u origin HEAD && gh pr create --fill
```

- job 이름은 그대로이므로 Lab 2 에서 등록한 필수 검사 4개가 계속 적용됩니다.
- Windows Git Bash 에서 `docker run -v "$PWD:/repo"` 경로가 깨지면 `MSYS_NO_PATHCONV=1 docker run …` 으로 실행합니다.
- 저장소 전체에 zizmor 를 돌리면 10주차용 `claude-*.yml` 이 함께 검사됩니다. 9주차 확인은 위 파일들만 대상으로 합니다.
- **Lab 4 로 이어질 때 같은 원칙을 지킵니다** (`ci-build-promote-publish.yml`):
  - 워크플로 기본 `permissions: {}`, `packages: write` · `id-token: write`(GCP WIF) 는 **publish job 에만** 줍니다.
  - promote job 은 `GITHUB_TOKEN` 권한 없이 `CONFIG_REPO_TOKEN`(Config 저장소 `todo-lab-config_kustomize` · `todo-lab-config_helm` 만 쓰기) 만 씁니다.
  - GCP 는 서비스 계정 키(JSON) 대신 **Workload Identity Federation(OIDC)** 으로 인증합니다. provider 조건으로 `cstpeace0191/todo-lab9` 저장소에서 온 토큰만 받습니다 — Secret 에 장기 키가 남지 않습니다 (보충 115~124).
  - `workflow_dispatch` 입력 `image_tag` 는 `run:` 에 직접 넣지 않고 `env` 로 받은 뒤 `^[0-9a-f]{7,40}$` 로 검사합니다 (인젝션 방지, 예제 `injection-after.yml` 과 같은 원칙).
  - 확인: `pipx run zizmor .github/workflows/ci-build-promote-publish.yml`

## 확인 포인트 (강의노트 41 실습 3-1)

- zizmor 경고 0
- Dependabot PR 생성 확인 (Insights → Dependency graph → Dependabot)
- Security 탭 → Code scanning 결과 (python · javascript-typescript · actions)
- 인젝션 예제 수정 전후 비교

**과제 2 (강의노트 54):** zizmor 경고가 0인 화면과 변경 PR URL을 `학번-이름-9week2.pdf` 로 제출.
