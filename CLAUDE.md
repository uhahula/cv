# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file interactive CV/resume web application for Ombeni Aidani. The entire app lives in `index.html` — HTML, CSS, and JavaScript are all inlined. No frameworks, no dependencies, no build step.

## Running Locally

Open `index.html` in a browser. There is no build system, package manager, or dev server.

## Architecture

Everything is in `index.html` (~1320 lines), organized in three sections:

1. **CSS (lines ~8–506):** CSS custom properties on `:root` for dark theme, `[data-theme="light"]` override for light theme. Responsive breakpoint at 900px. Print stylesheet included.
2. **HTML (lines ~509–679):** Semantic markup with sticky nav, section-based layout (hero, skills, experience, portfolio, education), and a modal overlay.
3. **JavaScript (lines ~681–1317):** All logic is vanilla JS in a single `<script>` block.

### Key data structure

The `CV` object (line 685) is the single source of truth for all content. It has these top-level keys: `person`, `skills`, `experience`, `education`, `projects`. To update CV content, edit this object — changes take effect on page refresh.

### Rendering pattern

Modular `render*()` functions (renderHeader, renderChips, renderSkills, renderExperience, etc.) read from the `CV` object and inject HTML via `innerHTML`. They are all called from the IIFE `init()` at the bottom of the script.

### Portfolio filtering

The projects section has search, type filter, tag filter, and skill-highlight. Filter state is managed by a plain object passed to `applyPortfolioFilters()`. Filter option dropdowns are built dynamically from project data via `buildFilterOptions()`.

### Theming

Dark/light toggle uses `data-theme` attribute on `<html>` and CSS variable overrides. Theme preference persists in `localStorage` under key `"cv-theme"`.

### Keyboard shortcuts

`1`–`5` jump to sections, `T` toggles theme, `P` opens print dialog, `/` focuses portfolio search. These are bound in a global `keydown` listener.

## Editing Guidelines

- This is a single-file app by design. Do not split it into separate files unless explicitly asked.
- There are no external dependencies. Do not introduce npm, bundlers, or frameworks.
- The `CV` object is the only place content should be edited. Rendering functions should remain data-driven.
- CSS uses custom properties (`--accent`, `--bg`, `--panel`, etc.) defined on `:root`. Always use these rather than hard-coding color values.
- Skill levels are `"core"`, `"strong"`, or `"plus"` — these map to visual badge styles in CSS.
