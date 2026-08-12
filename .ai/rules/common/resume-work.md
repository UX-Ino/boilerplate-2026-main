<!-- ECC v1.1 Resume Work Protocol (작업 연속성 및 재개 지침) -->

# Resume Work Protocol (.ai/rules/common/resume-work.md)

사용자가 세션 초기화 후 "어제 하던 거 이어서 해줘", "이 작업 계속 진행해줘" 등 작업 재개를 요청하면 새로운 계획을 생성하지 않고 기존 진행 상황을 복원하여 재개합니다.

---

## 1. 탐색 및 판정 순서

1. `.ai/plans/active/` 디렉토리를 탐색합니다.
2. Active Task의 `PROGRESS.md` 내 `Status` 항목을 확인합니다.
   - **`IN_PROGRESS`**: 최우선 재개 대상입니다.
   - **`APPROVED`**: 구현이 시작되지 않은 작업입니다. (첫 Step부터 재개합니다.)
   - **`BLOCKED`**: 자동 코드 구현을 금지합니다. Blocker 원인과 필요 조치를 사용자에게 보고하고 대기합니다.
   - **`DRAFT`**: 승인되지 않은 시안이므로 Resume 대상에서 제외합니다.
   - **`DONE`**: 검증이 완결되었으므로 `.ai/plans/archive/` 이동 대상입니다.
3. 진행 중인 작업이 여러 개 발견될 경우 임의로 하나를 선택하지 않고 사용자에게 목록을 보여주고 선택을 요청합니다.

---

## 2. 3중 상태 대조 알고리즘 (Triple Verification)

작업 재개 전 아래 3 요소를 반드시 대조하여 실제 코드 상태를 확인합니다.

1. **`PLAN.md`**: 전체 작업 단계(Step) 및 완료 기준 확인.
2. **`PROGRESS.md`**: 기록된 완료 Step, Current Step, Decisions, Blockers 확인.
3. **`Git Working Tree 및 실제 소스`**: 실제 수정된 파일, 최신 커밋, Working Tree의 uncommitted 변경사항 확인.

> **격차 발생 시 조치**: `PROGRESS.md` 기록보다 실제 소스가 더 진행되어 있다면 실제 소스 상태를 기준으로 `PROGRESS.md`를 보정하고 다음 미완료 Step부터 진행합니다.

---

## 3. 재개 브리핑 규칙

작업을 본격적으로 시작하기 직전 사용자에게 아래 서식으로 1~2줄 요약 보고를 수행합니다.

```text
[Task 재개 브리핑]
- Task: {Task Name}
- Status: IN_PROGRESS
- 진행 상태: STEP-02 완료, STEP-03 (UI 구현) 진행 예정
- 변경 파일: 2개 파일
- 검증 상태: Build NOT RUN
STEP-03부터 이어서 진행하겠습니다.
```
