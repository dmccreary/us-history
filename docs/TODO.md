# Migration TODO

Notes left by the MkDocs -> Zensical migration (2026-12-01). This file is
excluded from the built site via `exclude_docs: **/TODO.md`.

## Pre-existing content gaps (not fabricated, not fixed)

- `docs/sims/index.md` has `image:`/`og:image:` frontmatter pointing at
  `sims/index-screen-image.png`, which does not exist anywhere in the repo.
  `social: {cards: false}` is set on that page, so the live `og:image`/
  `twitter:image` tags resolve to that one dead URL instead of falling back
  to an auto-generated card. Add a real screenshot at that path, or remove
  the `image:`/`og:image:`/`social:` frontmatter from that page, to fix this
  properly.
