## Why
<!-- 해결하는 문제와 관련 이슈: Closes #번호 (병합 시 이슈 자동 종료) -->
Closes #

## What
<!-- 핵심 변경 사항 3줄 이내 (backend · client · 배포 중 어디인지) -->

## Verification
<!-- CI 의 backend · client job 과 같은 명령 -->
cd backend && ruff check . && python -m pytest --cov --cov-fail-under=80
cd client  && npm run lint && npm run typecheck && npm run build

## Agent Disclosure
- [ ] 코딩 에이전트가 작성/보조 — 도구: (Claude Code / Codex / Copilot / 없음)
- [ ] 요청자(책임자): @

## Risk
- [ ] Breaking change 없음 (API 응답 형식 · DB 스키마)
- [ ] 워크플로 · Dockerfile 변경 없음 (있으면 CODEOWNERS 리뷰)
