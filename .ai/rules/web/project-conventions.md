# Web Project Conventions

> 이 문서는 이 프로젝트의 HTML, SCSS, JavaScript 퍼블리싱 코딩 컨벤션을 정의합니다.
>
> 규칙 우선순위:
> 1. 실제 실행 가능한 프로젝트 설정과 lint/formatter/build 설정
> 2. 이 문서의 프로젝트 고유 컨벤션
> 3. `.ai/rules/web/`의 일반 Web 규칙
> 4. AI의 일반적인 코딩 관습
>
> 규칙이 충돌하면 추측하지 않습니다. `.prettierrc`, `eslint.config.cjs`,
> `.stylelintrc`, `.htmlvalidate.json`, `package.json`, 실제 `src/` 코드와
> `gulp/` 설정을 확인하고 실행 가능한 프로젝트 설정을 우선합니다.

## 1. 프로젝트 구조

주요 웹 소스는 `src/` 아래에 있습니다.

- `src/pages/`: 페이지 HTML
- `src/assets/styles/`: SCSS
- `src/assets/scripts/`: JavaScript
- `src/guide/`: 컴포넌트/가이드 예제
- `gulp/`: 빌드 및 자동화 설정

기존 페이지 구조와 공통 include, mixin, utility를 먼저 검색하고 재사용합니다.

## 2. HTML / 페이지 마크업

### 기본 구조

새 페이지를 작성하거나 기존 페이지를 크게 변경할 때 `src/pages/sample/sample.html`을 기준으로 기존 구조를 확인합니다.

기본적으로 다음 구조와 include 패턴을 유지합니다.

- `#wrap`
- 공통 `_header.html` include
- `#container`
- `#content[role="main"]`
- 페이지 전용 wrapper
- `.content-inner`
- 페이지 제목 영역
- 실제 작업 영역
- 공통 `_footer.html` include

프로젝트의 `@@include(...)` 기반 include 구조를 임의로 제거하거나 재구성하지 않습니다.

### 작업 범위

기존 페이지의 `head`, 공통 header/footer, 전역 wrapper를 요청 없이 변경하지 않습니다.

페이지 콘텐츠를 추가할 때는 기존 페이지의 작업 영역과 wrapper 구조를 먼저 확인합니다.

### 시맨틱 HTML

의미에 맞는 HTML 요소를 우선 사용합니다.

