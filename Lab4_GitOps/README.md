# Lab 4 — GitOps 실습: GKE · KIND 전개

보충자료의 **Lab 4 GitOps**(122~141번) 실습입니다. 10주차 Lab 은 5번부터 이어집니다 (Lab 5~9: Claude Code · Codex · 멀티 에이전트).

| 덱 | 슬라이드 |
|---|---|
| 보충자료 | 122 표지 · 123 순서 · 124~125 전체 그림 · 126~129 App 저장소 · CI · Secrets · 130~132 Config 저장소 · 133~135 Argo CD · 136~138 GKE · KIND · 139~140 운영 · 141 정리 (개념: 91~98 Config 저장소 · Argo CD 구조, 112~121 Argo CD 실전 예시) |
| 강의노트 | 42 실습 3-1 두 저장소 · 43 3-2 build-and-promote · 44 3-3 Secrets · 45 3-4 Config 저장소 · 46 3-5 Argo CD 설치 · 47 3-6 ApplicationSet · 48 3-7 GKE 전개 · 49 3-8 KIND 전개 · 50 3-9 GKE vs KIND · 51 3-10 배포 · 승격 · 드리프트 · 롤백 · 54 과제 3 |

**목표:** App · Config 두 저장소를 GitHub Actions(빌드 · 승격 PR)와 Argo CD(Pull · 동기화)로 배포하고, 같은 Config 를 GKE 와 KIND 에 전개한다.
**전제:** Lab 2 · 3 (필수 검사 4개 `backend (3.13)` · `backend (3.14)` · `client` · `docker`), 보충자료 05장 Secrets

## 파일

```
Lab4_GitOps/
├── app-repo/                         ← App 저장소 todo-lab9 의 Lab 4 관련 파일
│   ├── .github/workflows/
│   │   ├── ci-build-promote-publish.yml   # ★ 실제 사용: CI + publish(ghcr · GAR) + promote 를 한 파일로   (보충 127 · 128)
│   │   ├── ci-build-promote-publish.md    #   해설 · 실제 적용 과정(8절)
│   │   ├── ci.yml                         # (대안) Lab 3 의 CI 만
│   │   ├── build-and-promote.yml          # (대안) 이미지 → ghcr push → 승격 PR — ci.yml 과 두 파일로 운영할 때
│   │   └── build-and-promote.md
│   └── Dockerfile                    # client-build → test → final (테스트 실패 시 이미지 없음)
└── config-repo/                      ← Config 저장소 todo-lab-config 의 초기 상태 (newTag: main)
    ├── base/ (deployment · service · kustomization)               (보충 130 · 131)
    ├── overlays/{dev,stg,prod}/kustomization.yaml                 (보충 130 · 132)
    ├── argocd/ project.yaml · applicationset.yaml · root-app.yaml · notifications-cm.yaml  (보충 135 · 121)
    ├── .github/workflows/validate.yml · .kube-linter.yaml         # PR 마다 kubeconform · kube-linter
    └── README.md                     # 구성 이유 · Argo CD 등록 · Actions → 배포 흐름
```

- **워크플로는 하나만 씁니다.** `ci-build-promote-publish.yml` 을 쓰면 `ci.yml` · `build-and-promote.yml` 은 저장소에서 지웁니다 (같이 두면 같은 push 에 중복 실행). job 이름(`backend (3.13)` 등)이 같아서 Lab 2 의 필수 검사가 그대로 적용됩니다.
- 실제 저장소: App `../todo-lab9/` (GitHub `cstpeace0191/todo-lab9`), Config `../todo-lab-config/` (GitHub `cstpeace0191/todo-lab-config`, Private).
- 본인 계정으로 할 때 바꿀 곳: 워크플로의 `IMAGE` · `CONFIG_REPO` · `GAR_IMAGE`, overlays 의 `images[].name`, `base/deployment.yaml` 의 `image`, `argocd/*.yaml` 의 `repoURL` · `path`.

