# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio website for a Taiwanese developer, built with Vue 3 and Vite. It is a single-page static site with no backend.

## Commands

```bash
npm run dev       # Start Vite dev server
npm run build     # Build for production (outputs to dist/)
npm run preview   # Preview the production build locally
```

No test or lint scripts are configured.

## Architecture

**Entry point:** `index.html` → `src/main.js` mounts `src/App.vue` to `#app`.

**Component layout (top to bottom in App.vue):**
- `AppHeader` — sticky nav with logo and mobile hamburger toggle; smooth-scrolls to `#home`, `#about`, `#contact`
- `HeroSection` — intro banner with profile image and social icons
- `AboutSection` — two skill lists (current + learning) with profile photo
- `WorksSection` — portfolio grid of three projects

Each section is self-contained with scoped styles. All sections use the same responsive breakpoints: desktop ≥1024px, tablet 768–1023px, mobile <768px.

## Key Conventions

- **Options API**, not Composition API — keep new code consistent with existing components.
- Path alias `@/` resolves to `./src/` (configured in `vite.config.js`).
- Sass is installed but not actively used; current files use plain CSS in `<style scoped>` blocks plus global `src/style.css` and `src/normalize.css`.
- The `.vscode/extensions.json` recommends Vue.volar — use Volar (not Vetur) for Vue tooling.
