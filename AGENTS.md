<!-- boilerplate-2026-main 프로젝트 전용 AI 에이전트 통합 코딩 컨벤션 및 가이드라인 -->

# AGENTS.md — 프로젝트 코딩 및 에이전트 가이드라인

이 문서는 `boilerplate-2026-main` (Modern Web UI 퍼블리싱 & 프론트엔드 보일러플레이트) 프로젝트에서 AI 에이전트(Antigravity, Gemini, Codex, Claude Code, Cursor)가 따라야 하는 통합 코딩 가이드라인입니다.

---

## 1. 핵심 원칙 (Core Principles)

1. **src 전용 컨벤션 준수**: 모든 HTML 구조와 SCSS 스타일은 `src/` 폴더 내 정의된 규칙 및 샘플 구조(`sample.html`, `_mixins.scss`, `_variables.scss`)를 엄격히 준수합니다.
2. **사전 검토 및 사고 (Think Before Coding)**: 작업 전 가정과 변경 대상을 명확히 확인하며, 불필요하게 지나치게 복잡한 코드를 작성하지 않습니다.
3. **최소 단위 변경 (Surgical Changes)**: 요청된 작업 범위 외의 기존 코드, 주석, 포맷을 자의적으로 변경하거나 훼손하지 않습니다.
4. **한국어 마침표 규칙**: 한국어 문장 끝은 콜론(`:`)이 아닌 마침표(`.`), 물음표(`?`), 느낌표(`!`)로 끝맺습니다.
5. **검증 의무화**: 작업 완료 전 ESLint, Stylelint, Gulp 빌드 및 관련 테스트를 수행하고 구체적인 검증 결과를 보고합니다.
6. **영속적 작업 메모리 및 Resume Protocol (v1.1)**:
   - 모든 작업은 `.ai/plans/active/{task-name}/` 내 `PLAN.md`와 `PROGRESS.md`로 영속화합니다.
   - 작업 재개 요청 시 `.ai/rules/common/resume-work.md` 프로토콜에 따라 Status(`IN_PROGRESS` > `APPROVED` > `BLOCKED`) 판정 및 `PLAN + PROGRESS + Git/실제 소스` 3중 대조를 거칩니다.
   - `BLOCKED` 상태 시 자동 진행을 멈추고 사유를 사용자에게 보고하며, Reviewer PASS 후 사용자의 최종 승인(`DONE`) 시에만 `.ai/plans/archive/`로 이관합니다.

---

## 2. HTML 코딩 가이드 (src/pages/sample/sample.html 기준)

### 문서 기본 구조 및 구역 제한
- 모든 HTML 페이지는 `sample.html` 구조를 기본으로 사용합니다.
- **수정 구역 제한**: 코드 수정 및 신규 마크업 작성은 반드시 `<div id="content" role="main"><!-- AI 작업 구역 --></div>` 내부에서만 수행합니다. `<head>` 또는 외부 레이아웃 구조를 자의적으로 변경하지 마십시오.

```html
<div id="wrap">
  @@include('pathPagesInclude/_header.html', { "title": "페이지 타이틀" })
  <div class="" id="container">
    <div id="content" role="main">
      <div class="해당페이지-wrap">
        <div class="content-inner">
          <hgroup class="page-tit-group">
            <h2 class="page-tit">페이지 제목</h2>
          </hgroup>
          <!-- 작업 대상 코딩 영역 -->
        </div>
      </div>
    </div>
  </div>
  @@include('pathPagesInclude/_footer.html')
</div>
```

### 시맨틱 태그 및 접근성
- 의미에 맞는 시맨틱 태그(`<section>`, `<article>`, `<nav>`, `<header>`, `<footer>`, `<hgroup>`)를 활용합니다.
- `div` 중첩 남발을 지양하고, WAI-ARIA 속성(`role`, `aria-expanded`, `aria-hidden` 등)을 적절히 부여합니다.

---

## 3. CSS/SCSS 코딩 가이드 (src/assets/styles 기준)

### Mixin 사용 필수 규칙 (금지 및 권장)
- **REM 변환 믹스인 사용 필수**: 모든 rem 관련 속성은 반드시 `@include rem(속성, 값);` 믹스인을 사용합니다.
  - 예시: `@include rem(font-size, 16);`, `@include rem(padding, 20 15);`, `@include rem(margin-bottom, 24);`
- **font 믹스인 활용**: `@include f12()`, `@include f14()`, `@include f16()`, `@include f18()` 등 사전 정의된 폰트 믹스인을 활용합니다.
- **CSS `gap` 속성 사용 금지**: flex/grid 레이아웃 간격은 `gap` 대신 `margin` 또는 `@include flex-grid(...)` 믹스인을 사용하여 조정합니다.
- **컬러 지정**: 디자인 가이드에 맞춰 Hex 컬러 코드(예: `#000000`, `#ffffff`, `#141414`)로 명확히 지정합니다.
- **z-index 관리**: `_variables.scss`에 선언된 `$zindex-header`, `$zindex-modal`, `$zindex-sticky` 등의 변수를 활용합니다.

---

## 4. ECC 웹 디자인 퀄리티 가이드 (Web Quality Standards)

- **안티 템플릿 정책**: 획일화되고 성의 없는 카드 그리드나 무성의한 디폴트 디자인을 피합니다.
- **시각적 위계와 리듬**: 스케일 대비, 정교한 여백, 명확한 고대비 타이포그래피를 통해 레이아웃의 깊이감을 형성합니다.
- **인터랙션 피드백**: Hover, Focus, Active 상태의 마이크로 애니메이션과 반응성을 섬세하게 구현합니다.
- **애니메이션 속성**: 레이아웃 재계산을 유발하는 속성(`width`, `height`, `margin`)의 애니메이션을 피하고, 리플로우가 없는 `transform`, `opacity` 속성을 우선 사용합니다.

---

## 5. 검증 및 품질 관리 (Verification & Testing)

- 변경사항 적용 후 실행 가능한 검증 명령어를 수행합니다.
  - `npm run checkstyle` (Stylelint 검증)
  - `npm run checkhtml` (HTML Validate 검증)
  - `npm run build` (Gulp 빌드 검증)
- 빌드 오류나 린트 에러 발생 시 원인 로그를 확인하고 수정한 뒤 완료 처리합니다.

## 4. 프로젝트 고유 Web 컨벤션

웹/퍼블리싱 작업에서는 `.ai/rules/web/project-conventions.md`를 확인합니다.

프로젝트의 실제 실행 설정이 문서와 다를 경우 다음 설정을 source of truth로 사용합니다.

- `.prettierrc`
- `eslint.config.cjs`
- `.stylelintrc`
- `.htmlvalidate.json`
- `package.json`
- 기존 `src/` 코드와 `gulp/` 설정

문서와 실행 설정이 충돌하면 추측하지 말고 실제 설정을 확인합니다.

