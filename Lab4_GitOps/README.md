# Lab 4 — GitOps 실습: GKE · KIND 전개

보충자료 **Lab 4 GitOps**(178~199번) 실습입니다. 10주차 Lab 은 5번부터 이어집니다 (Lab 5~9: Claude Code · Codex · 멀티 에이전트).

| 덱 | 슬라이드 |
|---|---|
| 보충자료 | 178 표지 · 179 순서 · 180 두 저장소 · 181 준비물 · 182 App 구조 · 183~184 워크플로 · 185 Secrets · 186~187 Kustomize Config · 188 Helm Config · 189 승격 흐름 · 190~191 Argo CD 설치 · CLI · 192 ApplicationSet · 193 config-switch · 194 GKE · 195 KIND · 196 GKE vs KIND · 197 운영 · 198 트러블슈팅 · 199 정리 · 200~210 Kustomize 심화 (개념: 145~154 Config 저장소 · Argo CD 구조, 168~177 Argo CD 실전 예시) |
| 강의노트 | 43 실습 4-1 두 저장소 · 44 4-2 ci-build-promote-publish · 45 4-3 Secrets · 46 4-4 Config 저장소 2종 · 47 4-5 Argo CD 설치 · 48 4-6 ApplicationSet · 49 4-7 config-switch · 50 4-8 GKE 전개 · 51 4-9 KIND 전개 · 52 4-10 운영 · 54 과제 3 |

**목표:** App 저장소 하나와 Config 저장소(Kustomize · Helm 중 하나)를 GitHub Actions(빌드 · 승격 PR)와 Argo CD(Pull · 동기화)로 배포하고, 같은 Config 를 GKE 와 KIND 에 전개한다.
**전제:** Lab 2 · 3 (필수 검사 4개 `backend (3.13)` · `backend (3.14)` · `client` · `docker`), 보충자료 Secrets · OIDC(108 · 115~124)

## 파일

```
Lab4_GitOps/
├── app-repo/                         ← App 저장소 todo-lab9 의 Lab 4 관련 파일 (../todo-lab9 와 동일)
│   ├── .github/workflows/
│   │   ├── ci-build-promote-publish.yml   # ★ CI + publish(ghcr · GAR) + promote 를 한 파일로        (보충 183 · 184)
│   │   ├── ci-build-promote-publish.md    #   해설 · 실제 적용 과정
│   │   └── ci.yml.txt                     #   (비활성) Lab 2 의 ci.yml — .txt 라 실행되지 않음
│   ├── argocd/config-switch.yaml     # ApplicationSet todo-config-switch — CONFIG_REPO 에 따라 Config 저장소 전환 (보충 193)
│   └── Dockerfile                    # client-build → test(pytest) → final (테스트 실패 시 이미지 없음)
├── config-repo-kustomize/            ← Config 저장소 todo-lab-config_kustomize (../todo-lab-config_kustomize 와 동일)
│   ├── base/ (deployment · service · kustomization)                       (보충 186 · 187)
│   ├── overlays/{dev,stg,prod}/kustomization.yaml   # images[].newTag 가 승격 대상
│   ├── hooks/cleanup-previous/       # PostSync Job · ServiceAccount — stg Sync 후 dev, prod Sync 후 dev · stg 삭제
│   ├── argocd/ project · applicationset · env-cleanup-rbac · root-app · notifications-cm  (보충 192)
│   ├── .github/workflows/validate.yml · .kube-linter.yaml   # PR 마다 kustomize build → kubeconform · kube-linter
│   ├── README.md                     # 구성 이유 · Argo CD 등록 · Actions → 배포 흐름
│   └── todo-lab-config_kustomize.md  # Kustomize 동작 · 수동 Sync · 이전 단계 정리 Hook · CONFIG_REPO 전환
├── config-repo-helm/                 ← Config 저장소 todo-lab-config_helm (../todo-lab-config_helm 와 동일)
│   ├── charts/todo-app/              # Chart.yaml · values.yaml(공통 기본값) · templates/(deployment · service · cleanup-job) (보충 188)
│   ├── envs/{dev,stg,prod}/values.yaml   # image.tag 가 승격 대상
│   ├── argocd/ · .github/workflows/validate.yml · .kube-linter.yaml   # validate: helm lint → template → kubeconform · kube-linter
│   └── todo-lab-config_helm.md       # 구성 · 등록 · 흐름 · Hook · 내부 동작 · CONFIG_REPO 전환
└── _old/                             ← 이전 구성 보관 (단일 todo-lab-config · build-and-promote) — 실습에 쓰지 않음
```

