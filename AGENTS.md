# Rachel Weiss portfolio

Astro site for Rachel Weiss's design and art portfolio, served at https://rachelweiss.org.

## Git workflow

- Work and commit directly on `main`.
- Commit after each finished change (fix, feature or content update) without waiting to be asked, and before starting a large or risky change.
- Don't push unless asked. "Publish" means commit anything outstanding and push `main` to `origin`. The site is self-hosted on Rachel's computer and auto-deploys on every push to `main`, so no further confirmation is needed.
- Run `npm run build` before publishing, and don't push if it fails.

## Commands

- `npm run dev`: localhost:4321
- `npm run build`: outputs to `dist/`
- `npm run preview`

## Structure

- The live site at `/` is `src/pages/index.html`: a standalone single-file page (inline CSS and JS, hash routes like `#about`). It is light mode only, lists projects on the home page, and does not use the Astro components or content collections. Its media and résumé PDF are in `public/`.
- `TO-FINISH.md` tracks content Rachel still has to supply for that page.
- The old Astro site lives under `src/pages/v2/`. Its internal links must start with `/v2/`. Its projects are Markdown in `src/content/work/` (schema in `src/content.config.ts`), and multi-page projects keep page images at `public/assets/work/<project>/page-N.jpg`.
