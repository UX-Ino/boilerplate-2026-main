---
name: react-performance
description: React 메모이제이션, 불필요한 리렌더링 방지, 동적 import 등 성능 최적화 스킬입니다.
metadata:
  origin: ECC-Lean
---
<!-- React 성능 최적화 스킬 문서 -->

# /react-performance — React 성능 최적화

불필요한 리렌더링을 줄이고 대규모 컴포넌트 렌더링 성능을 개선하기 위한 수칙입니다.

## 최적화 수칙

1. **상태 분리 및 국소화**: 상태가 변경될 때 영향을 받는 UI 범위를 최소화하도록 컴포넌트를 분할합니다.
2. **`useCallback` & `useMemo`**: 무거운 연산이나 자식 컴포넌트로 전달되는 콜백 함수를 적절히 메모이제이션합니다.
3. **코드 분할 (Code Splitting)**: `React.lazy`와 `Suspense`를 활용하여 비대칭 페이지 경로를 동적으로 분할 로드합니다.
