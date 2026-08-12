---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/components/**/*.ts"
  - "**/components/**/*.js"
  - "**/app/**/*.tsx"
  - "**/pages/**/*.tsx"
---
<!-- React 개발 패턴 및 컴포넌트 구조화 규칙 문서 -->

# React 디자인 패턴 (React Patterns)

## Container / Presentational 패턴 (선택적 고려)

복잡한 데이터 제어 로직과 UI 표현을 분리할 필요가 있는 경우, Container / Presentational 패턴 적용을 고려합니다. 단, 단순한 컴포넌트나 커스텀 훅 및 서버 컴포넌트가 적절한 상황에서는 이 패턴을 강제하지 않고 상황에 맞춰 유연하게 구성합니다.

```tsx
// 선택적 예시: 컨테이너 컴포넌트 - 데이터 페칭 및 상태 소유
export function UserPage({ userId }: { userId: string }) {
  const { data: user, isLoading } = useUser(userId);
  if (isLoading) return <Spinner />;
  if (!user) return <NotFound />;
  return <UserCard user={user} onSelect={handleSelect} />;
}

// 선택적 예시: 프리젠테이션 컴포넌트 - 순수 UI 표현
export function UserCard({ user, onSelect }: { user: User; onSelect: (id: string) => void }) {
  return <button onClick={() => onSelect(user.id)}>{user.name}</button>;
}
```

## 상태 위치 결정 가이드 (State Location Decision Tree)

1. 단일 컴포넌트 내부에서만 사용되는 상태 $\rightarrow$ 해당 컴포넌트 내 `useState`
2. 부모와 일부 자식 컴포넌트 간 공유 $\rightarrow$ 공통 조상으로 상태 끌어올리기 (Lifting State Up)
3. 서로 멀리 떨어진 트리에 단순 공유 (테마, 사용자 설정 등) $\rightarrow$ React Context
4. 고빈도 업데이트 및 대규모 상태 공유 $\rightarrow$ 외부 상태 관리 라이브러리 (Zustand, Jotai 등)
5. 서버 데이터 페칭 및 캐싱 $\rightarrow$ 서버 상태 전용 라이브러리 (TanStack Query, SWR 등)
