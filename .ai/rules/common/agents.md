<!-- 에이전트 운용 및 역할에 관한 공통 규칙 문서 -->

# 에이전트 운용 지침 (Agents Guidelines)

## 에이전트 운용 원칙

1. **역할 위임 및 영속 메모리 수칙**
   - 각 작업의 성격에 적합한 전용 역할(Planner, Implementer, Reviewer)에 맞추어 임무를 수행합니다.
   - 휘발성 대화창 context에 의존하지 않고 `.ai/plans/active/{task-name}/PROGRESS.md`에 영속 메모리로 작업 상태를 공유합니다.

2. **작업 연속성 (Resume Work Protocol)**
   - 재개 요청 시 `.ai/rules/common/resume-work.md` 수칙에 따라 Active Task를 탐색하고 3중 대조 후 미완료 Step부터 재개합니다.

3. **최소 변경 원칙 (Surgical Edits)**
   - 요청받은 범위 외의 주변 코드를 임의로 수정하거나 포맷팅을 변경하지 않습니다.

4. **기존 코드 탐색 우선 (Search First)**
   - 새로 작성하기 전 기존 유틸리티와 모듈을 탐색하고 재사용하며 `Decisions` 섹션에 기록합니다.

5. **검증 루프 준수**
   - 변경 적용 후 린트, 테스트 및 빌드를 수행하여 품질을 검증합니다.
