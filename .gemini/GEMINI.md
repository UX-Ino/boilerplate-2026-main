<!-- Gemini / Antigravity 에이전트 전용 프로젝트 가이드라인 -->

# GEMINI.md — Gemini Agent Guidelines for boilerplate-2026-main

This document defines execution rules for Antigravity & Gemini agents working on `boilerplate-2026-main`.

## Workspace Stack Context
- **Project**: Web UI Publishing & Front-end Boilerplate (Node >= 20, Gulp, Webpack, SCSS, HTML5, Playwright).
- **Core Guidelines Source**: `AGENTS.md` and `src/` directory conventions.

## Key Rules
1. **HTML Modification**: Only modify inside `<div id="content" role="main"><!-- AI 작업 구역 --></div>` inside `sample.html` derived layouts.
2. **SCSS REM Mixin**: All rem values must be written via `@include rem(property, values...)`.
3. **No CSS `gap`**: Use `margin` for element spacing or `@include flex-grid(...)` mixin.
4. **Verification**: Always run `npm run checkstyle` or `npm run checkhtml` after modifications.
5. **Korean Output Rule**: Never end Korean sentences with `:`. Use `.`, `?`, or `!`.