> **GitHub 계정 이름은 실제로 존재해야 합니다.** ghcr 경로 `ghcr.io/<OWNER>/…` 의 `<OWNER>` 가 GitHub 사용자 · 조직이 아니면 push 가 `owner not found` 로 실패합니다. GCP 로그인 계정(예: Google 계정)과 GitHub 계정은 서로 다를 수 있으니 섞지 않습니다.

## 01 전체 그림 · 준비물 (보충 124 · 125 · 강의노트 42)

```
 todo-lab9 (main push)
   └─ CI: test → docker build → publish ─┬─▶ ghcr.io/cstpeace0191/todo-lab:<SHA>          (GITHUB_TOKEN)
                                         ├─▶ GAR …/suntaechung-repo/todo-lab:<SHA>       (WIF, 선택)
                                         └─ promote ─▶ todo-lab-config PR "promote(dev): todo-app <SHA7>"
 todo-lab-config (PR → validate → 머지)
   └─ Argo CD (클러스터 안) ─ ApplicationSet "todo" ─┬─ todo-dev  : 자동 Sync
                                                     ├─ todo-stg  : 자동 Sync
                                                     └─ todo-prod : 수동 Sync (평일 10~18시 KST 창)
```

| 구분 | 값 (이 실습에서 쓴 실제 값 — 본인 값으로 바꿀 것) |
|---|---|
| GitHub | `cstpeace0191` · App `todo-lab9` (Public) · Config `todo-lab-config` (Private) · `gh auth login` |
| 이미지 | `ghcr.io/cstpeace0191/todo-lab:<커밋 SHA>` (+ 가변 태그 `main`) — 저장소 이름이 아니라 워크플로의 `IMAGE` 값으로 정해짐 |
| GAR (선택) | `asia-northeast3-docker.pkg.dev/ssu-agent-vertex-12345/suntaechung-repo/todo-lab` |
| GCP | 프로젝트 `ssu-agent-vertex-12345` · 리전 `asia-northeast3` |
| GKE | `suntaechung-k8s-cluster` · zone `asia-northeast3-a` · 노드 2개 (`e2-medium`) |
| KIND | Docker Desktop · 클러스터 `my-k8s` (`kind-config-2workers.yaml`: control-plane 1 + worker 2) |
| Argo CD | v3.6.1 · 네임스페이스 `argocd` |
| CLI | gcloud · kubectl · argocd · kind · docker · gh · kubeconform · kube-linter |

자세한 절차 문서 (`../todo-lab9/`):

| 문서 | 내용 |
|---|---|
| `GitHubRegistry-Configuration.md` | 저장소 생성(gh · 웹) · ghcr 패키지 Public 전환 |
| `GKE-workflow.md` | GKE 클러스터 생성 · GAR Public · Argo CD 설치(GKE) |
| `kind-workflow.md` | winget 설치 · kind `my-k8s` 생성 · Argo CD 설치(kind) |
| `ArgoCD-workflow.md` | 저장소 등록 · ApplicationSet · dev → stg → prod 승격 실제 기록 |
| `../README.md` "CI/CD 를 위한 GitHub · GCP 설정" | Secrets · Variables · WIF 설정 스크립트 |

## 02 App 저장소 · CI · Secrets (보충 126~129 · 강의노트 43~44)

1. `app-repo/.github/workflows/ci-build-promote-publish.yml` 을 App 저장소 `.github/workflows/` 에 넣고, `ci.yml` 은 지웁니다.
2. 자격 증명을 등록합니다.

| 이름 | 종류 | 용도 | 만드는 법 |
|---|---|---|---|
| `GITHUB_TOKEN` | 자동 | ghcr push (`packages: write`) | 등록 불필요 |
| `CONFIG_REPO_TOKEN` | Secret | `todo-lab-config` 에 브랜치 push · PR 생성 | Fine-grained PAT — 저장소 `todo-lab-config` 하나, **Contents · Pull requests = Read and write**, 만료 90일 등 |
| `GCP_WIF_PROVIDER` | Variable (선택) | GAR push — WIF provider 경로 | `projects/<프로젝트 번호>/locations/global/workloadIdentityPools/github/providers/github` |
| `GCP_SERVICE_ACCOUNT` | Variable (선택) | GAR push — 가장할 서비스 계정 | `gha-publisher@ssu-agent-vertex-12345.iam.gserviceaccount.com` |

