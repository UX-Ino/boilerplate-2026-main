# SCSS 프로젝트 컨벤션

## REM
기존 rem mixin이 있으면 직접 단위를 만들지 않고 우선 사용합니다.

```scss
@include rem(font-size, 16);
@include rem(padding, 20 15);
@include rem(margin-bottom, 24);
```

## Font
기존 font mixin을 우선 사용합니다.

```scss
@include f12();
@include f14();
@include f16();
@include f18();
```

## Spacing / z-index
기존 spacing 정책을 우선하며, 프로젝트가 `gap`을 사용하지 않는다면 임의로 도입하지 않습니다.
기존 `$zindex-*` 변수가 있으면 직접 숫자를 사용하지 않습니다.
