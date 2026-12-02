# bradyelster.github.io

Personal academic website built with [Quarto](https://quarto.org/) and deployed to GitHub Pages via GitHub Actions.

## How to add a new blog post or note

1. Create a new `.qmd` or `.md` file inside `blog/` or `notes/` (for example, `blog/my-post.qmd` or `notes/my-note.md`).
2. Add a minimal YAML header at the top:
   `---` / `title: "My Title"` / `date: 2026-05-01` / `description: "One-line summary."` / `categories: [Plasma Physics]` / `---`
3. Write standard Markdown and LaTeX math (`$...$` inline, `$$...$$` display); no HTML or CSS needed.
4. Preview locally if desired with `quarto preview`.
5. Publish by running `git add . && git commit -m "Add post" && git push` (GitHub Actions renders and deploys automatically on push to `main`).

## Updating the CV PDF

Replace `files/Elster_CurrentResume.pdf` (keeping the same filename) and push to `main`. Both the download button and inline PDF viewer on `cv.qmd` update automatically.

## Global KaTeX Macros

Available automatically on every page (configured in `_includes/head.html`):

- **Unit vectors:** `\ihat`, `\jhat`, `\xhat`, `\yhat`, `\zhat`, `\rhat`
- **Delimiters:** `\abs{x}`, `\LL ... \RR`
- **Derivatives & operators:** `\pderiv{n}{f}{x}`, `\tderiv{n}{f}{t}`, `\grad`
