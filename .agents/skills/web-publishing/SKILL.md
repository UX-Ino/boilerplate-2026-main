<!-- 웹 퍼블리싱 및 HTML/SCSS 컨벤션 준수를 위한 에이전트 스킬 정의 -->
---
name: web-publishing
description: boilerplate-2026-main 프로젝트의 HTML/SCSS 마크업 규칙 및 퍼블리싱 가이드라인을 준수하여 마크업을 생성하거나 수정합니다.
---

# Web Publishing Skill for boilerplate-2026-main

## 1. HTML 마크업 규칙 (`src/pages/sample/sample.html`)
- 모든 새로운 마크업 작업은 반드시 `<div id="content" role="main">` 내부 구역에서만 일어납니다.
- `@@include` 모듈식 템플릿 구성을 지원합니다.
- 시맨틱 HTML5 구조화(`section`, `article`, `header`, `footer`, `hgroup`)를 지킵니다.

## 2. SCSS 스타일링 규칙 (`src/assets/styles/`)
- **@include rem(...) 필수**: 폰트 크기, 패딩, 마진 등 모든 수치는 `@include rem(속성, 값)` 믹스인을 활용합니다.
  - 예: `@include rem(font-size, 16);`, `@include rem(margin-bottom, 20);`
- **@include f12()~f18() 필수**: 폰트 스타일 선언 시 기본 폰트 믹스인을 사용합니다.
- **CSS gap 금지**: flex/grid 레이아웃 간격에 CSS `gap` 속성을 절대 사용하지 않고 `margin`으로 지정합니다.
- **Hex Color 지정**: 모든 컬러는 Hex(예: `#ffffff`, `#000000`) 형식으로 직관적으로 선언합니다.

## 3. 코드 품질 검증
- 작업 후 `npm run checkstyle` (Stylelint) 및 `npm run checkhtml` (HTML Validate) 검증을 수행합니다.
