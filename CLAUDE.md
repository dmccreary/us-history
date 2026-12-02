# CLAUDE.md — U.S. History Intelligent Textbook

This site is a level 2.9 interactive intelligent textbook built
with the mkdocs-material tools.

GitHub site: `https://dmccreary.github.io/us-history/`
Publishing site: `https://dmccreary.github.io/us-history/`

## Content Generation

When generating or editing any chapter content, load and follow all rules in
[`CONTENT-GENERATION-GUIDE.md`](CONTENT-GENERATION-GUIDE.md).

That file covers:

- Liberty the Bald Eagle mascot (file index, admonition format, placement rules, do's and don'ts)
- Markdown formatting rules (currency escaping, LaTeX math conflicts)

## MicroSims

All interactive components are in @docs/sims and conform to the
MicroSim for Education publishing guidelines: https://dmccreary.github.io/microsims/

See the README.md file for additional details.

## Build and Deploy

This book builds with both MkDocs Material and Zensical (the Rust-based
successor to MkDocs from the Material team) from the same `mkdocs.yml`.
Zensical is the one that actually deploys the live site, via
`.github/workflows/docs.yml` running `zensical build --clean`.

- Use the `zensical` conda env for `zensical build`/`zensical serve`, and the
  `mkdocs` conda env for `mkdocs build`/`mkdocs serve` — they can't share one
  env (conflicting `pymdown-extensions` requirements).
- `mkdocs build --strict` remains the authoritative link/nav checker; run it
  after any content change.
- Never start or kill `mkdocs serve`/`zensical serve` — the author runs those
  themselves in their own terminal.
- `hooks/mkdocs_serve_warning.py` is MkDocs-only (Zensical ignores `hooks:`
  entirely) and only warns on `mkdocs serve`, never `mkdocs build`.
- `overrides/main.html` supplies per-page `og:image`/`twitter:image` tags from
  a page's own `image:` frontmatter. Any page with `image:` also needs
  `social: {cards: false}` frontmatter, or the `social` plugin's own
  auto-generated card will double-emit those tags.