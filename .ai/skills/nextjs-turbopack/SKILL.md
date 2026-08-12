---
name: nextjs-turbopack
description: Next.js App Router 및 Turbopack 캐싱, 증분 번들링 개발 스킬입니다.
metadata:
  origin: ECC-Lean
---
<!-- Next.js 및 Turbopack 빌드 최적화 스킬 문서 -->

# /nextjs-turbopack — Next.js 최적화 가이드

Next.js App Router 및 Turbopack 개발 환경에서의 최적화 지침입니다.

## 핵심 가이드

1. **Server vs Client Component 명확화**: 기본적으로 서버 컴포넌트로 작성하고, 인터랙션(상태, 이벤트)이 필요한 경우만 `'use client'`를 적용합니다.
2. **Server Actions 활용**: 클라이언트에서 서버 API를 안전하게 호출하기 위해 Server Actions 패턴을 권장합니다.
3. **Turbopack 패스트 리로드 활용**: 모듈 분리를 정교하게 유지하여 Turbopack의 증분 번들링 속도를 최대화합니다.
