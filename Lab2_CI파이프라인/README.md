# Lab 2 — GitHub Actions CI 파이프라인

| 덱 | 슬라이드 |
|---|---|
| 보충자료 | 84 표지 · 85 ci.yml · 86 해설 · 87 커버리지 요약 · 88 디버깅 · 89 재사용 워크플로 · 90 릴리스 · 91 필수 검사 · 92 체크리스트 |
| 강의노트 | 39 실습 2-1 (Lab 2 순서) · 40 실습 2-2 (ci.yml) · 54 과제 1 |

**목표:** 모든 PR이 사람 리뷰 전에 자동 게이트(backend 매트릭스 · client · docker, 커버리지 80%)를 통과하게 만든다.
**대상 저장소:** todo-app (Lab 1 완료: 보호된 main · CODEOWNERS · PR 템플릿, contexts 는 비어 있음)

## 파일

```
Lab2_CI파이프라인/
├── files/.github/                 ← 저장소에 그대로 복사
│   ├── workflows/
│   │   ├── ci.yml                 # backend (3.13 · 3.14) · client → docker, 커버리지 80%, Job Summary  (보충 85~87)
│   │   └── release.yml            # v*.*.* 태그 → GitHub Release 자동 생성                              (보충 90)
│   └── rulesets/main-protection.json  # (참고) 조직 단위 Rulesets — 필수 검사 4개                       (보충 19 · 91)
└── 심화/
    ├── python-test.yml            # 재사용 워크플로 (workflow_call)                                      (보충 89)
    └── ci-reusable-caller.yml     # 호출 측 (workflow_dispatch 전용 — ci.yml 과 중복 실행 방지)          (보충 89)
```

- `files/.github/workflows/ci.yml` 은 **Lab 2 단계**입니다: Action 을 태그(`@v7`)로 쓰고 워크플로 전체에 `permissions: contents: read`.
  Lab 3 에서 `Lab3_보안하드닝/files/.github/workflows/ci.yml`(= 저장소의 현재 ci.yml: SHA 고정 · `permissions: {}` · `persist-credentials: false`)로 바꿉니다. 두 파일은 그 차이만 있습니다.
- **전제 (Lab 1 `files/backend/`):** CI 는 `pip install -r requirements.txt` 만 실행하므로 `requirements.txt` 에 pytest · pytest-cov · ruff 가 있어야 하고, `spec/conftest.py` 가 있어야 합니다.
  없으면 `ruff: command not found` 로 lint 단계가 실패하거나(→ `coverage.xml` 없음 경고는 그 결과일 뿐), SQLite 테스트가 `PermissionError: '/etc/todos'` 로 실패합니다.
- ruff 규칙 · 커버리지 측정 범위는 `backend/pyproject.toml` 에 있습니다 (Lab 1 `files/`). `postgres.py` 는 측정에서 제외 → 91%.
- format 검사(`ruff format --check` · `npm run format-check`)는 기존 코드가 통과하지 못해 CI 에 넣지 않았습니다.
- **Lab 4 와의 관계:** Lab 4 에서는 `ci.yml` 을 지우고 CI · publish · promote 를 합친 `ci-build-promote-publish.yml` 로 바꿉니다. job 이름(`backend (3.13)` · `backend (3.14)` · `client` · `docker`)이 같으므로 여기서 등록하는 **필수 검사 4개는 바꿀 필요가 없습니다**. 두 파일을 같이 두면 같은 PR 에 CI 가 두 번 돌고, 이름이 같은 검사가 중복 보고됩니다.

## 실습 순서 (Git Bash, todo-app 폴더에서)

```bash
git switch main && git pull && git switch -c ci/matrix-coverage

# 1) ci.yml · release.yml 추가 (보충 85 · 90)
cp <이 폴더>/files/.github/workflows/{ci,release}.yml .github/workflows/
git add .github && git commit -m "ci: add python matrix and coverage gate"
git push -u origin HEAD && gh pr create --fill
gh pr checks --watch                       # backend (3.13) · backend (3.14) · client · docker

# 2) 일부러 실패시키기 → 로그 확인 → 수정 (보충 88)
#    backend/spec 의 assert 하나를 바꿔 push
gh run list --limit 5
gh run view <run-id> --log-failed          # 실패 step 로그만
gh run rerun <run-id> --failed

# 3) 필수 검사 4개를 main 보호에 등록 (보충 91) — 이름은 job 이름과 정확히 같아야 함
gh pr checks --json name --jq '.[].name'
P=repos/{owner}/{repo}/branches/main/protection
gh api -X POST $P/required_status_checks/contexts \
  -f 'contexts[]=backend (3.13)' -f 'contexts[]=backend (3.14)' \
  -f 'contexts[]=client' -f 'contexts[]=docker'
gh repo edit --enable-auto-merge && gh pr merge --auto --squash

# 4) 릴리스 (보충 90) — main 머지 후
git switch main && git pull
git tag v0.3.0 && git push origin v0.3.0
gh release view v0.3.0

# 5) (심화) 재사용 워크플로 · 로컬 실행 (보충 88 · 89)
cp <이 폴더>/심화/*.yml .github/workflows/
gh workflow run ci-reusable-caller.yml --ref <브랜치>
act pull_request -j backend --matrix python:3.14
```

## 확인 포인트 (강의노트 39 실습 2-1 · 보충 92)

- Checks 탭: `backend (3.13)` · `backend (3.14)` · `client` · `docker`
- 실패 PR: 병합 버튼 비활성
- `gh run view --log-failed` 로 실패 step 확인
- 실행 요약 페이지에 backend 테스트 결과(Job Summary), 아티팩트 `coverage-3.13` · `coverage-3.14`
- Releases: v0.3.0 노트 자동 생성

**과제 1 (강의노트 54):** 실패 · 성공 Actions 실행 화면과 `gh run view --log-failed` 결과를 `학번-이름-9week1.pdf` 로 제출.