`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `figcaption`, `time` 등을 적절히 사용합니다.

불필요한 `div` 중첩을 만들지 않습니다.

### 클래스 네이밍

새 마크업 클래스를 만들 때는 기본적으로 kebab-case를 사용합니다.

예:
- `notice-page`
- `notice-header`
- `notice-content`
- `notice-title`

기존 클래스명을 작업과 무관하게 대규모 변경하지 않습니다.

### 링크와 버튼

실제 링크는 `a`, 동작은 `button` 등 의미에 맞는 요소를 사용합니다.

`javascript:void(0)` 같은 방식으로 링크를 버튼처럼 사용하지 않습니다.

URL이 제공되지 않은 목업은 기존 프로젝트의 placeholder 패턴을 먼저 확인합니다.

### 접근성

- 의미가 있는 이미지에는 적절한 `alt`를 제공합니다.
- 장식용 이미지는 프로젝트의 접근성 패턴에 맞게 처리합니다.
- 버튼과 링크에 명확한 accessible name을 제공합니다.
- 탭, 아코디언, 모달 등 상태를 가진 UI는 기존 컴포넌트의 ARIA 및 상태 구조를 재사용합니다.
- native HTML로 해결할 수 있는 문제에 불필요한 ARIA를 추가하지 않습니다.

## 3. SCSS

### 기존 mixin 우선

새 mixin이나 utility를 만들기 전에 `src/assets/styles/abstracts/_mixins.scss`와 기존 사용처를 검색합니다.

이미 존재하는 mixin/function이 있으면 새 구현보다 기존 구현을 우선합니다.

### REM

수치 기반 CSS 속성에 rem이 필요한 경우 프로젝트의 `rem` mixin을 사용합니다.

```scss
@include rem(font-size, 16);
@include rem(padding, 20 15);
@include rem(margin-bottom, 24);
```

직접 rem 값을 계산하여 작성하기보다 기존 `rem` mixin을 우선 사용합니다.

새로운 rem 변환 함수나 mixin을 만들지 않습니다.

`px`, `%`, `em`, `vw`, `vh` 등이 더 적절한 경우에는 기존 프로젝트에서 동일한 상황에 사용된 패턴을 먼저 확인합니다.

### Typography

적합한 경우 기존 font mixin을 재사용합니다.

```scss
@include f12();
@include f14();
@include f16();
@include f18();
```

font-weight나 line-height 조정이 필요하면 `_mixins.scss`의 기존 인자 사용법을 따릅니다.

### Layout

프로젝트의 기존 layout/mixin 패턴을 우선합니다.

현재 프로젝트는 일반적인 `gap` 사용을 기본 패턴으로 삼지 않으며, 기존 `flex-grid` 또는 margin 기반 spacing 패턴을 우선합니다.

`gap`이 정말 필요한 경우 기존 코드와 lint 설정을 확인한 뒤 사용합니다.

### 변수와 색상

중앙 관리되는 색상과 z-index는 `src/assets/styles/abstracts/_variables.scss`의 기존 변수를 우선 사용합니다.

- `$font-*`: 텍스트 색상
- `$bg-*`: 배경 색상
- `$line-*`: border/line 색상
- `$zindex-*`: 주요 stacking context

새 전역 변수를 만들기 전에 기존 변수를 검색합니다.

색상 표현은 `.stylelintrc`의 실제 규칙을 최우선으로 따릅니다. 문서의 과거 예시와 lint 설정이 다르면 lint 설정을 따릅니다.

### z-index

임의의 큰 z-index 값을 남발하지 않습니다.

주요 UI 레이어는 기존 `$zindex-*` 변수를 재사용합니다.

대표적으로 `$zindex-header`, `$zindex-modal`, `$zindex-sticky`, `$zindex-floating`, `$zindex-notification` 등이 있습니다.

### SCSS 구조

관련 스타일은 상위 페이지/컴포넌트 클래스를 기준으로 묶습니다.

```scss
.notice-page {
  .notice-header {
  }

  .notice-content {
  }

  .notice-title {
  }
}
```

기존 프로젝트의 nesting 깊이와 selector 패턴을 우선 유지하고 과도한 specificity를 만들지 않습니다.

## 4. JavaScript

JavaScript는 `src/assets/scripts/`의 기존 모듈 구조와 초기화 패턴을 우선합니다.

`etUI` 및 기존 utility/component API가 있는지 먼저 검색합니다.

이미 존재하는 기능을 새 utility나 전역 객체로 중복 구현하지 않습니다.

### ESLint source of truth

`eslint.config.cjs`를 JavaScript 스타일의 source of truth로 사용합니다.

주요 규칙:

- single quote
- semicolon 사용
- `const` 우선
- `var` 금지
- `==` 대신 `===`
- 중복 import 금지
- `debugger` 금지
- `eval`, `new Function` 등 동적 코드 실행 금지
- 정의되지 않은 변수 사용 금지
- 도달할 수 없는 코드 금지
- 기존 arrow function 괄호 스타일 유지

프로젝트에 이미 등록된 전역 객체와 외부 라이브러리가 있는지 설정과 기존 코드를 먼저 확인합니다.

새 전역 객체를 임의로 추가하지 않습니다.

## 5. Formatting

`.prettierrc`를 formatting의 source of truth로 사용합니다.

기본 설정:

- 2 spaces
- tabs 사용 안 함
- single quote
- semicolon
- trailing comma 없음
- arrow parentheses 항상 사용
- LF line ending

HTML과 `gulp/**/*.js`에는 별도 Prettier override가 있으므로 해당 설정을 존중합니다.

포맷팅을 이유로 요청 범위 밖의 파일을 대량 변경하지 않습니다.

## 6. Build / Tooling

`package.json`의 scripts를 source of truth로 사용합니다.

현재 주요 명령:

```bash
npm run dev
npm run build
npm run checkhtml
npm run checkstyle
npm run prettier
```

React 개발 환경은 필요한 경우:

```bash
npm run dev:react
```

명령어가 변경되었을 가능성이 있으면 실행 전에 `package.json`을 확인합니다.

검증을 위해 새로운 패키지를 임의로 설치하지 않습니다.

## 7. 검증

작업 위험도와 변경 범위에 따라 필요한 검증만 수행합니다.

- HTML 변경 → `npm run checkhtml`
- SCSS 변경 → `npm run checkstyle`
- 여러 영역 또는 빌드 영향 변경 → `npm run build`
- JavaScript 변경 → 프로젝트의 ESLint 설정과 실제 실행 가능한 검증 경로 확인
- 핵심 사용자 흐름 변경 → Playwright 설정을 확인하고 필요한 E2E 시나리오 실행

존재하지 않는 검증 명령을 억지로 실행하지 않습니다. 해당 검증이 필요하지만 환경이 없으면 N/A와 사유를 보고합니다.

## 8. 기존 코드 우선

새 코드를 작성하기 전에 다음을 검색합니다.

1. 같은 UI를 구현한 기존 페이지
2. 같은 클래스/컴포넌트
3. 기존 mixin
4. 기존 variable
5. 기존 JavaScript utility/component
6. 기존 Gulp task
7. `src/guide/`의 component example

기존 패턴이 있으면 새 패턴보다 기존 패턴을 우선합니다.

## 9. 금지 사항

- 요청 없이 공통 layout을 재설계하지 않습니다.
- 기존 include 구조를 임의로 제거하지 않습니다.
- 기존 mixin과 utility를 확인하지 않고 동일 기능을 새로 만들지 않습니다.
- 프로젝트 설정과 충돌하는 임의의 formatter/linter 규칙을 도입하지 않습니다.
- 작업과 무관한 파일을 포맷팅하거나 리팩토링하지 않습니다.
- 검증을 위해 패키지를 임의 설치하지 않습니다.
- 기존 코드가 오래되어 보인다는 이유만으로 대규모 리팩토링하지 않습니다.