- **워크플로는 `ci-build-promote-publish.yml` 하나만 씁니다.** job 이름(`backend (3.13)` 등)이 Lab 2 와 같아서 필수 검사가 그대로 적용됩니다. 옛 `ci.yml` 은 `ci.yml.txt` 로 바꿔 두었습니다 (같이 두면 같은 push 에 중복 실행).
- 실제 저장소: App `../todo-lab9/` (GitHub `cstpeace0191/todo-lab9`, Public), Config `../todo-lab-config_kustomize/` · `../todo-lab-config_helm/` (GitHub `cstpeace0191/todo-lab-config_kustomize` · `cstpeace0191/todo-lab-config_helm`, Public).
- **활성 Config 저장소는 워크플로의 `env.CONFIG_REPO` 한 줄로 정합니다** (현재 `cstpeace0191/todo-lab-config_helm`, `_kustomize` 줄은 주석). promote job 은 저장소 구조를 보고 Helm(`envs/<env>/values.yaml` 의 `.image.tag`) · Kustomize(`overlays/<env>/kustomization.yaml` 의 `images[].newTag`)를 자동 판별합니다.
- 본인 계정으로 할 때 바꿀 곳: 워크플로의 `IMAGE` · `CONFIG_REPO` · `GAR_IMAGE`, Kustomize overlays 의 `images[].name` · `base/deployment.yaml` 의 `image`, Helm `charts/todo-app/values.yaml` 의 `image.repository`, 각 `argocd/*.yaml` 의 `repoURL`, `config-switch.yaml` 의 App 저장소 `repoURL`.

> **GitHub 계정 이름은 실제로 존재해야 합니다.** ghcr 경로 `ghcr.io/<OWNER>/…` 의 `<OWNER>` 가 GitHub 사용자 · 조직이 아니면 push 가 `owner not found` 로 실패합니다. GCP 로그인 계정(예: Google 계정)과 GitHub 계정은 서로 다를 수 있으니 섞지 않습니다.

## 01 전체 그림 · 준비물 (보충 179~181 · 강의노트 43 실습 4-1)

```
 todo-lab9 (main push)
   └─ ci-build-promote-publish.yml
        check-inputs → backend (3.13 · 3.14) · client → docker (빌드 1회 · 스모크 · image.tar)
          → publish ─┬─▶ ghcr.io/cstpeace0191/todo-lab:<SHA> (+ :main)   (GITHUB_TOKEN)
                     └─▶ GAR …/suntaechung-repo/todo-lab:<SHA>          (WIF, 선택)
          → promote ─▶ CONFIG_REPO 에 PR "promote(dev): todo-app <SHA7>"  (CONFIG_REPO_TOKEN)
 Config 저장소 (_kustomize | _helm)  PR → validate → 머지
   └─ Argo CD ─ todo-config-switch → todo-config → ApplicationSet todo-<저장소>
                                                   ├─ todo-<저장소>-dev  : 자동 Sync (prune · selfHeal)
                                                   ├─ todo-<저장소>-stg  : 수동 Sync → PostSync 가 dev 삭제
                                                   └─ todo-<저장소>-prod : 수동 Sync → PostSync 가 dev · stg 삭제
```

`<저장소>` 는 `kustomize` 또는 `helm` 입니다. 네임스페이스는 어느 쪽이든 `todo-dev` · `todo-stg` · `todo-prod` 입니다.

