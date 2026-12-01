# 9주차 강의자료 — GitHub Actions · CI/CD · GitOps 실습

| 덱 | 파일 |
|---|---|
| 강의노트 | `../9주차_강의노트(GitHubActions-CICD-GitOps).pptx` — 06 실습 (37~51쪽), 과제 (54쪽) |
| 보충자료 | `../9주차_GitHubActions-CICD-GitOps-보충자료.pptx` — Lab 0 · 1 (6~19) · Lab 2 (53~61) · Lab 3 (62~69) · Lab 4 GitOps (122~141) |

모든 Lab 은 **8주차 실습 저장소 `getting-started-todo-app-fastapi-claude`(이하 todo-app)** 에서 이어집니다.
Lab 4 는 여기에 Config 저장소 **`todo-app-config`** 를 더합니다. 두 저장소의 실제 파일은 `../getting-started-todo-app-fastapi-claude/` · `../todo-app-config/` 에 있고,
이 폴더의 `files/` · `app-repo/` · `config-repo/` 는 그중 각 Lab 에서 다루는 파일만 골라 둔 것입니다 (경로 유지 — 저장소에 그대로 복사).

| 순서 | 폴더 | 보충자료 | 강의노트 | 저장소 | 과제 |
|---|---|---|---|---|---|
| 0 | (폴더 없음 — 명령만) | 6~7 Lab 0 | 38 실습 0-1 | todo-app 8주차 결과 점검 | — |
| 1 | `Lab1_저장소준비/` | 8~19 Lab 1 | 39 실습 0-2 | todo-app: 작업 브랜치 · 로컬 검증 · 템플릿 · 보호 | — (Lab 2 의 전제) |
| 2 | `Lab2_CI파이프라인/` | 53~61 | 40 실습 1 | todo-app | 과제 1 → `학번-이름-9week1.pdf` |
| 3 | `Lab3_보안하드닝/` | 62~69 | 41 실습 2 | todo-app | 과제 2 → `학번-이름-9week2.pdf` |
| 4 | `Lab4_GitOps/` | 122~141 | 42~51 실습 3-1 ~ 3-10 | todo-app + todo-app-config | 과제 3 → `학번-이름-9week3.pdf` |

- 각 폴더의 `README.md` 에 슬라이드 대응 · 실습 명령 · 확인 포인트 · 제출물이 있습니다. 과제 체크리스트는 `과제.md`.
- 필수 검사(contexts)는 `ci.yml` 의 job 이름과 같아야 합니다: `backend (3.13)` · `backend (3.14)` · `client` · `docker` (Lab 1 에서는 비워 두고 Lab 2 에서 등록).
- 강의노트 01장 7번 · 19번의 `taskboard-api` ci.yml 은 **개념 설명용 예시**이고, 실습은 todo-app 의 ci.yml 로 합니다.
- 보충자료 112~121번(07+ Argo CD 실전)은 `taskboard-config` 를 예로 든 개념 설명이고, 실제 따라 하는 실습은 Lab 4 GitOps 입니다.
- `.env` · `ANTHROPIC_API_KEY` · PAT 는 어떤 폴더에도 넣지 않습니다 (Secret 으로만 전달).

## 폴더 구성

```
09주차_강의자료/
├── README.md                 # 이 파일
├── 과제.md                   # 과제 1~3 과 제출 체크리스트
├── Lab1_저장소준비/
│   └── files/ .github/{pull_request_template.md, CODEOWNERS, protection.json}
│             backend/{pyproject.toml, requirements.txt} · Dockerfile · .dockerignore
├── Lab2_CI파이프라인/
│   ├── files/.github/workflows/ ci.yml (Lab 2 단계) · release.yml
│   ├── files/.github/rulesets/main-protection.json
│   └── 심화/ python-test.yml · ci-reusable-caller.yml
├── Lab3_보안하드닝/
│   ├── files/.github/dependabot.yml
│   ├── files/.github/workflows/ ci.yml · codeql.yml · workflow-lint.yml · release.yml · python-test.yml (SHA 고정)
│   └── 예제/ injection-before.yml · injection-after.yml · pr-target-unsafe.yml
├── Lab4_GitOps/
│   ├── app-repo/  .github/workflows/{ci.yml, build-and-promote.yml} · Dockerfile
│   └── config-repo/  todo-app-config 전체 (base · overlays · argocd · validate.yml)
└── 참고_이전자료/            # 이전 강의노트(GitOps_ArgoCD_Claude, 2026-11-17)용 자료 — 그대로 보존
```

