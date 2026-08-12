<!-- 웹 개발 및 표준 HTML/CSS 코딩 스타일 문서 -->

# 웹 코딩 스타일 (Web Coding Style)

> 일반적인 Web 원칙은 이 문서에서 다룹니다.
> 이 프로젝트의 구체적인 HTML/SCSS/JavaScript 컨벤션은
> [`project-conventions.md`](./project-conventions.md)를 우선 확인합니다.
> 컴포넌트 구현은 [`components.md`](./components.md)를 먼저 확인합니다.
> 실제 lint/formatter/build 설정과 충돌할 경우 실행 가능한 프로젝트 설정을 우선합니다.

1. **시맨틱 HTML5 태그 활용**
   `div` 남용을 지양하고 `header`, `main`, `nav`, `section`, `article`, `footer` 등 시맨틱 태그를 활용합니다.

2. **웹 접근성 확보**
   의미가 있는 이미지와 인터랙티브 요소에 적절한 접근성 정보를 제공합니다.

3. **반응형 및 CSS 단위 원칙**
   - 프로젝트에서 제공하는 `rem` mixin을 우선 사용합니다.
   - `font-size`, `padding`, `margin`, `width`, `height` 등 rem 적용이 가능한 수치 기반 속성은 기존 `@include rem(...)` 패턴을 따릅니다.
   - 예:
     `@include rem(font-size, 16);`
     `@include rem(padding, 20 15);`
     `@include rem(margin-bottom, 24);`
   - 프로젝트에 이미 정의된 SCSS mixin, function, variable을 우선 재사용합니다.
   - `%`, `em`, `vw`, `vh` 등 다른 상대 단위가 필요한 경우에도 기존 프로젝트의 사용 패턴을 먼저 확인합니다.
   - 새로운 단위 변환 함수나 mixin을 임의로 만들지 않습니다.
   - 기존 breakpoint와 반응형 구조를 우선 사용하며, 새로운 breakpoint를 임의로 추가하지 않습니다.

4. **기존 프로젝트 설정 우선**
   Prettier, ESLint, Stylelint, HTML Validate 및 Gulp 설정을 임의로 덮어쓰지 않습니다.