| 구분 | 값 (이 실습에서 쓴 실제 값 — 본인 값으로 바꿀 것) |
|---|---|
| GitHub | `cstpeace0191` · App `todo-lab9` (Public) · Config `todo-lab-config_kustomize` · `todo-lab-config_helm` (Public) · `gh auth login` |
| 이미지 | `ghcr.io/cstpeace0191/todo-lab:<커밋 SHA>` (+ 가변 태그 `main`) — 저장소 이름이 아니라 워크플로의 `IMAGE` 값으로 정해짐 |
| GAR (선택) | `asia-northeast3-docker.pkg.dev/ssu-agent-vertex-12345/suntaechung-repo/todo-lab` |
| GCP | 프로젝트 `ssu-agent-vertex-12345` · 리전 `asia-northeast3` |
| GKE | `suntaechung-k8s-cluster` · zone `asia-northeast3-a` · 노드 2개 (`e2-medium`) |
| KIND | Docker Desktop · 클러스터 `my-k8s` (`kind-config-2workers.yaml`: control-plane 1 + worker 2) |
| Argo CD | v3.6.1 · 네임스페이스 `argocd` |
| CLI | gcloud · kubectl · argocd · kind · docker · gh · yq · helm · kubeconform · kube-linter |

자세한 절차 문서:

| 문서 | 내용 |
|---|---|
| `../todo-lab9/GitHubRegistry-Configuration.md` | 저장소 생성(gh · 웹) · ghcr 패키지 Public 전환 |
| `../todo-lab9/GKE-workflow.md` | GKE 클러스터 생성 · GAR Public · Argo CD 설치(GKE) |
| `../todo-lab9/kind-workflow.md` | winget 설치 · kind `my-k8s` 생성 · Argo CD 설치(kind) |
| `../todo-lab9/ArgoCD-workflow.md` | 저장소 등록 · ApplicationSet · 승격 기록 · 6절 config-switch |
| `config-repo-kustomize/README.md` · `todo-lab-config_kustomize.md` | Kustomize 구성 · 등록 · Hook(9절) · 전환(10절) |
| `config-repo-helm/todo-lab-config_helm.md` | Helm 구성 · 등록 · promote 수정(4절) · Hook(5절) · 내부 동작(6절) · 전환(7절) |
| `../README.md` "CI/CD 를 위한 GitHub · GCP 설정" | Secrets · Variables · WIF 설정 스크립트 |

## 02 App 저장소 · CI · Secrets (보충 182~185 · 강의노트 44~45 실습 4-2 · 4-3)

1. `app-repo/.github/workflows/ci-build-promote-publish.yml` 을 App 저장소 `.github/workflows/` 에 넣고, 기존 `ci.yml` 은 지우거나 `ci.yml.txt` 로 바꿉니다.
2. `env.CONFIG_REPO` 를 쓸 Config 저장소로 맞춥니다 (둘 중 한 줄만 활성).
3. 자격 증명을 등록합니다.

| 이름 | 종류 | 용도 | 만드는 법 |
|---|---|---|---|
| `GITHUB_TOKEN` | 자동 | ghcr push (publish job `packages: write`) | 등록 불필요 — 실행마다 자동 발급 · 만료 |
| `CONFIG_REPO_TOKEN` | Secret | Config 저장소에 브랜치 push · PR 생성 | Fine-grained PAT — 저장소 `todo-lab-config_kustomize` · `todo-lab-config_helm` 만, **Contents · Pull requests = Read and write**, 만료 90일 등 |
| `GCP_WIF_PROVIDER` | Variable (선택) | GAR push — WIF provider 경로 | `projects/<프로젝트 번호>/locations/global/workloadIdentityPools/github/providers/github` |
| `GCP_SERVICE_ACCOUNT` | Variable (선택) | GAR push — 가장할 서비스 계정 | `gha-publisher@ssu-agent-vertex-12345.iam.gserviceaccount.com` |

```bash
gh secret set CONFIG_REPO_TOKEN -R <OWNER>/todo-lab9          # 프롬프트에 PAT 붙여넣기
gh variable set GCP_WIF_PROVIDER    -R <OWNER>/todo-lab9 -b "projects/<번호>/locations/global/workloadIdentityPools/github/providers/github"
gh variable set GCP_SERVICE_ACCOUNT -R <OWNER>/todo-lab9 -b "gha-publisher@<PROJECT_ID>.iam.gserviceaccount.com"
```

