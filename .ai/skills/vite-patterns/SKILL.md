---
name: vite-patterns
description: Vite 기반 빠른 HMR, 번들 최적화 및 환경 변수 설정 스킬입니다.
metadata:
  origin: ECC-Lean
---
<!-- Vite 번들러 개발 패턴 스킬 문서 -->

# /vite-patterns — Vite 기반 개발 가이드

Vite 빌드 도구를 활용하는 프로젝트의 성능 및 개발 경험 최적화 수칙입니다.

## 핵심 가이드

1. **환경 변수 관리**: `import.meta.env.VITE_` 구문을 사용하여 프론트엔드 전용 환경 변수를 안전하게 가져옵니다.
2. **플러그인 최적화**: `@vitejs/plugin-react`를 통해 Fast Refresh를 유지하고 번들링 속도를 최적화합니다.
3. **Rollup Manual Chunks**: `vite.config.ts`에서 무거운 외부 라이브러리를 청크로 분리하여 초기 로딩 속도를 올립니다.
