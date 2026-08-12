---
name: e2e-testing
description: Playwright를 기반으로 한 주요 사용자 흐름 E2E(End-to-End) 테스트 작성 스킬입니다.
metadata:
  origin: ECC-Lean
---
<!-- Playwright 기반 E2E 테스트 스킬 문서 -->

# /e2e-testing — Playwright 기반 E2E 테스트

핵심 사용자 시나리오(로그인, 결제, 대시보드 조작 등)의 End-to-End 동작을 검증하기 위한 지침입니다.

## E2E 작성 수칙

1. **Page Object Model (POM) 도입**: 페이지 단위로 선택자 및 액션을 구조화하여 UI 변경 시 유지보수성을 극대화합니다.
2. **독립적 데이터 시드**: 테스트 실행 전 시나리오에 필요한 데이터를 독립적으로 시딩(Seeding)하고 종료 후 청소합니다.
3. **Flaky Test 방지**: 하드코딩된 `waitForTimeout`을 절대 쓰지 않고 `waitForSelector`나 반응형 단증을 활용합니다.