- GCP Variable 두 개가 없으면 GAR 단계는 **건너뛰고** ghcr 만 사용합니다. 키 파일(JSON)은 만들지 않습니다.
- docker job 은 이미지를 **한 번만** 빌드해 스모크 테스트 후 `image.tar` 로 넘기고, publish 는 그 tar 를 그대로 push 합니다 (검증한 이미지 = 배포할 이미지).
- 첫 publish 후 ghcr 패키지는 **Private** 입니다. 웹에서만 Public 으로 바꿀 수 있고, 한 번 Public 으로 바꾸면 되돌릴 수 없습니다 (`GitHubRegistry-Configuration.md` 2절).
- 첫 실행 확인: `gh run watch` → publish 성공 → `gh pr list -R <CONFIG_REPO>` 에 `promote(dev)` PR.

## 03 Config 저장소 — Kustomize · Helm (보충 186~188 · 강의노트 46 실습 4-4)

둘 중 하나를 활성으로 쓰지만, config-switch 로 전환해 보려면 두 저장소를 모두 만들어 둡니다.

```bash
# Kustomize
gh repo create <OWNER>/todo-lab-config_kustomize --public --clone   # Private 이면 04-4 의 저장소 등록 필요
cp -r config-repo-kustomize/. todo-lab-config_kustomize/ && cd todo-lab-config_kustomize
git add . && git commit -m "init config repo (kustomize)" && git push
kubectl kustomize overlays/prod | kubeconform -strict -summary
kubectl kustomize overlays/prod > /tmp/prod.yaml && kube-linter lint /tmp/prod.yaml --config .kube-linter.yaml

# Helm
gh repo create <OWNER>/todo-lab-config_helm --public --clone
cp -r config-repo-helm/. todo-lab-config_helm/ && cd todo-lab-config_helm
git add . && git commit -m "init config repo (helm)" && git push
helm lint charts/todo-app -f envs/prod/values.yaml
helm template todo-app charts/todo-app -f envs/prod/values.yaml | kubeconform -strict -summary
```

| | Kustomize | Helm |
|---|---|---|
| 공통 기본값 | `base/` | `charts/todo-app/values.yaml` (`fullnameOverride: todo-app`) |
| 환경별 차이 | `overlays/<env>/kustomization.yaml` (prod: JSON patch 로 LoadBalancer · 512Mi) | `envs/<env>/values.yaml` (prod: `service.type: LoadBalancer` · 512Mi) |
| 승격 PR 이 바꾸는 줄 | `images[].newTag` | `image.tag` |
| 이전 단계 정리 Hook | `hooks/cleanup-previous` (stg: `dev`, prod: `dev stg`) | `templates/cleanup-job.yaml` · `cleanup.removeEnvs` |
| Argo CD source | `path: overlays/{{.env}}` | `path: charts/todo-app` · `releaseName: todo-app` · `valueFiles: ../../envs/{{.env}}/values.yaml` |

- 배포 = 승격 대상 한 줄 변경 PR, 롤백 = 승격 PR 머지 커밋 revert.
- Kustomize `images[].name` 에는 태그를 붙이지 않고, 워크플로의 `IMAGE` 와 **정확히 같아야** 합니다 — promote 의 yq 가 이 이름과 같은 항목만 고칩니다. GAR 이미지로 배포하려면 `name` 은 ghcr 로 두고 **`newName`** 만 추가합니다 (`ArgoCD-workflow.md` 4-3).
- 앱은 `POSTGRES_HOST` 가 없으면 SQLite(`/data/todo.db`, emptyDir)를 쓰므로 replicas 1 · `Recreate`, Claude 분류는 `AI_CLASSIFY_ENABLED=false`. non-root 10001 · 읽기 전용 루트 · readiness/liveness `/api/greeting`.
- 왜 이렇게 구성했는지는 `config-repo-kustomize/README.md` 1절 · `config-repo-helm/todo-lab-config_helm.md` 1절.

## 04 Argo CD — 설치 · 등록 · ApplicationSet · config-switch (보충 190~193 · 강의노트 47~49 실습 4-5 ~ 4-7)

```bash
# 1) 설치 — CRD가 커서 --server-side 필수
kubectl config current-context                     # 설치할 클러스터인지 먼저 확인
kubectl create namespace argocd
URL=https://raw.githubusercontent.com/argoproj/argo-cd
kubectl apply -n argocd --server-side --force-conflicts -f $URL/v3.6.1/manifests/install.yaml

# 2) 설치 확인 — 파드 7개 Running, CRD applicationsets 존재
kubectl get pods -n argocd
kubectl get crd applicationsets.argoproj.io

# 3) 접속 — 초기 admin 비밀번호 → port-forward(별도 터미널, 계속 실행) → CLI 로그인 → 비밀번호 변경
argocd admin initial-password -n argocd
kubectl port-forward svc/argocd-server -n argocd 8080:443     # UI: https://localhost:8080 (admin)
argocd login localhost:8080 --username admin --insecure
argocd account update-password
```

