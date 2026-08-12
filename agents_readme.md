<!-- Lean ECC 프로젝트 디렉터리 구조 및 안내 서술 문서 -->

# Lean ECC 프로젝트 안내 (agents_readme.md)

이 문서는 본 프로젝트의 최종 디렉터리 구조와 역할별 에이전트 운용 체계를 설명합니다.

---

## 1. 프로젝트 디렉터리 구조

```text
ECC_custom/
├── AGENTS.md                 ← 팀 개발 헌법 (8대 실용 원칙, N/A 검증 통일)
├── agents_readme.md          ← 본 설명서 문서
├── .ai/                      ← Lean ECC 핵심 디렉터리
│   ├── planner.md            ← Planner 역할 지침 (Source READ ONLY, Status: DRAFT 생성)
│   ├── implementer.md        ← Implementer 역할 지침 (Status: APPROVED 승인 후 착수, 유연한 테스트)
│   ├── reviewer.md           ← Reviewer 역할 지침 (READ ONLY QA, PASS 평가 보고서)
│   ├── plans/
│   │   └── IMPLEMENTATION_PLAN.md  ← 구현 계획서 계약 문서 템플릿 (DRAFT -> APPROVED -> IN_PROGRESS -> DONE)
│   ├── rules/                ← 선별된 4개 규칙 영역 (common, typescript, react, web)
│   └── skills/               ← 선별된 12개 핵심 스킬 (안전한 로컬 검증)
├── checklist.md              ← 작업 단계 체크리스트
└── context-notes.md          ← 환경 구축 및 의사결정 맥락 기록
```

---

## 2. 완벽해진 에이전트 협업 파이프라인 (98~99점 마스터 표준)

```text
                     [ ChatGPT / 사용자 ]
                        기획 / 문제 정의
                               │
                         작업 규모 판단
                       /                \
               [소형 작업]           [중·대형 작업]
                   │                        │
                   ▼                        ▼
              Implementer                Planner
              (WRITE 모드)             (Source READ ONLY)
            바로 구현 및 검증          계획 작성 (Status: DRAFT)
                   │                        │
                   │                   [ 사용자 승인 ]
                   │                        │
                   │                        ▼
                   │                   Implementer
                   │                   (WRITE 모드)
                   │              (Status: APPROVED 확인 후 구현)
                   │                        │
                   └────────────┬───────────┘
                                │
                                ▼
                             Reviewer
                           (READ / QA)
                       독립 검증 (PASS / FAIL)
                            /       \
                         PASS       FAIL
                           │          │
                           ▼          ▼
                    [ 사용자 검수 ]   Implementer 수정 및 재검증
                           │
                           ▼
                      Status: DONE
```

---

## 3. 최종 완성 디테일 개정 포인트

1. **`AGENTS.md`와 `verification-loop` 검증 수칙 일관성 통일**
   - 무조건적인 테스트/빌드 강제 문구를 지우고, "프로젝트에 존재하는 적절한 타입체크, 테스트, 빌드를 수행하며 부재 시 N/A로 보고한다"로 상호 완벽 통일하였습니다.

2. **검증 실행 시 미설치 외부 패키지 임의 설치 금지**
   - `verification-loop` 검증 중 `npx` 등을 통한 미설치 외부 패키지 즉석 설치를 금지하고 오직 프로젝트 로컬 환경 내 스크립트로만 검증하여 보안과 정숙성을 확보하였습니다.

3. **Implementer의 유연한 테스트 추가 수칙**
   - 단순 문구/스타일 변경 시 매번 테스트 파일 신규 생성을 요구하지 않고, 작업 위험도와 기존 프로젝트 구조에 맞춰 테스트를 추가/갱신하도록 현실화하였습니다.

4. **시스템 메타데이터 정리**
   - `.DS_Store` 등 비본질적인 OS 시스템 메타데이터를 삭제하여 깨끗한 순수 템플릿 구조로 정돈하였습니다.