## 참고_이전자료

이전 강의노트 `09주차_강의노트(GitOps_ArgoCD_Claude)_20261117_final.pptx` 에 맞춰 만든 자료입니다. 승격 방식(GitHub App · publish.yml/promote.yml)이 현재 덱과 다릅니다.
04 Claude Code · 05 Agentic CD 는 현재 9주차 덱에 없는 내용입니다(10주차 AI 코딩 에이전트 주제와 연결).

## CI/CD 를 위한 GitHub · GCP 설정

`todo-lab9/.github/workflows/ci-build-promote-publish.yml` 이 `main` 에 push 될 때 하는 일은 다음과 같습니다.

```
build/test ─▶ docker(이미지 빌드) ─▶ publish ─┬─▶ ghcr.io/cstpeace0191/todo-lab                     (GITHUB_TOKEN)
                                              └─▶ asia-northeast3-docker.pkg.dev/…/todo-lab           (GCP WIF, 선택)
                                     ─▶ promote ─▶ cstpeace0191/todo-lab-config 에 newTag 승격 PR   (CONFIG_REPO_TOKEN)
```

ghcr.io push 와 승격 PR 은 GitHub 설정만으로 동작합니다. GCP Artifact Registry(GAR) push 는 아래 GCP 설정까지 마쳐야 동작하며, 설정이 없으면 오류 없이 **건너뜁니다**.

### 사용하는 계정과 이름

| 항목 | 값 |
|---|---|
| GitHub 계정 | `cstpeace0191` — App 저장소 `todo-lab9`, Config 저장소 `todo-lab-config` (private) |
| ghcr 이미지 | `ghcr.io/cstpeace0191/todo-lab` (계정 이름이 그대로 네임스페이스가 됨) |
| GCP 프로젝트 | `ssu-agent-vertex-12345` (GCP 콘솔 로그인 계정은 GitHub 계정과 달라도 됨) |
| GAR 저장소 | `suntaechung-repo` (docker, `asia-northeast3`) |
| GCP 서비스 계정 | `gha-publisher@ssu-agent-vertex-12345.iam.gserviceaccount.com` |
| WIF pool / provider | `github` / `github` |

> ghcr 경로·저장소 URL·`CODEOWNERS` 에는 **실제로 존재하는 GitHub 사용자 이름**을 써야 합니다. 없는 이름을 쓰면 push 가 `error from registry: not_found: owner not found` 로 실패합니다.

### 1. GitHub 설정 (`cstpeace0191/todo-lab9` → Settings)

| 종류 | 이름 | 값 · 용도 |
|---|---|---|
| (자동) | `GITHUB_TOKEN` | ghcr.io push. 워크플로의 publish job 에 `packages: write` 가 있어 따로 설정할 것이 없음 |
| Secret | `CONFIG_REPO_TOKEN` | `todo-lab-config` **한 저장소만** 접근하는 Fine-grained PAT — Contents · Pull requests = Read and write, 만료 90일 권장. promote job 이 승격 PR 을 만들 때 사용 |
| Variable | `GCP_WIF_PROVIDER` | `projects/<프로젝트 번호>/locations/global/workloadIdentityPools/github/providers/github` |
| Variable | `GCP_SERVICE_ACCOUNT` | `gha-publisher@ssu-agent-vertex-12345.iam.gserviceaccount.com` |