**4) Config 저장소 등록 — Private 일 때만 필요 (읽기 전용 PAT, 두 저장소 모두).** 이 실습의 두 Config 저장소는 Public 이라 등록 없이 Argo CD 가 clone 합니다. 본인 저장소를 Private 으로 만들었다면:

1. GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
2. Repository access: **Only select repositories** → `todo-lab-config_kustomize` · `todo-lab-config_helm`, Permissions: **Contents: Read-only**
3. 등록 — `--password` 를 빼면 프롬프트가 뜨고, 여기에 **GitHub 에서 만든 PAT 값(`github_pat_…`)** 을 붙여 넣습니다.

```bash
argocd repo add https://github.com/<OWNER>/todo-lab-config_kustomize.git --username <OWNER>
argocd repo add https://github.com/<OWNER>/todo-lab-config_helm.git      --username <OWNER>
argocd repo list                                   # STATUS: Successful
```

> CI 의 `CONFIG_REPO_TOKEN`(쓰기 권한)을 재사용하지 않습니다. Argo CD 에는 읽기만 줍니다. App 저장소 `todo-lab9` 는 Public 이라 등록이 필요 없습니다 (config-switch 가 읽음).

**5-A) 직접 적용 — 한 저장소만 쓸 때 (보충 192).** 해당 Config 저장소 폴더에서, **RBAC · Project 를 먼저** 적용합니다 (없으면 Hook 의 Job · ServiceAccount 가 막혀 stg · prod Sync 실패).

```bash
kubectl apply -f argocd/env-cleanup-rbac.yaml -f argocd/project.yaml -f argocd/applicationset.yaml
argocd app list
# todo-kustomize-dev   Synced     Healthy  Auto-Prune     ← dev 만 자동 Sync
# todo-kustomize-stg   OutOfSync  Missing  Manual
# todo-kustomize-prod  OutOfSync  Missing  Manual
```

**5-B) config-switch — `CONFIG_REPO` 로 전환할 때 (보충 193, 처음 한 번).** 5-A 와 같이 쓰지 않습니다.

```bash
# 두 Config 저장소의 argocd/ 와 todo-lab9 의 워크플로가 main 에 push 되어 있어야 함
kubectl apply -f argocd/env-cleanup-rbac.yaml      # 활성 저장소 폴더에서 (전환기는 RBAC 도 함께 배포하지만 순서 보장용)
kubectl apply -f app-repo/argocd/config-switch.yaml  # = todo-lab9/argocd/config-switch.yaml
kubectl -n argocd get applicationset,application
# todo-config-switch → todo-config(활성 저장소의 argocd/ 배포) → todo-helm 또는 todo-kustomize → 앱 3개
```

- 전환: 워크플로의 `CONFIG_REPO` 줄을 바꿔 **`todo-lab9` main 에 push** → 1분 안에 이전 저장소의 ApplicationSet · 앱 · 리소스가 삭제되고(prune + finalizer) 새 저장소의 앱 3개가 생성됩니다 (dev 자동 기동).
- 전환하면 이전 저장소의 **prod 도 삭제**됩니다 (LoadBalancer IP 해제 · emptyDir 데이터 유실). 새 prod 는 수동 Sync 이고 IP 가 새로 할당됩니다.
- Config 저장소의 `argocd/root-app.yaml`(App of Apps) 은 config-switch · Hook 과 함께 쓰지 않습니다 — selfHeal 이 Hook 이 지운 `elements` 를 되살립니다.
- 이전 구성(ApplicationSet `todo`)이 클러스터에 남아 있으면 먼저 `kubectl -n argocd delete applicationset todo` 로 지웁니다 (`ArgoCD-workflow.md` 6-5).

## 05 클러스터 전개 — GKE · KIND (보충 194~196 · 강의노트 50~51 실습 4-8 · 4-9)

### GKE