```bash
gh secret set CONFIG_REPO_TOKEN -R <OWNER>/todo-lab9          # 프롬프트에 PAT 붙여넣기
gh variable set GCP_WIF_PROVIDER    -R <OWNER>/todo-lab9 -b "projects/<번호>/locations/global/workloadIdentityPools/github/providers/github"
gh variable set GCP_SERVICE_ACCOUNT -R <OWNER>/todo-lab9 -b "gha-publisher@<PROJECT_ID>.iam.gserviceaccount.com"
```

- GCP Variable 두 개가 없으면 GAR 단계는 **건너뛰고** ghcr 만 사용합니다. WIF(pool · provider · 서비스 계정 · GAR 저장소) 설정은 상위 `README.md` 의 스크립트를 따릅니다. 키 파일(JSON)은 만들지 않습니다.
- 첫 publish 후 ghcr 패키지는 **Private** 입니다. 웹에서만 Public 으로 바꿀 수 있고, 한 번 Public 으로 바꾸면 되돌릴 수 없습니다 (`GitHubRegistry-Configuration.md` 2절).
- 첫 실행 확인: `gh run watch` → publish 성공 → `gh pr list -R <OWNER>/todo-lab-config` 에 `promote(dev)` PR.

## 03 Config 저장소 (보충 130~132 · 강의노트 45)

```bash
gh repo create <OWNER>/todo-lab-config --private --clone
cp -r config-repo/. todo-lab-config/ && cd todo-lab-config
git add . && git commit -m "init config repo" && git push

kubectl kustomize overlays/dev                          # 렌더링 확인
kubectl kustomize overlays/prod | kubeconform -strict -summary
kubectl kustomize overlays/prod > /tmp/prod.yaml && kube-linter lint /tmp/prod.yaml --config .kube-linter.yaml
```

- 배포 = `overlays/<env>` 의 `newTag` 한 줄 변경 PR, 롤백 = 승격 PR 머지 커밋 revert
- 초기값 `newTag: main` → 첫 승격 PR 부터 커밋 SHA
- `images[].name` 에는 태그를 붙이지 않고, 워크플로의 `IMAGE` 와 **정확히 같아야** 합니다 — promote job 의 yq 가 이 이름과 같은 항목만 고칩니다.
- GAR 이미지로 배포하고 싶어도 `name` 은 ghcr 로 두고 **`newName`** 만 추가합니다 (`ArgoCD-workflow.md` 4-3).
- 앱은 `POSTGRES_HOST` 가 없으면 SQLite(`/data/todo.db`, emptyDir)를 쓰므로 replicas 1 · `Recreate`, Claude 분류는 `AI_CLASSIFY_ENABLED=false`.
- 왜 이렇게 구성했는지는 `config-repo/README.md` 1절.

## 04 Argo CD (보충 133~135 · 강의노트 46~47)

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

**4) Config 저장소 등록 — Private 이므로 읽기 전용 PAT 필요**

1. GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
2. Repository access: **Only select repositories** → `todo-lab-config`, Permissions: **Contents: Read-only**
3. 등록 — `--password` 를 빼면 프롬프트가 뜨고, 여기에 **GitHub 에서 만든 PAT 값(`github_pat_…`)** 을 붙여 넣습니다.

```bash
argocd repo add https://github.com/<OWNER>/todo-lab-config.git --username <OWNER>
argocd repo list                                   # STATUS: Successful
```

> CI 의 `CONFIG_REPO_TOKEN`(쓰기 권한)을 재사용하지 않습니다. Argo CD 에는 읽기만 줍니다.

