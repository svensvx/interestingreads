# interestingreads

Hugo site for https://interestingreads.net: a list of interesting writings curated by Sven Schnieders. It uses the design of svenschnieders.com and unfashionable.blog.

## Commands
- Preview: `hugo server` (local Hugo may be newer than the deploy version; check deprecation warnings)
- Build like the deploy: `hugo --gc --minify --baseURL "https://interestingreads.net/"` (writes `public/`, which is git-ignored)
- Deploy: push to `main`. The GitHub Action `.github/workflows/hugo.yml` builds with Hugo 0.145.0 (extended) and publishes to GitHub Pages.

## Content
- One file per entry in `content/posts/`: `title`, `description` ("**Author** – abstract"), `date` (original publication date; the list shows its year), `publishDate` (when it was added; the list is sorted by it, newest first), `externalLink`, `draft`.
- `content/about.md` is the About page.

## Architecture
- `layouts/_default/baseof.html` is the page shell; `list.html` is the home page, `single.html` the About page and the entry pages, `404.html` the "not found" page.
- `assets/style.css` and `layouts/partials/head-scripts.html` are copies. The source is `~/projects/svensvx.github.io/mockup/` (`style.css` and `build.ts`); `bun mockup/build.ts` there writes the copies. Do not edit them here.
- The CSS is inlined into every page (`partials/head.html`), so a page needs no CSS request.
- There are no tag or category pages (`disableKinds` in `hugo.toml`).

## Gotchas
- Keep the templates compatible with Hugo 0.145.0 (the deploy version) and with the current Hugo. Removed in newer versions: the `minify` config key and `.Site.Author`.
- List links open in a new tab, as before the redesign.
- Do not commit `public/` or `resources/`. The deploy builds into `public/` without emptying it first, so committed files stay online (old tag pages did until December 2026).
