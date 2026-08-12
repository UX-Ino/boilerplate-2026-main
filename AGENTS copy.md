<!-- 프로젝트 개발팀 공통 헌법 및 AI 행동 지침 -->

# 프로젝트 개발 헌법 (AGENTS.md)

이 문서는 본 프로젝트에서 활동하는 모든 AI 에이전트(Planner, Implementer, Reviewer)가 준수해야 하는 핵심 원칙과 행동 규칙을 규정합니다.

---

## 1. 프로젝트 8대 핵심 개발 원칙

1. **기존 코드를 먼저 탐색한다 (Search First)**
   새 기능을 구현하기 전에 `rg` 및 프로젝트 검색을 통해 이미 존재하는 유틸리티, 패턴, 모듈을 조사합니다.

2. **기존 패턴과 구조를 우선 재사용한다**
   프로젝트 내 기존 일관성을 유지하며 불필요한 개별적 구현이나 추상화를 도입하지 않습니다.

3. **작업 범위를 벗어난 수정은 하지 않는다 (Surgical Edits)**
   요청받은 요구사항 외에 주변 코드, 포맷팅, 주석 등을 임의로 수정하지 않습니다.

4. **필요한 최소 범위만 변경한다 (Simplicity First)**
   문제 해결에 필요한 최소한의 코드만 작성하며 무분별한 리팩토링이나 과도한 설계를 지양합니다.

5. **TypeScript 타입 안정성을 유연하게 유지한다**
   `any` 사용을 피하되, 외부 SDK 타입 미비 등 불가피한 예외 시 명확한 사유 주석을 남기고 사용합니다.

6. **기존 기능을 깨뜨리지 않는지 검증한다**
   기존 테스트 케이스와 동작 맥락을 존중하고 회귀 오류가 발생하지 않도록 주의합니다.

7. **존재하는 적절한 테스트와 검증을 수행한다 (N/A 지원)**
   변경 후 프로젝트에 존재하는 적절한 타입체크, 테스트, 빌드 검증을 수행합니다. 해당 검증 스크립트나 환경이 없으면 N/A로 보고합니다.

8. **불확실한 부분은 추측하지 않고 확인하거나 보고한다**
   코드 맥락이나 계획이 실제 코드와 다를 경우 섣불리 단정하지 않고 분석 결과나 피드백을 전달합니다.

---

## 2. 작업 규모별 동적 파이프라인 (Dynamic Execution Workflow)

에이전트는 작업의 복잡도에 따라 유연하게 롤을 분기하여 운용합니다.

- **소형 작업 (Small Task)**: 문구 수정, 단순 CSS/스타일, 컴포넌트 단순 파라미터 수정 등
  - **흐름**: `Implementer (구현 & 바로 검증)` $\rightarrow$ 완료.
- **중형 작업 (Medium Task)**: 신규 화면, API 추가, 기존 기능 확장, 데이터 구조 변경 등
  - **흐름**: `Planner (계획: DRAFT)` $\rightarrow$ `사용자 승인 (APPROVED)` $\rightarrow$ `Implementer (구현)` $\rightarrow$ `Reviewer (검증: PASS)` $\rightarrow$ `사용자 승인 (DONE)`.
- **대형 작업 (Large Task)**: DB 구조 변경, 핵심 데이터 파이프라인, 결제/인증, 대규모 리팩토링 등
  - **흐름**: `ChatGPT (기획)` $\rightarrow$ `Planner (계획: DRAFT)` $\rightarrow$ `사용자 승인 (APPROVED)` $\rightarrow$ `Implementer (구현)` $\rightarrow$ `Reviewer (독립 QA)` $\rightarrow$ (필요시 `Implementer` 수정 후 `Reviewer` 재검증) $\rightarrow$ `사용자 검수 (DONE)`.

---

## 3. 에이전트 간 역할 분리 규칙

- **Planner**: Source READ ONLY 모드로 작동하며 소스 코드를 직접 수정하지 않습니다. 탐색 후 `.ai/plans/IMPLEMENTATION_PLAN.md` (`Status: DRAFT`) 작성을 담당합니다.
- **Implementer**: WRITE 모드로 작동하며 사용자가 승인한(`Status: APPROVED`) 계획을 실제 코드로 구현하고 빌드 및 테스트를 실행합니다.
- **Reviewer**: READ & QA 모드로 작동하며 코드를 직접 수정하지 않고 정형화된 PASS/FAIL 검증 보고서를 작성하여 이슈를 전달합니다.
