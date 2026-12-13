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
- Bullets lead with the result: the outcome first, then the mechanism. When the
  source has a number, put it up front. Keep every fact when tightening.
- Fix length in the wording first, then list or section spacing, then page
  margins. Do not shrink the font.
- Commit the rebuilt PDF with the source, in the same commit.
- The release download link serves an asset uploaded to the release, not the
  file in git. After the PDF changes, upload it as the release asset too, or
  the published link keeps serving the old one.
- One release, tagged `resume`, refreshed in place. Do not create versioned
  tags or releases: nothing consumes an old résumé, and a version only forces a
  choice between mutating it and inventing the next number.
- The pre-commit identifier gate scans staged lines. Lines that carry the
  owner's published contact details end in `pii-allow` for that reason; keep
  the marker when editing them, and do not add personal data anywhere else.
- Dates are month precision, `Mar 2026`, and the current role ends in `Present`.
- The file is public. Nothing goes in it that the owner has not chosen to
  publish; client work is described in general terms.
- No pull requests. One owner, no CI, no branch protection: commit and push to
  `main` directly, with the rebuilt PDF in the same commit.

## Licence

MIT. See `LICENSE`.
