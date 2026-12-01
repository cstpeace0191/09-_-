# GitHub Branch Protection 설정 및 명령 해설

이 문서는 `settings/protection.json` · `settings/protection-solo.json` 의 구성 내용과, 이를 App 저장소의 `main` 브랜치에 적용하는 `gh api` 명령의 동작 및 보호 효과를 설명합니다.

| 항목 | 값 |
|---|---|
| 대상 저장소 (9주차 예시) | `cstpeace0191/todo-lab9` — 로컬 폴더 `09주차_실습자료/todo-lab9/` |
| 설정 파일 | `09주차_실습자료/settings/protection.json` (팀) · `protection-solo.json` (1인 실습) |
| 필수 검사 4개 | `backend (3.13)` · `backend (3.14)` · `client` · `docker` |

> 8주차 스크립트(`scripts/lab2_ci_protection.sh`)는 저장소 이름을 `todo-lab` 으로 씁니다. 9주차 예시 저장소는 `todo-lab9` 이므로 명령의 저장소 이름을 본인 저장소에 맞춥니다.
> Lab 1 단계에서는 필수 검사를 비운 `Lab1_저장소준비/files/.github/protection.json` (contexts `[]`) 을 쓰고, Lab 2 에서 CI 가 생긴 뒤 이 파일로 검사 4개를 등록합니다.

---

## 1. 명령어 분석

현재 폴더가 `09주차_실습자료/todo-lab9` 인 것으로 가정합니다.

```bash
ME=$(gh api user --jq .login)          # 실제 GitHub 사용자 이름 (예: cstpeace0191)
gh api -X PUT repos/$ME/todo-lab9/branches/main/protection --input ../settings/protection.json
# 혼자 실습할 때
gh api -X PUT repos/$ME/todo-lab9/branches/main/protection --input ../settings/protection-solo.json
```

- **`gh api`**: GitHub CLI(`gh`)로 GitHub REST API 엔드포인트를 직접 호출합니다.
- **`-X PUT`**: 브랜치 보호 설정을 생성하거나 **전체 덮어쓰기**합니다 (파일에 없는 항목은 해제됨).
- **`repos/$ME/todo-lab9/branches/main/protection`**:
  - 엔드포인트: `/repos/{owner}/{repo}/branches/{branch}/protection`
  - `$ME`: GitHub 사용자 이름. GCP 로그인용 Google 계정 이름과 다를 수 있으므로 `gh api user --jq .login` 으로 확인합니다.
  - 대상 브랜치: `cstpeace0191/todo-lab9` 의 기본 브랜치 **`main`**
- **`--input ../settings/protection.json`**: JSON 파일 내용을 요청 본문(Payload)으로 보냅니다. `todo-lab9` 와 `settings` 는 같은 상위 폴더(`09주차_실습자료`)에 있으므로 `../settings/` 입니다.

적용 확인:

```bash
gh api repos/$ME/todo-lab9/branches/main/protection \
  --jq '{checks: .required_status_checks.contexts, reviews: .required_pull_request_reviews.required_approving_review_count, admins: .enforce_admins.enabled}'
```

보호가 없으면 `Branch not protected (HTTP 404)` 가 나옵니다.

---

## 2. `settings/protection.json` 세부 내용 및 보호 효과

```json
{
  "required_status_checks": {
    "strict": true,
    "contexts": [
      "backend (3.13)",
      "backend (3.14)",
      "client",
      "docker"
    ]
  },
  "enforce_admins": true,
  "required_pull_request_reviews": {
    "required_approving_review_count": 1,
    "require_code_owner_reviews": true,
    "dismiss_stale_reviews": true
  },
  "restrictions": null,
  "required_linear_history": false,
  "allow_force_pushes": false,
  "allow_deletions": false,
  "required_conversation_resolution": true
}
```

### (1) `required_status_checks` (필수 상태 검사 / CI 검증)
- **`"strict": true` ("Require branches to be up to date before merging")**:
  - PR 브랜치가 `main` 의 최신 커밋을 모두 반영한 상태여야 머지할 수 있습니다.
  - 다른 PR 이 먼저 머지되었다면 내 브랜치를 최신 `main` 과 동기화(Rebase/Merge)한 뒤 CI 를 다시 통과해야 합니다.
- **`"contexts"` (필수 통과 검사 목록)** — 아래 4개 job 이 **반드시 성공**해야 머지됩니다:
  1. `backend (3.13)` · `backend (3.14)`: Python 두 버전 매트릭스에서 ruff 린트 + pytest (커버리지 80% 게이트)
  2. `client`: 프론트엔드 eslint · TypeScript 타입 검사 · 프로덕션 빌드
  3. `docker`: 멀티스테이지 이미지 빌드(test 스테이지의 pytest 포함) + 스모크 테스트
