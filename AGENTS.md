# Website Project Rules (`bradyelster.github.io`)

This repository is being rebuilt from Franklin.jl to a **Quarto Website** (`type: website`) deployed via GitHub Actions to GitHub Pages.

## 1. Branch & Deployment Safety
- **Work exclusively on branch `quarto-revamp`.**
- Never commit to, merge into, or overwrite `main` or `gh-pages` without explicit user approval.
- Never push live changes until the user gives final sign-off at Check-In Gate 4.
- Quarto CLI is installed locally at `~/.local/bin/quarto` — ensure `export PATH="$HOME/.local/bin:$PATH"` when running `quarto` commands.

## 2. Target Architecture & Navigation
Five separate top-level pages (multi-page site, NOT a single scrolling page):
1. **Home / About** (`index.qmd`): Clean text-first introduction and concise profile/contact links.
2. **Research** (`research.qmd`): Dedicated research vision page (themes, narratives, figure slots, publication/preprint links).
3. **Notes** (`notes.qmd` + `notes/`): Searchable, filterable Quarto listing of lecture/study notes with optional PDF support.
4. **Blog** (`blog.qmd` + `blog/`): Quarto listing (renamed from Posts). Currently displays "Posts coming soon." until the author publishes original posts.
5. **CV** (`cv.qmd`): Clean web layout with an inline embedded PDF viewer and a direct PDF download link (`files/Elster_CurrentResume.pdf`).

## 3. Strict Negative Constraints
- **NO Teaching section:** Never migrate `teaching.md` or add Teaching to navigation.
- **NO homepage hero banner:** Delete and never use `au_header.jpg` or any hero background image.
- **NO institutional/university logo strips:** Keep all affiliations understated in plain text only.
- **NO fabrication:** Never invent research claims, papers, bio details, or CV entries. Use clearly marked `[TODO]` placeholders or ask the user directly.
- **NO AI-generated placeholder blog posts:** Old files under `posts/` are deleted; `blog/` stays clean with a "Posts coming soon." notice until the user writes posts.
- **NO dead/empty links in Notes:** Fix broken note links and delete empty `[]()` links that go nowhere.
- **NO em-dashes (`—`):** Never use em-dashes anywhere in site prose, captions, headings, or list items; use commas, parentheses, colons, periods, or middle dots instead.

## 4. Authoring, Styling & Math Standards
- **Zero HTML/CSS for day-to-day writing:** Adding a note or blog post must require only dropping a `.qmd` (or `.md`) file into `notes/` or `blog/` and running `git push`.
- **Single stylesheet:** All styling customizations belong in `styles.scss`.
- **Visual direction:** Clean academic editorial typography inspired by David Hosking's website (warm paper background `#fffdf8`, crisp ink `#1b1b1b`, muted slate/taupe metadata `#5f5b53`, subtle crimson accent `#8a1c1c`, serif editorial display + readable serif body, generous whitespace, hairline rules) adapted to a multi-page Quarto website.
- **Mobile-first (`375px`) & Desktop (`1440px`):** Collapsible navbar, readable line length, generous touch targets, zero horizontal page overflow.
- **Math rendering (KaTeX):**
  - Use `html-math-method: katex`.
  - Display math blocks (`.katex-display`) MUST scroll horizontally inside their own container (`overflow-x: auto; overflow-y: hidden; max-width: 100%;`) so wide equations never cause horizontal page overflow on mobile.
  - Global KaTeX macros configured: `\ihat`, `\jhat`, `\rhat`, `\zhat`, `\yhat`, `\xhat`, `\abs`, `\LL`, `\RR`, `\pderiv`, `\tderiv`, `\grad`.
  - **Excluded macros (do NOT configure):** `\phihat`, `\bb`, `\vp`, `\ellip`.

## 5. Subagent Ownership
- **`site-architect`:** `_quarto.yml`, `styles.scss`, `_includes/`, `notes/_metadata.yml`, `blog/_metadata.yml`, page templates/listings, math overflow & KaTeX macro config, `.github/workflows/publish.yml`.
- **`content-migrator`:** Auditing/removing legacy Franklin.jl files, migrating `notes/` and `cv.qmd` (with embedded PDF), fixing math delimiters and broken links, cleaning up unused assets, dropping `teaching.md`, `posts/`, and `au_header.jpg`.
- **`research-framer`:** Designing `research.qmd` layouts and interviewing the user to draft accurate research content.
- **`mobile-qa`:** Running `quarto preview`, capturing and auditing `1440px` and `375px` screenshots via the browser subagent, verifying equation overflow, navbar collapse, broken links, console errors, and leftover Franklin artifacts.
