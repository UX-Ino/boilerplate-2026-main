<!-- 개발 워크플로우 수칙 문서 -->

# 개발 워크플로우 (Development Workflow)

## Task 생명주기 및 3-Agent 파이프라인

```text
요구사항 파악 (Planner) → PLAN.md & PROGRESS.md (DRAFT → APPROVED)
  → 최소 단위 구현 & 상태 갱신 (Implementer, IN_PROGRESS)
  → QA 검증 (Reviewer, PASS) → 최종 승인 (User, DONE) → 이관 (.ai/plans/archive/)
```

## 작업 재개 및 연속성 (Resume Workflow)

1. **Active Task 자동 감지**: "어제 하던 거 이어서 해줘" 등 요청 시 `.ai/plans/active/` 탐색.
2. **상태 판정**: `IN_PROGRESS` (우선) > `APPROVED` > `BLOCKED` (자동 진행 금지, 보고).
3. **3중 대조**: `PLAN.md` + `PROGRESS.md` + `Git Working Tree / 실제 소스` 대조 후 재개.

## 작업 진행 원칙

1. **사전 분석 우선**: 구현에 착수하기 전 기존 모듈 구조와 영향 범위를 분석합니다.
2. **의미 있는 상태 갱신**: 매 소스 수정이 아닌 Step 완료/시작, 검증, Decision, Blocker 발생 시 `PROGRESS.md`를 갱신합니다.
3. **지속적 검증**: 단계별 구현이 완료될 때마다 프로젝트 빌드 및 린트 검증 스크립트를 수행합니다.