```bash
# 5-A) (선택) 단일 Application — base 만 배포해 보기 (보충 134)
argocd app create fastapi-todo-app \
  --repo https://github.com/<OWNER>/todo-lab-config.git \
  --path base \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace fastapi \
  --sync-option CreateNamespace=true
argocd app sync fastapi-todo-app
argocd app delete fastapi-todo-app --yes          # 확인 후 정리 (다음 단계와 겹치지 않게)

# 5-B) AppProject · ApplicationSet — 세 환경을 한 번에 (보충 135). todo-lab-config 폴더에서
kubectl apply -f argocd/project.yaml -f argocd/applicationset.yaml
argocd app list
# todo-dev   Synced     Healthy  Auto-Prune
# todo-stg   Synced     Healthy  Auto-Prune
# todo-prod  OutOfSync  Missing  Manual        ← prod 는 사람이 Sync 할 때까지 대기
```

> 5-A 는 AppProject `default` 에서 돌고, 5-B 의 `todo` 프로젝트는 `todo-*` 네임스페이스만 허용합니다. 5-A 를 `todo` 프로젝트로 만들면 `fastapi` 네임스페이스가 거부됩니다.

## 05 클러스터 전개 — GKE · KIND (보충 136~138 · 강의노트 48~50)

### GKE

```bash
gcloud services enable container.googleapis.com --project ssu-agent-vertex-12345
gcloud container clusters create suntaechung-k8s-cluster \
  --project ssu-agent-vertex-12345 --zone asia-northeast3-a \
  --num-nodes 2 --machine-type e2-medium --disk-size 30
gcloud container clusters get-credentials suntaechung-k8s-cluster \
  --zone asia-northeast3-a --project ssu-agent-vertex-12345
kubectl config current-context        # gke_ssu-agent-vertex-12345_asia-northeast3-a_suntaechung-k8s-cluster
# Argo CD 설치(04) → 저장소 등록(04-4) → AppProject · ApplicationSet 적용(5-B)
```

- ghcr · GAR 가 Public 이면 노드가 인증 없이 받습니다. GAR 가 Private 이어도 **같은 프로젝트**면 노드 서비스 계정으로 받을 수 있습니다.
- 자세한 내용: `../todo-lab9/GKE-workflow.md`

### KIND (Windows)

```powershell
winget install -e --id Kubernetes.kind
winget install -e --id Kubernetes.kubectl
winget install -e --id argoproj.argocd           # 새 터미널을 열어야 PATH 에 잡힘

cd todo-lab9
kind create cluster --name my-k8s --config kind-config-2workers.yaml    # 컨텍스트 kind-my-k8s
kubectl get nodes                                 # control-plane 1 + worker 2 Ready
# Argo CD 설치(04) — GKE 와 같은 명령. 저장소 등록 · ApplicationSet 적용도 같음
```

- kind 노드에는 GCP · GitHub 로그인 정보가 없습니다. 이미지가 **Public** 이어야 바로 받습니다.
- Private 이면 네임스페이스마다 pull secret 이 필요합니다.
  - ghcr: `kubectl create secret docker-registry ghcr-secret --docker-server=ghcr.io --docker-username=<OWNER> --docker-password=<read:packages PAT>`
  - GAR: `--docker-server=asia-northeast3-docker.pkg.dev --docker-username=oauth2accesstoken --docker-password="$(gcloud auth print-access-token)"` (**1시간 후 만료**)
  - 또는 `docker pull <이미지:SHA>` → `kind load docker-image <이미지:SHA> --name my-k8s` (승격할 때마다 새 SHA 를 다시 적재)
- prod 의 LoadBalancer 는 kind 에서 `<pending>` 이므로 port-forward 로 확인합니다.
- 자세한 내용: `../todo-lab9/kind-workflow.md`

> **GKE · kind 를 번갈아 쓸 때:** 두 Argo CD 를 같은 `localhost:8080` 으로 port-forward 하면 CLI 세션이 다른 서버의 토큰을 써서 `invalid session: token signature is invalid` 가 납니다. 다시 `argocd login` 하거나, kind 는 `8081:443` 처럼 포트를 나눕니다. `kubectl apply` 전에는 항상 `kubectl config current-context` 를 확인합니다.