```bash
gcloud services enable container.googleapis.com --project ssu-agent-vertex-12345
gcloud container clusters create suntaechung-k8s-cluster \
  --project ssu-agent-vertex-12345 --zone asia-northeast3-a \
  --num-nodes 2 --machine-type e2-medium --disk-size 30
gcloud container clusters get-credentials suntaechung-k8s-cluster \
  --zone asia-northeast3-a --project ssu-agent-vertex-12345
kubectl config current-context        # gke_ssu-agent-vertex-12345_asia-northeast3-a_suntaechung-k8s-cluster
# Argo CD 설치(04) → 저장소 등록(04-4) → 5-A 또는 5-B
```

- ghcr · GAR 가 Public 이면 노드가 인증 없이 받습니다. GAR 가 Private 이어도 **같은 프로젝트**면 노드 서비스 계정으로 받을 수 있습니다.
- 확인: Apps `todo-config` + 3개 (dev 자동) · Pods 각 1/1 Running · prod EXTERNAL-IP 할당 · `/api/greeting` 200.
- 자세한 내용: `../todo-lab9/GKE-workflow.md`

### KIND (Windows)

```powershell
winget install -e --id Kubernetes.kind
winget install -e --id Kubernetes.kubectl
winget install -e --id argoproj.argocd           # 새 터미널을 열어야 PATH 에 잡힘

cd todo-lab9
kind create cluster --name my-k8s --config kind-config-2workers.yaml    # 컨텍스트 kind-my-k8s
kubectl get nodes                                 # control-plane 1 + worker 2 Ready
# Argo CD 설치(04) — GKE 와 같은 명령. 저장소 등록 · 5-A/5-B 도 같음
```

- kind 노드에는 GCP · GitHub 로그인 정보가 없습니다. 이미지가 **Public** 이어야 바로 받습니다.
- Private 이면 네임스페이스마다 pull secret 이 필요합니다.
  - ghcr: `kubectl create secret docker-registry ghcr-secret --docker-server=ghcr.io --docker-username=<OWNER> --docker-password=<read:packages PAT>`
  - GAR: `--docker-server=asia-northeast3-docker.pkg.dev --docker-username=oauth2accesstoken --docker-password="$(gcloud auth print-access-token)"` (**1시간 후 만료**)
  - 또는 `docker pull <이미지:SHA>` → `kind load docker-image <이미지:SHA> --name my-k8s` (승격할 때마다 새 SHA 를 다시 적재)
- prod 의 LoadBalancer 는 kind 에서 `<pending>` 이므로 port-forward 로 확인합니다.
- 자세한 내용: `../todo-lab9/kind-workflow.md`

> **GKE · kind 를 번갈아 쓸 때:** 두 Argo CD 를 같은 `localhost:8080` 으로 port-forward 하면 CLI 세션이 다른 서버의 토큰을 써서 `invalid session: token signature is invalid` 가 납니다. 다시 `argocd login` 하거나, kind 는 `8081:443` 처럼 포트를 나눕니다. `kubectl apply` 전에는 항상 `kubectl config current-context` 를 확인합니다.

## 06 운영 — 배포 · 승격 · 드리프트 · 롤백 (보충 189 · 197~198 · 강의노트 52 실습 4-10)

아래 예시는 Kustomize 저장소 기준입니다. Helm 이면 `kustomize` 를 `helm` 으로 바꿉니다.

