<!-- boilerplate-2026-main 프로젝트 전용 AI 에이전트 통합 코딩 컨벤션 및 가이드라인 -->

# AGENTS.md — 프로젝트 코딩 및 에이전트 가이드라인

이 문서는 `boilerplate-2026-main` (Modern Web UI 퍼블리싱 & 프론트엔드 보일러플레이트) 프로젝트에서 AI 에이전트(Antigravity, Gemini, Codex, Claude Code, Cursor)가 따라야 하는 통합 코딩 가이드라인입니다.

## 1. 핵심 원칙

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

### 작업 영역 제한

기존 요청이 없는 한 다음을 임의로 변경하지 않습니다.

- `<head>`
- 공통 header
- 공통 footer
- 전역 layout
- include 구조

페이지 마크업 작업은 기본적으로 `#content[role="main"]` 내부를 우선합니다.

### 시맨틱 HTML 및 접근성

- 의미에 맞는 `section`, `article`, `nav`, `header`, `footer`, `hgroup` 등을 사용합니다.
- 불필요한 `div` 중첩을 지양합니다.
- native HTML로 해결할 수 있는 경우 불필요한 ARIA를 추가하지 않습니다.
- 기존 `role`, `aria-*`, keyboard interaction을 확인하고 보존합니다.

## 3. CSS / SCSS 코딩 가이드

### REM 변환 mixin

프로젝트에 정의된 `rem` mixin을 반드시 우선 사용합니다.

```scss
@include rem(font-size, 16);
@include rem(padding, 20 15);
@include rem(margin-bottom, 24);
```

### Font mixin

프로젝트에 정의된 font mixin을 우선 사용합니다.

```scss
@include f12();
@include f14();
@include f16();
@include f18();
```

### Gap

기존 프로젝트의 spacing convention을 우선합니다. 프로젝트가 `gap`을 사용하지 않는 정책이라면 임의로 `gap`을 도입하지 않습니다.

### Z-index

`_variables.scss` 등에 선언된 `$zindex-header`, `$zindex-modal`, `$zindex-sticky` 등의 변수가 있으면 기존 변수를 사용합니다.

### 기존 SCSS 우선

새 mixin, variable, breakpoint, spacing 체계를 만들기 전에 기존 SCSS를 검색합니다.

## 4. Guide 및 UI Component Contract

실제 프로젝트의 Guide와 동작하는 코드를 Source of Truth로 사용합니다.

우선순위:

1. 실제 동작하는 프로젝트 코드
2. 실제 Guide HTML
3. 관련 SCSS / CSS
4. 관련 JavaScript interaction
5. Component Contract MD
6. 일반 Web 규칙

Guide 미리보기나 문서 작성에만 사용되는 전용 class를 실제 UI 구현에 임의로 복사하지 않습니다.

실제 UI class, DOM 구조, `data-*`, JS selector를 임의로 이름 변경하지 않습니다.

상세 규칙은 다음을 확인합니다.

- `.ai/rules/web/ui-markup-contract.md`
- `.ai/rules/web/framework-adapters.md`
- `.ai/rules/web/component-contract-guide.md`
- `.ai/rules/web/components/`

## 5. Web Quality Standards

- 획일적인 카드 그리드나 무성의한 기본 UI를 피합니다.
- 시각적 위계, 여백, 타이포그래피의 리듬을 유지합니다.
- Hover, Focus, Active 상태를 적절하게 구현합니다.
- 애니메이션은 가능하면 `transform`, `opacity`를 우선합니다.

## 6. 검증

실제 `package.json`에 존재하는 명령만 실행합니다.

```bash
npm run checkstyle
npm run checkhtml
npm run build
```

위 명령 중 프로젝트에 존재하지 않는 명령은 임의로 설치하거나 생성하지 않고 `N/A`로 보고합니다.

실제 실행 설정은 다음 파일을 Source of Truth로 사용합니다.

- `.prettierrc`
- `eslint.config.cjs`
- `.stylelintrc`
- `.htmlvalidate.json`
- `package.json`
- `gulp/`
- `gulpfile.js`
- `src/`

## 7. AI 에이전트 역할

퍼블리싱 작업에서도 ECC의 역할 기반 흐름을 사용할 수 있습니다.

- 소형 작업: Implementer가 바로 구현 및 검증.
- 중형 작업: Planner → 사용자 승인 → Implementer → Reviewer → 사용자 최종 승인.
- 대형 작업: ChatGPT 기획 → Planner → 사용자 승인 → Implementer → Reviewer → 수정 및 재검증 → 사용자 최종 승인.

상세 지침:

- `.ai/planner.md`
- `.ai/implementer.md`
- `.ai/reviewer.md`

## 8. Resume Protocol

세션 재개 요청 시 `.ai/plans/active/`를 탐색하고 `PLAN.md`와 `PROGRESS.md`를 확인합니다.

`IN_PROGRESS`를 최우선으로 확인하고, `APPROVED`를 다음 대상으로 봅니다. `BLOCKED`는 자동 진행하지 않고 원인과 필요한 조치를 사용자에게 보고합니다.

재개 전 계획, 진행 기록, Git 상태, 실제 소스를 대조합니다.

상세 규칙은 `.ai/rules/common/resume-work.md`를 따릅니다.

## 9. 프로젝트 고유 Web Convention

웹/퍼블리싱 작업에서는 `.ai/rules/web/project-conventions.md`가 존재할 경우 확인합니다.

문서와 실제 실행 설정이 충돌하면 추측하지 않고 실제 프로젝트 설정과 코드를 확인합니다.
