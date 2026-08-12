<!-- TypeScript 전용 코딩 스타일 및 타입 시스템 규칙 문서 -->

# TypeScript 코딩 스타일 (TypeScript Coding Style)

## 타입 안정성 원칙

1. **`any` 타입 지양 및 예외 처리**
   `any` 사용을 기본적으로 피하며, 대신 `unknown`, 제네릭 또는 명시적 타입을 사용합니다. 외부 SDK 타입 미비나 마이그레이션 과정에서 `any`가 불가피한 경우 사용 사유와 범위를 주석으로 명확히 기록합니다.

2. **명확한 타입 추론 및 표기**
   복잡한 객체나 API 리턴 타입은 인터페이스(`interface`)나 타입 별칭(`type`)으로 명확히 정의합니다.

3. **Strict Mode 준수**
   `tsconfig.json`의 `strict: true` 옵션을 기본으로 준수하며, `null`과 `undefined` 처리를 철저히 합니다.
