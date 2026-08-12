<!-- ECC v1.1 구축 및 Resume Protocol 의사결정 맥락 기록 -->

# ECC v1.1 Context Notes

## Decisions & Reasoning

### 1. 휘발성 대화 세션과 영속적 프로젝트 메모리의 분리
- AI 대화 세션 context는 언제든지 초기화되거나 새 창으로 시작될 수 있습니다.
- 따라서 작업 상태(Status, Current Step, Changed Files, Git State, Verification, Decisions, Blockers)는 반드시 `.ai/plans/active/{task-name}/PROGRESS.md` 파일로 관리되어야 합니다.

### 2. Resume Protocol (.ai/rules/common/resume-work.md)
- 탐색 순서 및 상태 우선순위: `IN_PROGRESS` (최우선) > `APPROVED` (시작 전) > `BLOCKED` (자동 진행 중단 후 사유 보고) > `DRAFT` (제외) > `DONE` (Archive).
- 3중 대조 알고리즘: `PLAN.md` + `PROGRESS.md` + `Git Working Tree / 실제 코드` 상태를 대조하여 미완료 Step을 판정합니다.

### 3. PROGRESS.md 갱신 시점 및 항목 제어
- 토큰 낭비를 방지하기 위해 매 소스 수정 시마다 갱신하지 않고, **"의미 있는 상태 변화(Step 완료/시작, 검증 결과 변경, Decision 결정, Blocker 발생)"** 시에만 갱신합니다.
- `Decisions` 섹션을 고정하여 대화 중 결정된 아키텍처/디자인 선택사항이 손실되지 않도록 보장합니다.

### 4. Reviewer PASS와 Archive 절차 분리
- Reviewer는 QA 검증 후 `PROGRESS.md`에 PASS/FAIL만 남깁니다.
- 사용자가 검증 결과를 최종 검수한 후 `DONE` 처리 승인을 내릴 때 비로소 에이전트가 `.ai/plans/archive/{task-name}/` 디렉토리로 이동시킵니다.