## 06 운영 — 배포 · 승격 · 드리프트 · 롤백 (보충 139~140 · 강의노트 51)

```bash
# 1) 코드 변경 → PR → CI 통과(backend · client · docker) → main 머지
git push -u origin feat/x && gh pr create --fill
gh pr merge --squash

# 2) main push → publish → todo-lab-config 에 dev PR → validate 통과 → 머지 → Argo CD 자동 Sync
gh run watch -R <OWNER>/todo-lab9
CFG=<OWNER>/todo-lab-config
gh pr list -R $CFG                                 # 여러 개 쌓였으면 최신만 머지, 나머지는 close
gh pr merge <PR번호> -R $CFG --squash --delete-branch
argocd app get todo-dev --refresh                  # Synced · 새 SHA (기본 폴링은 최대 3분)

# 3) stg · prod 승격 — dev 에서 검증한 SHA 그대로 (재빌드 없이 promote job 만 실행)
gh workflow run ci-build-promote-publish.yml -R <OWNER>/todo-lab9 --ref main -f target_env=stg  -f image_tag=<SHA>
gh workflow run ci-build-promote-publish.yml -R <OWNER>/todo-lab9 --ref main -f target_env=prod -f image_tag=<SHA>
#    → 각각 promote(stg) · promote(prod) PR → 머지
argocd app sync todo-prod                          # prod 는 PR 머지 후 사람이 Sync (승인)
argocd app wait todo-prod --health --timeout 300

# 4) 확인
argocd app list                                    # 세 환경 Synced · Healthy
kubectl port-forward -n todo-stg svc/todo-app 8082:80   # dev · stg (ClusterIP) — 별도 터미널
curl http://localhost:8082/api/greeting
kubectl get svc todo-app -n todo-prod              # GKE: EXTERNAL-IP
curl http://<EXTERNAL-IP>/api/greeting             # prod (LoadBalancer, HTTP 만)

# 5) 드리프트: 손으로 바꾸면 selfHeal 이 되돌림 (dev · stg, replicas 5 → 1)
kubectl scale deploy/todo-app -n todo-dev --replicas=5
kubectl get deploy todo-app -n todo-dev -w

# 6) 롤백: todo-lab-config 에서 승격 PR 의 머지 커밋 revert (GitHub PR 화면 Revert 버튼도 가능)
git revert <merge-SHA> && git push                 # prod 는 다시 argocd app sync todo-prod
```

**실제 진행 예 (이미지 `todo-lab:8c4095e…`)**

| 환경 | 승격 PR | 반영 | 확인 |
|---|---|---|---|
| dev | #4 (main push 로 자동 생성, 이전 #2 · #3 은 close) | 자동 Sync | port-forward → `{"greeting":"Hello world!"}` |
| stg | #5 (workflow_dispatch, 빌드 job 은 skipped) | 자동 Sync | port-forward → OK |
| prod | #6 (workflow_dispatch) | `argocd app sync todo-prod` | `http://34.64.252.42/api/greeting` → OK |

> **prod 를 브라우저로 열 때는 `http://` 를 직접 입력합니다.** Service 는 80 포트(HTTP)만 엽니다. 브라우저가 자동으로 `https://` 로 바꾸면 "This site can't be reached" 가 납니다 (port-forward 는 되는데 외부 IP 만 안 되는 경우). HTTPS 는 도메인 + Ingress + 관리형 인증서가 필요합니다.

### 트러블슈팅 (보충 140)