- 이름은 워크플로의 **job 이름과 정확히 같아야** 합니다. 이 이름은 Lab 2 의 `ci.yml` 과 Lab 4 의 `ci-build-promote-publish.yml` 에서 같으므로, 워크플로를 바꿔도 이 설정은 그대로 둡니다.
- 이름이 하나라도 다르면 그 검사는 영원히 "Expected — Waiting for status" 로 남아 **어떤 PR 도 머지할 수 없습니다**. 실제 이름은 `gh pr checks --json name --jq '.[].name'` 으로 확인합니다.

> 이전 버전의 이 파일은 `backend (ruff + pytest)` · `client (eslint + tsc + build)` · `docker (multi-stage build)` 를 썼습니다. 이는 상위 저장소의 `.github/workflows/ci.yml` (8주차 형식) job 이름이며, todo-lab9 의 CI 와는 맞지 않습니다.

### (2) `enforce_admins: true` (관리자 예외 배제)
- 저장소 소유자 · 관리자도 이 규칙을 **예외 없이** 적용받습니다. 직접 push · CI 없는 머지가 불가능합니다.

### (3) `required_pull_request_reviews` (풀 리퀘스트 및 코드 리뷰 강제)
- `main` 으로의 직접 push(`git push origin main`)를 막고 반드시 **Pull Request** 를 거치게 합니다.
- **`"required_approving_review_count": 1`**: 다른 사람 1명 이상의 승인(Approve)이 필요합니다.
- **`"require_code_owner_reviews": true`**: `.github/CODEOWNERS` 에 지정된 소유자의 승인이 포함되어야 합니다. CODEOWNERS 의 `@<ID>` 도 실제 GitHub 사용자 이름이어야 합니다.
- **`"dismiss_stale_reviews": true`**: 승인 후 새 커밋이 push 되면 기존 승인이 취소되어 다시 승인받아야 합니다.

### (4) `allow_force_pushes: false` (강제 푸시 차단)
- `git push --force` · `--force-with-lease` 를 막아 히스토리 덮어쓰기 · 유실을 방지합니다.

### (5) `allow_deletions: false` (브랜치 삭제 차단)
- 원격 `main` 브랜치의 실수 삭제를 막습니다.

### (6) `required_conversation_resolution: true` (리뷰 대화 해결 강제)
- 모든 리뷰 코멘트 스레드가 "Resolved" 여야 머지 버튼이 활성화됩니다.

### (7) 기타 설정
- **`"restrictions": null`**: 특정 사용자 · 팀만 push 하도록 제한하지 않습니다.
- **`"required_linear_history": false`**: Squash · Rebase 를 강제하지 않고 Merge 커밋도 허용합니다.

---

## 3. 요약: `main` 브랜치에 대해 보호하는 것

1. **직접 변경 방지**: 관리자를 포함해 `main` 에 바로 push 할 수 없습니다.
2. **불안정한 코드 유입 차단**: 필수 검사 4개(백엔드 2개 버전 · 프론트엔드 · 도커)를 통과하지 못한 코드는 머지 불가.
3. **검증되지 않은 코드 차단**: 1인 이상 승인 + CODEOWNER 승인 필요, 추가 커밋 시 재승인.
4. **히스토리 · 브랜치 보존**: 강제 push · 브랜치 삭제 차단.

---

## 4. CI/CD (Lab 4) 와의 관계

- `ci-build-promote-publish.yml` 의 publish · promote job 은 **main 에 머지된 뒤**(push 이벤트)에만 실행되므로 필수 검사에 넣지 않습니다. PR 에서는 backend · client · docker 만 돌아갑니다.
- promote job 은 App 저장소가 아니라 **Config 저장소 `todo-lab-config`** 에 승격 PR 을 엽니다. Config 저장소의 보호 규칙(필수 검사 `validate (dev)` · `validate (stg)` · `validate (prod)`)은 이 파일과 별개로 설정합니다.
- `enforce_admins: true` + 리뷰 필수 상태에서 1인 실습을 하면 본인 PR 을 본인이 승인할 수 없어 머지가 막힙니다 → 아래 `protection-solo.json` 사용.

---

## 5. 실습 참고사항 (`protection-solo.json` 과의 비교)

| 항목 | `protection.json` (팀) | `protection-solo.json` (1인) |
|---|---|---|
| 필수 검사 | 4개 | 4개 (같음) |
| `required_approving_review_count` | `1` | `0` |
| `require_code_owner_reviews` | `true` | `false` |
| 나머지 (`strict` · `enforce_admins` · force push · 삭제 차단 · 대화 해결) | 같음 | 같음 |

- 혼자 실습할 때 `protection.json` 을 쓰면 본인 PR 을 본인이 승인할 수 없어 머지가 블로킹됩니다.
- `protection-solo.json` 은 리뷰 승인 수를 `0`, 코드 오너 검토를 `false` 로 완화하되 **CI 필수 검사와 직접 push 차단은 그대로** 유지합니다.
