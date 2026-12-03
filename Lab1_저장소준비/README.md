# Lab 0 · Lab 1 — 8주차 점검 · 9주차 실습 저장소 준비

| 덱 | 슬라이드 |
|---|---|
| 보충자료 | 7~8 Lab 0 (8주차 결과 점검) · 9 Lab 1 순서 · 10 clone · 11 구조 · 12 backend/src · 13 backend/spec · 14 의존성 · pyproject · 15 로컬 실행 · 16 Docker · 17 PR 템플릿 · 18 CODEOWNERS · 19 브랜치 보호 · 20 체크리스트 · 21 다음 Lab |
| 강의노트 | 36 실습 0 (Lab 0 — 8주차 연속) · 37 실습 1-1 (로컬 검증 · Docker) · 38 실습 1-2 (PR 템플릿 · CODEOWNERS · main 보호) |

**목표:** 8주차 결과(todo-app 저장소)를 점검하고, 9주차 작업 전에 로컬 검증(ruff · pytest · npm build · docker build)과 협업 규칙(PR 템플릿 · CODEOWNERS · main 보호)을 확인한다.
**대상 저장소:** `getting-started-todo-app-fastapi-claude` (8주차 저장소 그대로, 또는 Fork). 이 실습에서는 이를 본인 계정에 새 저장소 `cstpeace0191/todo-lab9` (Public) 로 올려 Lab 1~4 를 진행했습니다 — 저장소 만들기는 `../todo-lab9/GitHubRegistry-Configuration.md` 1절.

> **계정 이름 확인:** `CODEOWNERS` 의 `@<ID>`, 이후 Lab 4 의 `ghcr.io/<ID>/…` 는 **실제 GitHub 사용자 이름**이어야 합니다 (`gh api user --jq .login`). GCP 에 로그인하는 Google 계정 이름과 다를 수 있으니 섞지 않습니다. 없는 이름이면 CODEOWNERS 는 무시되고, ghcr push 는 `owner not found` 로 실패합니다.

## 파일

```
Lab1_저장소준비/files/            ← 저장소에 같은 경로로 있어야 하는 파일 (없거나 다르면 복사)
├── .github/
│   ├── pull_request_template.md  # Why · What · Verification · Agent Disclosure · Risk   (보충 17)
│   ├── CODEOWNERS                # backend · client · Dockerfile · workflows 소유자       (보충 18)
│   └── protection.json           # 리뷰 1명 · code owner · contexts []                    (보충 19)
├── backend/
│   ├── pyproject.toml            # [tool.ruff] · [tool.coverage.run] — CI 와 같은 설정     (보충 15)
│   ├── requirements.txt          # 운영 + 테스트·린트 의존성 (asyncpg · anthropic · pytest · ruff) (보충 15)
│   └── spec/conftest.py          # 테스트 DB 를 임시 폴더로 — CI 러너는 /etc/todos 에 쓸 수 없음
├── Dockerfile                    # client-build → test(pytest) → final                     (보충 16)
└── .dockerignore                                                                           (보충 16)
```

## Lab 0 — 8주차 결과 점검 (보충 7~8 · 강의노트 36 실습 0)

```bash
cd getting-started-todo-app-fastapi-claude
git switch main && git pull
git log --oneline --graph --decorate -8          # v0.1.0 → v0.2.0
gh pr list --state merged --limit 5              # #4 · #5 · #7
gh api repos/{owner}/{repo}/branches/main/protection --jq '.required_status_checks.contexts'
gh run list --workflow ci.yml --limit 3          # success (Lab 4 이후에는 ci-build-promote-publish.yml)
```

미완료 항목은 8주차 보충자료 217번 체크리스트로 보완합니다.

## Lab 1 — 9주차 준비 (보충 9~20 · 강의노트 37~38 실습 1-1 · 1-2)

```bash
# 1) 작업 브랜치 (보충 10)
git switch main && git pull && git switch -c chore/9w-setup

# 1-1) 새 저장소로 시작하는 경우 (예: todo-lab9) — 로컬 폴더를 그대로 올림
#   gh repo create <ID>/todo-lab9 --public --source=. --remote=origin --push

# 2) 백엔드 — CI 와 같은 명령 (보충 12~15)
cd backend && python -m venv .venv && source .venv/Scripts/activate   # Linux: .venv/bin/activate
pip install -r requirements.txt
ruff check .                         # pyproject 의 규칙
python -m pytest --cov               # 88 passed · 커버리지 91%
python main.py                       # http://localhost:3000/api/greeting  (Ctrl+C)

# 3) 클라이언트 (다른 터미널)
cd client && npm ci
npm run lint && npm run typecheck && npm run build

# 4) Docker 이미지 — test 스테이지의 pytest 가 실패하면 이미지가 만들어지지 않음 (보충 16)
docker build --target final -t todo-app:local .
docker run -d --name todo -p 3000:3000 todo-app:local && curl http://localhost:3000/api/greeting
docker rm -f todo

# 5) 협업 규칙 — 템플릿 · CODEOWNERS 를 files/ 와 맞추고 PR (보충 17~18)
git add .github backend/pyproject.toml backend/requirements.txt backend/spec/conftest.py && git commit -m "chore: 9주차 규칙 점검" && git push -u origin HEAD
gh pr create --fill

# 6) main 보호: 리뷰 1명 · code owner 필수 · contexts [] (보충 19) — 필수 검사는 Lab 2 에서 등록
gh api -X PUT repos/{owner}/{repo}/branches/main/protection --input .github/protection.json
git push origin main                 # → "protected branch hook declined" 면 성공
```

## 확인 포인트 · 제출 (보충 20)

- [ ] todo-app clone · 작업 브랜치
- [ ] ruff · pytest 88개 통과
- [ ] npm build · docker build 성공
- [ ] PR 템플릿 · CODEOWNERS · 보호 적용
- [ ] main 직접 push 거부 확인

**제출(보충 20):** 저장소 URL, 브랜치 보호 JSON 출력, main push 거부 메시지, pytest · docker build 결과 캡처 — 과제에는 포함되지 않으며 Lab 2 의 전제입니다.
