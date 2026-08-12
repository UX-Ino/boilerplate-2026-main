# Web Component Markup & Class Conventions

> 이 문서는 `src/guide/pages/components/`에 실제 존재하는 컴포넌트 예제를 분석하여 정의한 프로젝트 전용 규칙입니다.
>
> **가장 중요한 원칙:** 새로운 마크업이나 클래스명을 디자인만 보고 임의로 만들지 않습니다. 먼저 `src/guide/pages/components/`에서 동일하거나 가장 가까운 컴포넌트를 찾아 HTML 구조, 클래스, `data-*`, 상태 표현, 접근성 속성, JS 초기화 방식을 그대로 재사용합니다.
>
> 우선순위:
> 1. 실제 `src/guide/pages/components/` 구현
> 2. 실제 SCSS/JavaScript 구현 및 기존 사용처
> 3. 프로젝트 lint/formatter/build 설정
> 4. 이 문서의 규칙
> 5. 일반적인 Web/AI 관습

## 1. 컴포넌트 분류와 기본 네이밍

프로젝트의 재사용 UI는 일반적으로 다음 패턴을 사용합니다.

### Root component

재사용 가능한 컴포넌트의 최상위 wrapper는 가능한 경우:

```html
<div class="component-{name}">
```

형태를 사용합니다.

실제 예:

- `.component-input`
- `.component-select`
- `.component-accordion`
- `.component-tab`
- `.component-modal`
- `.component-tooltip`
- `.component-swiper`
- `.component-carousel`
- `.component-pagination`
- `.component-table`
- `.component-datepicker`
- `.component-snackbar`

새 컴포넌트를 만들 때도 이 naming convention을 우선 검토합니다.

단, 이미 프로젝트에 존재하는 공통 class가 있는 경우 새 이름을 만들지 않고 기존 이름을 재사용합니다.

## 2. 클래스명 규칙

### 기본

프로젝트 컴포넌트 클래스는 대부분 소문자 kebab-case를 사용합니다.

예:

```text
component-input
input-field
input-label
label-txt
component-accordion
accordion-item
accordion-content
component-tab
tab-head
tab-label
tab-body
tab-content
component-modal
modal-frame
modal-container
modal-content
```

### 상태 / 타입 modifier

컴포넌트의 종류나 상태는 기존 modifier 패턴을 우선합니다.

예:

```text
btn type-primary
modal01
basic
type01
type02
first
prev
next
last
```

새로운 상태 표현 체계를 임의로 만들지 않습니다.

기존 컴포넌트가 modifier class를 사용한다면 같은 컴포넌트의 기존 패턴을 따릅니다.

### 숫자 suffix

기존 코드에서 `modal01`, `btn-modal011`, `btn-dialog01`처럼 숫자 suffix가 사용되고 있습니다.

이것은 일반적인 네이밍 권장사항이 아니라 **기존 구현과의 호환을 위해 유지해야 하는 레거시/프로젝트 패턴**입니다.

새로운 컴포넌트에 숫자 suffix를 무조건 도입하지 않습니다. 동일 기능의 기존 패턴을 확장할 때만 기존 naming을 유지합니다.

## 3. HTML 구조 원칙

### Root → Part → Content

가능하면 다음과 같은 계층을 유지합니다.

```html
<div class="component-{name}">
  <div class="{name}-head">
    ...
  </div>
  <div class="{name}-body">
    ...
  </div>
</div>
```

실제 컴포넌트 구조를 우선합니다.

예:

```html
<div class="component-tab">
  <div class="tab-head">
    <button class="tab-label" type="button">TAB 1</button>
  </div>

  <div class="tab-body">
    <div class="tab-content">
      <div class="content-inner">
        ...
      </div>
    </div>
  </div>
</div>
```

단순히 모든 컴포넌트에 `head/body`를 강제하지 않습니다.

### Element naming

컴포넌트 내부의 주요 element는 가능한 경우 root 이름을 기반으로 합니다.

