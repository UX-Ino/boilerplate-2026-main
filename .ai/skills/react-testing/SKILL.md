---
name: react-testing
description: React Testing Library 및 Vitest/Jest를 기반으로 한 컴포넌트 유닛 테스트 작성 스킬입니다.
metadata:
  origin: ECC-Lean
---
<!-- React 컴포넌트 단위 테스트 작성 스킬 문서 -->

# /react-testing — React 컴포넌트 테스트 작성

사용자 관점에서 React 컴포넌트가 올바르게 렌더링되고 상호작용하는지 검증하는 테스트 지침입니다.

## 테스트 작성 원칙

1. **사용자 중심 인터페이스 테스트**: 구현 세부사항(내부 훅 상태 등) 대신 렌더링된 텍스트와 버튼 동작을 테스트합니다.
2. **`screen.getByRole` 활용**: 접근성 라벨 기반 쿼리를 우선적으로 사용하여 테스트 구성을 튼튼하게 유지합니다.
3. **사용자 이벤트 시뮬레이션**: `fireEvent` 대신 `@testing-library/user-event`를 사용하여 실제 클릭 및 타이핑 흐름을 검증합니다.
