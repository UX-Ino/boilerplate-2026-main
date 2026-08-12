<!-- React 훅 사용 및 의존성 배열 가이드 문서 -->

# React Hooks 가이드라인 (React Hooks Guidelines)

## 핵심 사용 수칙

1. **훅의 기본 규칙(Rules of Hooks) 준수**
   - 훅은 오직 React 함수형 컴포넌트의 최상위(Top-level)나 커스텀 훅 내부에서만 호출합니다.
   - 조건문, 반복문, 중첩 함수 내부에서 훅을 호출하지 않습니다.

2. **의존성 배열 관리 (`useEffect`, `useCallback`, `useMemo`)**
   - `exhaustive-deps` 경고는 새로 작성하는 코드에서 가능한 한 명확히 해결하도록 유도합니다.
   - 기존 프로젝트에 수립된 lint 및 CI 검사 정책이 존재할 경우 해당 정책을 최우선으로 존중합니다.