```bash
P=todo-kustomize                                   # 앱 이름 접두사 (todo-helm)
CFG=<OWNER>/todo-lab-config_kustomize              # 활성 Config 저장소 (= CONFIG_REPO)

# 1) 코드 변경 → PR → CI 통과(backend · client · docker) → main 머지
git push -u origin feat/x && gh pr create --fill
gh pr merge --squash

# 2) main push → publish → Config 저장소에 dev PR → validate 통과 → 머지 → Argo CD 자동 Sync
gh run watch -R <OWNER>/todo-lab9
gh pr list -R $CFG                                 # 여러 개 쌓였으면 최신만 머지, 나머지는 close
gh pr merge <PR번호> -R $CFG --squash --delete-branch
argocd app get $P-dev --refresh                    # Synced · 새 SHA (기본 폴링은 최대 3분)

# 3) stg · prod 승격 — dev 에서 검증한 SHA 그대로 (재빌드 없이 check-inputs · promote 만 실행)
gh workflow run ci-build-promote-publish.yml -R <OWNER>/todo-lab9 --ref main -f target_env=stg  -f image_tag=<SHA>
#    → promote(stg) PR 머지 → stg 는 수동 Sync → 성공하면 PostSync Hook 이 dev 앱 · 리소스 삭제
argocd app sync $P-stg && argocd app wait $P-stg --health --timeout 300
gh workflow run ci-build-promote-publish.yml -R <OWNER>/todo-lab9 --ref main -f target_env=prod -f image_tag=<SHA>
#    → promote(prod) PR 머지 → 사람이 Sync (승인) → Hook 이 dev · stg 삭제
argocd app sync $P-prod && argocd app wait $P-prod --health --timeout 300

# 4) 확인
argocd app list                                    # Synced · Healthy (Hook 이 정리한 이전 단계는 목록에서 사라짐)
kubectl port-forward -n todo-dev svc/todo-app 8082:80    # dev · stg (ClusterIP) — 별도 터미널
curl http://localhost:8082/api/greeting
kubectl get svc todo-app -n todo-prod              # GKE: EXTERNAL-IP
curl http://<EXTERNAL-IP>/api/greeting             # prod (LoadBalancer, HTTP 만)

# 5) 드리프트: dev 는 selfHeal 이 Git 상태로 되돌림 (replicas 5 → 1). stg · prod 는 OutOfSync 로 표시만
kubectl scale deploy/todo-app -n todo-dev --replicas=5
kubectl get deploy todo-app -n todo-dev -w

# 6) 롤백: Config 저장소에서 승격 PR 의 머지 커밋 revert (GitHub PR 화면 Revert 버튼도 가능)
git revert <merge-SHA> && git push                 # stg · prod 는 다시 argocd app sync
```

- 승격할 때마다 이전 단계 앱이 삭제되므로 **드리프트 실험은 dev 가 떠 있을 때** 합니다. 삭제된 단계를 다시 띄우려면 활성 Config 저장소 폴더에서 `kubectl apply -f argocd/applicationset.yaml` 후 Sync 합니다 (config-switch 를 쓰면 `todo-config` 를 Refresh).
- UI 의 Delete 로는 앱이 지워지지 않습니다 — ApplicationSet 이 곧바로 다시 만듭니다. 영구 삭제는 ApplicationSet `elements` 에서 항목을 빼야 합니다 (`todo-lab-config_kustomize.md` 9-8).

**실제 진행 예 (이미지 `todo-lab:8c4095e…`)**

| 환경 | 승격 PR | 반영 | 확인 |
|---|---|---|---|
| dev | #4 (main push 로 자동 생성, 이전 #2 · #3 은 close) | 자동 Sync | port-forward → `{"greeting":"Hello world!"}` |
| stg | #5 (workflow_dispatch, 빌드 job 은 skipped) | Sync | port-forward → OK |
| prod | #6 (workflow_dispatch) | 수동 Sync | `http://34.64.252.42/api/greeting` → OK |

> **prod 를 브라우저로 열 때는 `http://` 를 직접 입력합니다.** Service 는 80 포트(HTTP)만 엽니다. 브라우저가 자동으로 `https://` 로 바꾸면 "This site can't be reached" 가 납니다. HTTPS 는 도메인 + Ingress + 관리형 인증서가 필요합니다.

> **syncWindows:** `argocd/project.yaml` 의 prod 배포 창(평일 10~18시 KST, `manualSync: true`)은 `applications: ["todo-*-prod"]` 로 `todo-kustomize-prod` · `todo-helm-prod` 모두에 적용됩니다. 창 밖이어도 사람의 수동 Sync 는 허용됩니다.

### 트러블슈팅 (보충 198)

