# _old — 이전 Lab 4 구성 (보관용, 실습에 쓰지 않음)

| 폴더 | 내용 | 대체한 것 |
|---|---|---|
| `app-repo-workflows/` | `ci.yml` · `build-and-promote.yml`(+`.md`) — CI 와 빌드 · 승격을 두 파일로 운영하던 방식, Kustomize 전용 | `../app-repo/.github/workflows/ci-build-promote-publish.yml` (Helm · Kustomize 자동 판별) |
| `config-repo_todo-lab-config/` | 단일 Config 저장소 `todo-lab-config` — ApplicationSet `todo`, 앱 `todo-dev` · `todo-stg` · `todo-prod` (dev · stg 자동 Sync), Hook 없음 | `../config-repo-kustomize/` · `../config-repo-helm/` |

필요 없으면 이 폴더를 통째로 지워도 됩니다.
