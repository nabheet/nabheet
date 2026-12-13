# AGENTS.md

This repository holds the owner's resume: one LaTeX source, the PDF built from
it, and the profile README that GitHub renders on the profile page.

## Build

```bash
pdflatex nabheet_sandhu_resume.tex
```

Produces `nabheet_sandhu_resume.pdf` beside the source. The document is a plain
`article` with standard packages; XeLaTeX is not used, and no build system or CI
is involved.

## Verify before committing

- `pdfinfo nabheet_sandhu_resume.pdf` reports 2 pages.
- The build log contains no `Overfull` warnings.
- Render with `pdftoppm -png` and read the pages for margin and layout defects.

## Editing rules

- Two pages, always. A new bullet means shortening or removing another.
- Fix length in the wording first, then list or section spacing, then page
  margins. Do not shrink the font.
- Commit the rebuilt PDF with the source. The release download link resolves to
  the committed file, so a stale PDF ships a stale resume.
- Dates are month precision, `Mar 2026`, and the current role ends in `Present`.
- The file is public. Nothing goes in it that the owner has not chosen to
  publish; client work is described in general terms.
- No pull requests. One owner, no CI, no branch protection: commit and push to
  `main` directly, with the rebuilt PDF in the same commit.

## Licence

MIT. See `LICENSE`.