| 증상 | 원인 | 해결 |
|---|---|---|
| publish `owner not found` | ghcr 경로의 계정이 실제 GitHub 사용자가 아님 | `IMAGE` 를 실제 GitHub ID 로 (`ghcr.io/<OWNER>/todo-lab`) |
| GAR 단계 `Permission … denied` · WIF 인증 실패 | provider 조건의 저장소 이름 불일치 · SA 권한 누락 | provider `attribute-condition` 의 `repository`, SA 의 `workloadIdentityUser` · `artifactregistry.writer` 확인 |
| ApplicationSet CRD 누락, 컨트롤러 재시작 반복 | CRD 가 커서 일반 apply 실패 | `--server-side --force-conflicts` 로 재적용 |
| `argocd repo add` → `Write access to repository not granted` | PAT 에 Config 저장소 미선택 · Contents 권한 없음 | PAT 수정 후 `argocd repo add … --upsert` |
| `argocd repo add` → `invalid session: token signature is invalid` | 다른 Argo CD 인스턴스의 CLI 세션 | `argocd login localhost:8080 …` 다시 |
| 새 이미지가 반영되지 않음 | 가변 태그 `main` 은 변경 감지 불가 | 커밋 SHA 태그로 승격 |
| promote 가 Config 저장소 구조를 못 찾음 · 승격 PR 이 안 생김 | `envs/<env>/values.yaml` · `overlays/<env>/kustomization.yaml` 둘 다 없음, 또는 Kustomize `images[].name` · Helm `image.repository` ≠ `IMAGE` | `CONFIG_REPO` 값 · 폴더 구조 · 이미지 이름 확인 |
| promote 단계 401/403 | `CONFIG_REPO_TOKEN` 만료 · 범위 누락 | PAT 재발급 (`_kustomize` · `_helm`, Contents · Pull requests RW) |
| stg · prod Sync 실패 (`Job`/`ServiceAccount` not permitted) | RBAC · AppProject 를 Config 변경보다 늦게 적용 | `env-cleanup-rbac.yaml` · `project.yaml` 먼저 apply 후 다시 Sync |
| 앱이 Degraded · 이전 단계 앱이 안 지워짐 | PostSync Hook 실패 (이미지 pull · RBAC) | `kubectl -n todo-stg logs job/cleanup-previous-envs` |
| UI 에서 Delete 한 앱이 다시 생김 | ApplicationSet 이 `elements` 대로 재생성 | `elements` 에서 항목 제거 (`todo-lab-config_kustomize.md` 9-8) |
| `CONFIG_REPO` 를 바꿨는데 전환되지 않음 | `todo-lab9` 가 아닌 저장소에 push · 새 저장소 `argocd/` 미 push | `todo-lab9` main 확인, `kubectl -n argocd get application todo-config -o yaml` |
| `ImagePullBackOff` · `403` / `unauthorized` | 레지스트리 Private (특히 kind) | Public 전환 · pull secret · `kind load docker-image` |
| `ImagePullBackOff` · `not found` | 해당 SHA 이미지 없음 | publish 성공 여부 확인, dev 에 배포됐던 SHA 사용 |
| prod 외부 IP 가 브라우저에서 접속 안 됨 | `https://` 로 접속 (Service 는 HTTP 만) | `http://<EXTERNAL-IP>` 직접 입력 |

데이터: SQLite + emptyDir 은 파드 재시작 · 앱 삭제 시 유실 — 유지하려면 PostgreSQL 또는 PVC.

## 정리 (Clean-up, 보충 199)

```bash
kubectl -n argocd delete applicationset todo-config-switch   # 5-B: todo-config → ApplicationSet → 앱 · 리소스 · LB 연쇄 삭제
kubectl -n argocd delete applicationset todo-kustomize       # 5-A: (또는 todo-helm)
kubectl get ns | grep todo-                                  # 빈 네임스페이스는 남음 → 필요하면 kubectl delete ns
kind delete cluster --name my-k8s                            # KIND
gcloud container clusters delete suntaechung-k8s-cluster --zone asia-northeast3-a --project ssu-agent-vertex-12345   # GKE
```

- GKE 는 노드 · LoadBalancer 과금을 확인합니다. PAT(`CONFIG_REPO_TOKEN`, Argo CD 읽기용) 만료 · 폐기, ghcr · GAR 의 Public 공개 여부도 정리합니다.

**과제 3 (강의노트 54):** GKE 또는 KIND 에서 ApplicationSet 동기화 → dev 수동 scale 드리프트 자동 복원 화면 · `git revert` 롤백 후 Synced 화면을 `학번-이름-9week3.pdf` 로 제출. 제출 후 클러스터 삭제.