| 증상 | 원인 | 해결 |
|---|---|---|
| publish `owner not found` | ghcr 경로의 계정이 실제 GitHub 사용자가 아님 | `IMAGE` 를 실제 GitHub ID 로 (`ghcr.io/<OWNER>/todo-lab`) |
| GAR 단계 `Permission … denied` · WIF 인증 실패 | provider 조건의 저장소 이름 불일치 · SA 권한 누락 | provider `attribute-condition` 의 `repository`, SA 의 `workloadIdentityUser` · `artifactregistry.writer` 확인 |
| ApplicationSet CRD 누락, 컨트롤러 재시작 반복 | CRD 가 커서 일반 apply 실패 | `--server-side --force-conflicts` 로 재적용 |
| `argocd repo add` → `Write access to repository not granted` | PAT 에 `todo-lab-config` 미선택 · Contents 권한 없음 | PAT 수정 후 `argocd repo add … --upsert` |
| `argocd repo add` → `invalid session: token signature is invalid` | 다른 Argo CD 인스턴스의 CLI 세션 | `argocd login localhost:8080 …` 다시 |
| `argocd repo add --password-stdin` 오류 | 없는 옵션 | `--password` 생략 → 프롬프트 입력 |
| `argocd-cm not found` | `--core` 는 현재 네임스페이스 사용 | 기본 네임스페이스를 argocd 로 맞추거나 `argocd login` 사용 |
| 새 이미지가 반영되지 않음 | 가변 태그 `main` 은 변경 감지 불가 | 커밋 SHA 태그로 승격 |
| promote `images[].name 이 … 정확히 1개여야` · 승격 PR 이 안 생김 | overlay `images[].name` 이 `IMAGE` 와 다름 (태그 포함 · 계정 · 이미지 이름 다름) | 이름을 `ghcr.io/<OWNER>/todo-lab` 로 맞춤 (GAR 는 `newName`) |
| promote 단계 401/403 | `CONFIG_REPO_TOKEN` 만료 · 범위 누락 | PAT 재발급 (todo-lab-config, Contents · Pull requests RW) |
| `todo-prod` 가 계속 OutOfSync | prod 는 자동 Sync 없음 | `argocd app sync todo-prod` (창 밖이어도 manualSync 허용) |
| `ImagePullBackOff` · `403` / `unauthorized` | 레지스트리 Private (특히 kind) | Public 전환 · pull secret · `kind load docker-image` |
| `ImagePullBackOff` · `not found` | 해당 SHA 이미지 없음 | publish 성공 여부 확인, dev 에 배포됐던 SHA 사용 |
| prod 외부 IP 가 브라우저에서 접속 안 됨 | `https://` 로 접속 (Service 는 HTTP 만) | `http://<EXTERNAL-IP>` 직접 입력 |
| 로컬 eslint 오류 | 상위 폴더 `eslint.config.js` 를 읽음 | CI(깨끗한 checkout)는 정상, 로컬은 flat config 끄고 확인 |

데이터: SQLite + emptyDir 은 파드 재시작 시 유실 — 유지하려면 PostgreSQL(`charts/` 참고) 또는 PVC.

## 정리 (Clean-up, 보충 141)

```bash
kubectl delete applicationset todo -n argocd       # Application 3개 · 리소스 · LB 함께 삭제
kubectl get ns | grep todo-
kind delete cluster --name my-k8s                  # KIND
gcloud container clusters delete suntaechung-k8s-cluster --zone asia-northeast3-a --project ssu-agent-vertex-12345   # GKE
```

- ApplicationSet 을 남긴 채 `todo-prod` Application 만 지우면 ApplicationSet 이 다시 만듭니다. LB 비용만 줄이려면 `argocd app delete todo-prod --cascade` 후 ApplicationSet 목록에서 prod 를 뺍니다.
- GKE 는 노드 · LoadBalancer 과금을 확인합니다. PAT(`CONFIG_REPO_TOKEN`, Argo CD 읽기용) 만료 · 폐기, ghcr · GAR 의 Public 공개 여부도 정리합니다.

**과제 3 (강의노트 54):** GKE 또는 KIND 에서 ApplicationSet 동기화 → 수동 scale 드리프트 자동 복원 화면 · `git revert` 롤백 후 Synced 화면을 `학번-이름-9week3.pdf` 로 제출. 제출 후 클러스터 삭제.
