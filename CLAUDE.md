# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a portfolio website for Rachel Weiss built with Astro 5.1.2, a static site generator. The site showcases design and art projects with a focus on performance and clean architecture.

## Git Workflow

- **Commit frequently** so every change is tracked. Commit after each finished change (each fix, feature or content update) without waiting to be asked, with a short descriptive message. Commit before starting a large or risky change, too.
- Work and commit directly on `main`.
- **"Publish" means push.** When the user says "publish" or "commit and publish", commit any outstanding changes, make sure they are on `main`, and push to `origin/main`. The site auto-deploys on every push to `main`, so no further confirmation is needed.
- Do not push unless the user asks to publish or push.
- Run `npm run build` before publishing, and don't push if it fails.

## Development Commands

```bash
npm run dev      # Start development server on localhost:4321
npm run build    # Build for production (outputs to ./dist)
npm run preview  # Preview production build locally
```

## Architecture

### Content Collections
Portfolio projects are managed through Astro's content collections in `/src/content/work/`. Each project is a Markdown file with frontmatter validated by the schema in `src/content.config.ts`:

```typescript
{
  title: string
  description: string
  publishDate: Date
  tags: string[]
  img: string          // Path to image in /public/assets/
  img_alt?: string
  pagesDir?: string    // Directory of page images (e.g., /assets/work/abcsbook)
  pageCount?: number   // Number of pages in the directory
}
```

Multi-page projects store pre-rendered page images in `/public/assets/work/[project]/page-N.jpg`. The `PageGallery` component renders these as a thumbnail grid with GLightbox for fullscreen viewing.

### Page Structure
- **File-based routing**: Pages in `/src/pages/` map directly to routes
- **Current site (`/`)**: `src/pages/index.html` is a standalone single-file site (inline CSS/JS, hash routing such as `#about` and `#case-beautiful-minds`). It is **light mode only**. Projects are listed on the home page (there is no separate Work page). Its images, videos and résumé PDF are in `public/`. Content still to be filled in is tracked in `TO-FINISH.md`. It does not use the Astro components or content collections.
- **Old site (`/v2`)**: The previous Astro site lives in `src/pages/v2/`. Its internal links must start with `/v2/`
- **Dynamic routes**: Work pages use `v2/work/[...slug].astro` for individual project pages
- **Layout inheritance**: All `.astro` pages extend `BaseLayout.astro` which handles common elements

### Component Architecture
Components in `/src/components/` are self-contained Astro components that:
- Use scoped styles within `<style>` tags
- Accept props with TypeScript interfaces
- Handle both light/dark theme variants through CSS custom properties

### Styling System
- Global styles in `/src/styles/global.css` define CSS custom properties
- Theme colors use semantic naming (e.g., `--accent-purple-light`, `--gray-999`)
- Responsive breakpoints: 50rem (tablet), 20rem (mobile)
- Old site (`/v2`) only: dark/light theme toggled via `data-theme` attribute on `<html>`

## Deployment

The site is self-hosted on Rachel's own computer and auto-deploys on every push to `main`:
- Production URL: https://rachelweiss.org
- Build artifacts from `./dist` directory

## Key Files

- `astro.config.mjs` - Astro configuration (site URL, integrations)
- `src/content.config.ts` - Content collection schemas
- `src/components/Icon.astro` - Icon system using SVG sprites
- `src/components/ThemeToggle.astro` - Dark/light mode switcher