- Secret 은 Settings → Secrets and variables → Actions → **Secrets**, 나머지 둘은 같은 화면의 **Variables** 탭에 넣습니다. WIF 값은 비밀이 아니므로 Variable 로 둡니다.
- 두 Variable 중 하나라도 비어 있으면 GAR push 단계는 건너뛰고 `vars.GCP_WIF_PROVIDER · GCP_SERVICE_ACCOUNT 가 없어 Artifact Registry push 를 건너뜁니다` 안내만 남깁니다.

### 2. GCP Workload Identity Federation(WIF) 이란

GitHub Actions 가 GCP 에 이미지를 올리려면 GCP 에 "나는 누구다" 를 증명해야 합니다. 예전에는 서비스 계정 **JSON 키 파일**을 만들어 GitHub Secret 에 넣었지만, 이 키는 만료가 없어 유출되면 누군가 계속 쓸 수 있습니다.

**WIF** 는 키 파일 없이 인증하는 방법입니다. GitHub 가 워크플로 실행마다 발급하는 **OIDC 토큰**("이 토큰은 `cstpeace0191/todo-lab9` 저장소의 이 워크플로 실행이 받았다" 는 GitHub 서명 증명서)을 GCP 가 직접 검증하고, 그 대가로 **1시간짜리 단기 토큰**을 내줍니다.

```
GitHub Actions (publish job, permissions: id-token: write)
  │ ① GitHub 에 OIDC 토큰 요청 — 안에 repository: cstpeace0191/todo-lab9 등이 담김
  ▼
GCP STS (WIF pool "github" / provider "github")
  │ ② 발급자(token.actions.githubusercontent.com) 서명 확인
  │ ③ attribute condition 검사: assertion.repository == 'cstpeace0191/todo-lab9'
  ▼
서비스 계정 gha-publisher  (roles/iam.workloadIdentityUser 로 이 저장소에만 가장 허용)
  │ ④ 1시간짜리 access token 발급
  ▼
docker login → asia-northeast3-docker.pkg.dev 에 push  (roles/artifactregistry.writer)
```

| 구성 요소 | 하는 일 |
|---|---|
| **Pool** | 외부 신원(여기서는 GitHub)을 받아들이는 묶음 |
| **Provider** | 어떤 발급자(OIDC issuer)의 토큰을 믿을지, 토큰의 어떤 값을 GCP 속성으로 옮길지(attribute mapping), 누구만 통과시킬지(attribute condition) 정함 |
| **Attribute condition** | 다른 사람의 GitHub 저장소도 같은 발급자의 토큰을 받을 수 있으므로, **반드시 내 저장소로 제한**해야 함 |
| **서비스 계정 + `workloadIdentityUser`** | 조건을 통과한 신원이 이 서비스 계정으로 행동하도록 허용 |
| **`artifactregistry.writer`** | 서비스 계정이 GAR 저장소에 이미지를 올릴 권한 (프로젝트 전체가 아니라 저장소 하나에만 부여) |

장점: GitHub 에 저장하는 비밀이 없고, 토큰은 1시간 뒤 만료되며, 다른 저장소나 PR 포크에서는 조건에 걸려 인증할 수 없습니다.

### 3. GCP 설정 명령 (최초 1회)

GCP 프로젝트에 권한이 있는 계정으로 먼저 로그인합니다 (브라우저 인증).

```bash
gcloud auth login <GCP 프로젝트 계정 이메일>
```

이어서 **Git Bash** 에서 실행합니다 (PowerShell 은 `$(...)` · `\` 줄바꿈 문법이 달라 그대로 실행되지 않음).

```bash
PROJECT_ID=ssu-agent-vertex-12345
ACCT=<GCP 프로젝트 계정 이메일>
REPO=cstpeace0191/todo-lab9
SA=gha-publisher@$PROJECT_ID.iam.gserviceaccount.com
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --account=$ACCT --format='value(projectNumber)')

# ① 필요한 API 켜기
gcloud services enable iamcredentials.googleapis.com sts.googleapis.com artifactregistry.googleapis.com \
  --project=$PROJECT_ID --account=$ACCT