예:

```text
component-modal
├── modal-dimm
├── modal-frame
├── modal-container
├── modal-header
├── modal-tit
├── modal-content
├── modal-info
├── modal-close
└── modal-btn-wrap
```

```text
component-tab
├── tab-head
├── tab-label
├── tab-body
├── tab-content
└── content-inner
```

```text
component-accordion
├── accordion-item
├── accordion-tit
├── accordion-content
└── accordion-txt
```

기존 구조와 다른 이름을 새로 만들기보다 기존 component vocabulary를 재사용합니다.

## 4. Button 규칙

기본 버튼은:

```html
<button class="btn" type="button">
  <span class="btn-txt">Button</span>
</button>
```

패턴을 우선합니다.

버튼의 시각적 타입은 기존 modifier를 사용합니다.

```html
<button class="btn type-primary" type="button">
  <span class="btn-txt">확인</span>
</button>
```

아이콘 버튼은 기존 `.ico-normal` 및 프로젝트 icon pattern을 확인합니다.

링크 이동이 목적이면 `a`, UI 동작이면 `button`을 사용합니다.

## 5. Input / Form 규칙

### Input

기본 input wrapper는:

```html
<div class="component-input">
  <div class="input-field">
    <input id="..." type="text" />
  </div>
</div>
```

패턴을 우선합니다.

### Form field

라벨과 입력을 묶는 form field는:

```html
<div class="form-element">
  <label class="input-label" for="...">
    <span class="label-txt">
      ...
    </span>
  </label>

  <div class="form-group">
    <div class="component-input">
      <div class="input-field">
        <input id="..." type="text" />
      </div>
    </div>
  </div>
</div>
```

패턴을 재사용합니다.

필수 표시는 기존 `.ico-required-mark` 패턴과 accessible label을 우선 사용합니다.

## 6. Checkbox / Radio 규칙

기존 프로젝트는 공통 root로 `.component-input`을 사용하고, 내부 control에 별도의 구조를 사용합니다.

Checkbox:

```html
<div class="component-input">
  <label class="checkbox-inner">
    <input type="checkbox" />
    ...
  </label>
</div>
```

Radio:

```html
<div class="component-input">
  <label class="radio-inner">
    <input type="radio" />
    ...
  </label>
</div>
```

내부 텍스트는 기존 `.checkbox-txt`, `.radio-txt` 패턴을 확인합니다.

새 checkbox/radio 구조를 만들기 전에 `checkbox.html`과 `radio.html`을 반드시 확인합니다.

## 7. Select 규칙

기본 select는:

```html
<div class="component-select">
  <select class="select-list" required>
    <option disabled hidden selected value="">선택해주세요.</option>
    ...
  </select>
</div>
```

기존 `.component-select`, `.select-list`를 재사용합니다.

Custom select가 필요한 경우 `src/guide/pages/components/select.html`의 custom example과 기존 JS 초기화를 먼저 확인합니다.

## 8. Accordion 규칙

기본 구조:

```html
<div class="component-accordion">
  <div class="accordion-item component-collapse">
    <button class="collapse-tit" type="button">
      ...
    </button>

    <div class="collapse-content">
      ...
    </div>
  </div>
</div>
```

핵심 class vocabulary:

```text
component-accordion
accordion-item
component-collapse
collapse-tit
collapse-content
accordion-txt
```

accordion의 open/close 상태 표현과 JS 동작은 기존 구현을 재사용합니다.

## 9. Tab 규칙

기본 구조:

```html
<div class="component-tab" data-active="tab2">
  <div class="tab-head">
    <button class="tab-label" data-tab-value="tab1" type="button">
      TAB 1
    </button>
    <button class="tab-label" data-tab-value="tab2" type="button">
      TAB 2
    </button>
  </div>

  <div class="tab-body">
    <div class="tab-content" data-tab-value="tab1">
      <div class="content-inner">
        ...
      </div>
    </div>
  </div>
</div>
```

