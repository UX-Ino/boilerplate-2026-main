---
name: react-patterns
description: React 고유 훅 작성, 커스텀 훅 분리, 상태 끌어올리기 등 React 전용 구현 패턴 스킬입니다.
metadata:
  origin: ECC-Lean
---
<!-- React 패턴 및 훅 활용 스킬 문서 -->

# /react-patterns — React 전용 구현 패턴

React 고유의 패러다임에 적합한 가독성 높은 코드를 작성하기 위한 스킬입니다.

## 핵심 수칙

1. **비즈니스 로직 커스텀 훅 분리**: 컴포넌트 내부의 복잡한 상태 로직을 `useUser`, `useAuth` 등 커스텀 훅으로 이관합니다.
2. **props drilling 방지**: 지나치게 깊은 props 전달 구조는 Context나 전역 상태 라이브러리로 개선합니다.
3. **불변 상태 업데이트**: 배열이나 객체 상태 변경 시 항시 전개 연산자(`...`)나 불변성 도구를 사용합니다.
