# Lean ECC 구축 맥락 노트 (Context Notes)

## 의사결정 사항 및 배경
- **272 Skills / 67 Agents / 92 Commands / 23 Rules 기반 선별**: 원본 ECC 자원 중 웹/TypeScript/React 개발에 필요한 핵심만 경량화(Lean ECC)하기로 결정함.
- **역할 중심 에이전트 분리**: `Antigravity #1/#2/#3` 대신 `Planner`, `Implementer`, `Reviewer` 명격을 사용하여 직관적이고 확장 가능한 체계 정립함.
- **Reviewer 직접 코드 수정 금지 규칙**: Reviewer가 발견된 이슈를 직접 고치지 않고, 명확한 정형 보고서를 작성하여 Implementer에게 수정을 위임함으로써 역할 분리를 명확히 함.
- **동적 실행 파이프라인**: 작업 규모(소형, 중형, 대형)에 따라 단축 또는 전체 3단계 루프를 선택 탑승하여 효율성을 도모함.

## 최종 완성 및 실전 검증 준비 완료
1. **`AGENTS.md` 7번 원칙과 `verification-loop` 통합**: 무조건적인 테스트/빌드 강제 문구를 "존재하는 적절한 검증 수행 및 부재 시 N/A 보고"로 통일하여 규칙 간 모순 해결.
2. **임의 외부 패키지 즉석 설치 금지 수칙 도입**: `verification-loop` 실행 시 `npx` 등을 통한 미설치 외부 모듈 즉석 설치를 금지하고 로컬 프로젝트 환경 내 검증으로 보안 및 검증 안정성 확보.
3. **Implementer의 테스트 작성 유연화**: 단순 텍스트/스타일 변경 시 매번 테스트 파일 신규 생성을 오버킬로 지정하고, 작업 위험도에 맞춰 선택적 추가/갱신하도록 완화.
4. **React Hooks 의존성 및 Lint 정책 명확화**: `react/hooks.md`에서 신규 코드의 의존성 해결을 도모하되 기존 프로젝트 lint/CI 정책을 최우선으로 따르도록 가이드를 정립함.
5. **OS 임시 메타데이터 정리**: `.DS_Store` 및 `__MACOSX` 등 비본질적 시스템 파일을 완전 청소하여 순수 Lean 템플릿 환경으로 구성.
6. **웹 SCSS 단위 및 REM mixin 적용 분리**: `coding-style.md`에서는 상대 단위 원칙을 다루고 `project-conventions.md`에서는 프로젝트 고유 `@include rem(...)` 사용 패턴을 명확히 명시. 불필요한 `mobile-first` 제약 문구를 제외하여 프로젝트 고유 SCSS mixin 패턴 준수에 집중함.