핵심 규칙:

- root는 `.component-tab`
- 탭 목록은 `.tab-head`
- 탭 버튼은 `.tab-label`
- 패널 영역은 `.tab-body`
- 패널은 `.tab-content`
- 탭과 패널 연결은 기존 `data-tab-value` 패턴을 우선
- 초기 상태는 기존 `data-active` 패턴을 확인

기존 tab JS가 기대하는 attribute/class를 임의로 변경하지 않습니다.

## 10. Modal / Dialog 규칙

Modal 기본 구조는 기존 구현을 기준으로 합니다.

```html
<div class="component-modal modal01">
  <div class="modal-dimm"></div>

  <div class="modal-frame">
    <div class="modal-container">
      <div class="modal-header">
        <h3 class="modal-tit">...</h3>
      </div>

      <div class="modal-content">
        ...
      </div>

      <button class="modal-close btn" type="button"></button>
    </div>
  </div>
</div>
```

핵심 class vocabulary:

```text
component-modal
modal-dimm
modal-frame
modal-container
modal-header
modal-tit
modal-content
modal-info
modal-close
modal-btn-wrap
modal-bottom
modal-slide
```

Dialog/alert는 `dialog.html`, `alert.html`, `modal.html`의 실제 구현을 확인한 뒤 기존 layer 구조를 재사용합니다.

## 11. Tooltip 규칙

기본 구조:

```html
<div class="component-tooltip">
  <button class="btn tooltip-btn-trigger" type="button">
    ...
  </button>

  <div class="tooltip-container">
    ...
  </div>
</div>
```

관련 상태와 위치는 기존:

```text
data-props-position
data-state
aria-controls
aria-expanded
```

패턴을 확인하고 유지합니다.

## 12. Pagination 규칙

pagination은 `nav`를 사용합니다.

```html
<nav aria-label="페이지네이션" class="component-pagination">
  <a class="pagination-item first" href="#">
    <span class="hide-txt">첫 페이지로 이동</span>
  </a>

  <a class="pagination-item prev" href="#">
    <span class="hide-txt">이전 페이지로 이동</span>
  </a>

  <span class="pagination-item" aria-current="page">1</span>

  <a class="pagination-item next" href="#">
    <span class="hide-txt">다음 페이지로 이동</span>
  </a>

  <a class="pagination-item last" href="#">
    <span class="hide-txt">마지막 페이지로 이동</span>
  </a>
</nav>
```

핵심:

```text
component-pagination
pagination-item
first
prev
next
last
hide-txt
aria-current="page"
```

접근성용 `.hide-txt`를 삭제하지 않습니다.

## 13. Table 규칙

기본 table wrapper:

```html
<div class="component-table">
  <table>
    <caption>...</caption>
    <thead>
      <tr>
        <th scope="col">...</th>
      </tr>
    </thead>
    <tbody>
      ...
    </tbody>
  </table>
</div>
```

기존 `.component-table`을 재사용합니다.

- `caption`을 유지합니다.
- column header에는 `scope="col"`을 사용합니다.
- 숫자 정렬은 기존 `.align-right` 패턴을 확인합니다.
- 텍스트 정렬은 기존 `.align-left` 패턴을 확인합니다.
- 기존 table variant가 있으면 새 modifier를 만들지 않습니다.

## 14. Date Picker 규칙

Date picker는 기존 input component를 내부에서 재사용합니다.

```html
<div class="component-datepicker">
  <div class="component-input">
    <div class="input-field">
      <input class="datepicker-btn-trigger" type="text" />
      <span class="input-field-btn datepicker-state">
        <span class="hide-txt">달력</span>
        <i class="ico-calendar ico-normal"></i>
      </span>
    </div>
  </div>
</div>
```

핵심 class:

```text
component-datepicker
component-input
input-field
datepicker-btn-trigger
input-field-btn
datepicker-state
ico-calendar
ico-normal
hide-txt
```