# ② GAR 저장소
gcloud artifacts repositories create suntaechung-repo --repository-format=docker --location=asia-northeast3 \
  --project=$PROJECT_ID --account=$ACCT

# ③ WIF pool + provider (이 저장소만 허용)
gcloud iam workload-identity-pools create github --location=global --display-name="GitHub Actions" \
  --project=$PROJECT_ID --account=$ACCT
gcloud iam workload-identity-pools providers create-oidc github --location=global --workload-identity-pool=github \
  --issuer-uri=https://token.actions.githubusercontent.com \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository == '$REPO'" \
  --project=$PROJECT_ID --account=$ACCT

# ④ 서비스 계정과 역할 두 가지
gcloud iam service-accounts create gha-publisher --project=$PROJECT_ID --account=$ACCT
gcloud artifacts repositories add-iam-policy-binding suntaechung-repo --location=asia-northeast3 \
  --member=serviceAccount:$SA --role=roles/artifactregistry.writer \
  --project=$PROJECT_ID --account=$ACCT
gcloud iam service-accounts add-iam-policy-binding $SA --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.repository/$REPO" \
  --project=$PROJECT_ID --account=$ACCT

# ⑤ GitHub 저장소 Variable 등록 (gh auth login 으로 cstpeace0191 로그인 상태)
gh variable set GCP_WIF_PROVIDER -R $REPO -b "projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/providers/github"
gh variable set GCP_SERVICE_ACCOUNT -R $REPO -b "$SA"
```

- `ACCT` 는 셸 변수라 같은 터미널 창에서만 유지됩니다. PowerShell 에서 한 줄씩 실행할 때는 `$ACCT = "..."` 로 설정합니다.
- 이미 만든 리소스를 다시 만들면 `ALREADY_EXISTS` 오류가 나므로 그 줄은 건너뛰면 됩니다.
- 작업 뒤 원래 gcloud 계정으로 돌아가려면 `gcloud config set account <원래 계정>`.

### 4. 확인

```bash
gcloud iam workload-identity-pools providers describe github --workload-identity-pool=github --location=global \
  --project=$PROJECT_ID --account=$ACCT --format='yaml(attributeCondition,attributeMapping,state)'
gcloud iam service-accounts get-iam-policy $SA --project=$PROJECT_ID --account=$ACCT
gcloud artifacts repositories get-iam-policy suntaechung-repo --location=asia-northeast3 --project=$PROJECT_ID --account=$ACCT
gh variable list -R $REPO
gh secret list -R $REPO          # CONFIG_REPO_TOKEN 이 있어야 함
```

`main` 에 push 한 뒤 Actions 의 publish job 에서 **Authenticate to Google Cloud** → **Push to Artifact Registry** 단계가 성공하면 끝입니다.

| 증상 | 원인 · 조치 |
|---|---|
| ghcr push `owner not found` | `IMAGE` 의 계정 이름이 실제 GitHub 사용자가 아님 → `ghcr.io/cstpeace0191/...` 로 맞춤 |
| GAR 단계가 skipped | `GCP_WIF_PROVIDER` · `GCP_SERVICE_ACCOUNT` Variable 누락 |
| auth 단계 `unauthorized_client` / `attribute condition` | provider 조건의 저장소 이름이 실행 중인 저장소와 다름 |
| auth 단계 `Permission 'iam.serviceAccounts.getAccessToken' denied` | `workloadIdentityUser` 바인딩의 principalSet 경로(프로젝트 **번호** · pool · 저장소) 오타 |
| push `denied: Permission ... artifactregistry.repositories.uploadArtifacts` | GAR 저장소가 없거나 `artifactregistry.writer` 미부여 |
| promote 단계 checkout 실패 | `CONFIG_REPO_TOKEN` 만료 · 권한 부족, 또는 `CONFIG_REPO` 이름 오타 |
# 09-_-
# 09-_-
