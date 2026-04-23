# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository contents

This repo currently contains a single file: `main` (no extension) — a self-contained HTML prototype of the **Talentum** landing page, a Spanish-language casting platform that connects actors with film/TV/theater projects in Mexico and Latin America.

There is no build system, package manager, test suite, or linter configured. Content, styles, and markup all live in `main`.

## Working with `main`

- Despite the name, `main` is an HTML document (`<!DOCTYPE html>`). Preview it by opening it directly in a browser, e.g. `xdg-open main` or `python3 -m http.server` then visit `/main`. Renaming to `main.html` is not done — preserve the existing filename unless the user asks to rename.
- All CSS is inline inside a single `<style>` block in `<head>`. Keep new styles there rather than introducing external stylesheets, to preserve the single-file prototype shape.
- There is no JavaScript. Nav links, filter `<select>` elements, "Ver más" links, and the login button are non-functional placeholders — treat them as visual stubs unless asked to wire up behavior.
- UI copy is Spanish. Match the existing voice when adding sections (e.g. "Castings Destacados", "Cómo Funciona").

## Design tokens (from inline CSS)

- Primary / text: `#0A1F44` (navy)
- Accent (CTA): `#F5C518` (yellow)
- Background: `#ffffff`
- Fonts: `Playfair Display` (headings, serif), `Lato` (body, sans-serif), loaded from Google Fonts
- Responsive breakpoint: `@media (max-width: 768px)` collapses `.filters` and `.casting-list` to single columns

Reuse these values for any new components rather than introducing new colors or fonts.

## Branch workflow

The active working branch is `claude/add-claude-documentation-bDee0`. The canonical branch is `main` (the git branch, unrelated to the file also called `main`). Push work to the feature branch with `git push -u origin <branch>`; do not push directly to the `main` branch without explicit instruction.