기존 date picker JS와 trigger class를 변경하지 않습니다.

## 15. Swiper / Carousel 규칙

Swiper는 Swiper의 필수 구조를 유지합니다.

```html
<div class="component-swiper">
  <div class="swiper-container">
    <div class="swiper-wrapper">
      <div class="swiper-slide">
        ...
      </div>
    </div>
  </div>
</div>
```

Carousel은 기존 프로젝트의 추가 wrapper와 navigation 구조를 유지합니다.

```text
component-carousels
component-carousel
swiper-wrapper
swiper-slide
swiper-button-prev
swiper-button-next
swiper-pagination
```

`data-props-*`는 기존 JS API가 기대하는 이름을 그대로 유지합니다.

새 `data-props-*`를 만들기 전에 관련 JavaScript 구현을 검색합니다.

## 16. Snackbar 규칙

Snackbar root는:

```html
<div class="component-snackbar">
  ...
</div>
```

동적으로 생성되는 내부 구조는 기존 구현을 확인합니다.

기존 trigger가 있다면 `.btn-snackbar`, `.toast-trigger-btn` 등 기존 class와 연결 관계를 유지합니다.

## 17. Icon 규칙

기존 icon은 `.ico-normal`, `.ico-calendar` 등 프로젝트 icon naming을 사용합니다.

새 icon class를 만들기 전에 `src/guide/pages/components/icon.html`과 icon SCSS를 확인합니다.

장식용 icon은 기존 `aria-hidden="true"` 패턴을 유지합니다.

접근성 텍스트가 필요한 icon은 `.hide-txt` 등 기존 프로젝트 방식을 재사용합니다.

## 18. Guide 파일 자체의 클래스와 실제 제품 컴포넌트를 구분

`src/guide/pages/components/`에는 component preview를 위한 다음과 같은 guide 전용 class도 존재합니다.

```text
uid-*
prototype-*
code-*
code_preview
code-group
code_info
btn_codecopy
ui_btnCodeCopy
ui_code_content
```

이 클래스들은 **guide 문서/샘플 페이지용**입니다.

실제 제품 UI를 구현할 때 guide 전용 wrapper를 복사하지 않습니다.

예를 들어:

```text
uid-component
uid-title02
uid-list
uid-codeblock
code-group
btn_codecopy
prototype-group
prototype-item
prototype-tit
prototype-subtit
```

등은 제품 컴포넌트 class와 혼동하지 않습니다.

실제 컴포넌트 class와 guide 문서 class를 먼저 구분합니다.

## 19. 새 컴포넌트 생성 체크리스트

새 컴포넌트를 만들기 전에:

- [ ] `src/guide/pages/components/`에 유사 컴포넌트가 있는가?
- [ ] 동일 class가 이미 존재하는가?
- [ ] 동일 HTML 구조가 이미 존재하는가?
- [ ] 기존 SCSS가 있는가?
- [ ] 기존 JavaScript 초기화가 있는가?
- [ ] 기존 `data-*` API가 있는가?
- [ ] 기존 accessibility pattern이 있는가?
- [ ] 기존 mixin/variable을 재사용할 수 있는가?

새 class/구조가 정말 필요한 경우에만 생성합니다.

## 20. Antigravity 작업 원칙

AI는 컴포넌트 구현 요청을 받으면 먼저 관련 guide 파일을 읽습니다.

권장 탐색 순서:

```text
요청
 ↓
src/guide/pages/components/{유사 컴포넌트}.html
 ↓
src/assets/styles/ 검색
 ↓
src/assets/scripts/ 검색
 ↓
실제 사용처 검색
 ↓
기존 패턴 재사용
 ↓
필요한 부분만 구현
```

guide example과 실제 제품 코드가 서로 다르면 실제 실행 코드와 lint/build 설정을 우선하고, 차이가 중요한 경우 보고합니다.
