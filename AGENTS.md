# AGENTS.md

## Cursor Cloud specific instructions

This repository is the **Academic Pages** template: a static personal/academic
website built with **Jekyll** (via the `github-pages` gem). There is no backend,
database, or test suite — the "app" is the generated static site.

### Services

- **Jekyll dev server** — the only service. Serves the site at
  `http://localhost:4000/` and live-rebuilds on changes to Markdown/HTML content.
  Note: changes to `_config.yml` require restarting the server (Jekyll does not
  hot-reload config).

### Run / build / lint

- Ruby gems install to a project-local `vendor/bundle` (configured via
  `bundle config set --local path 'vendor/bundle'`); `Gemfile.lock`, `vendor/`,
  and `.bundle/` are gitignored, so `bundle install` regenerates them.
- Run the site (dev): `bundle exec jekyll serve -l -H 0.0.0.0`. Use `-H 0.0.0.0`
  (not the README's `localhost`) so the server is reachable for testing in this
  environment. Optionally append `--config _config.yml,_config_docker.yml`.
- Build only (no server): `bundle exec jekyll build` (output goes to `_site/`).
- JavaScript bundle: `npm run build:js` runs `uglifyjs` to regenerate the
  committed `assets/js/main.min.js`. Only run this if you change files under
  `assets/js/`; otherwise avoid it, since it rewrites a committed artifact.
- There is no automated test suite and no linter configured. "Testing" a change
  means confirming the affected page renders correctly in the running site.

### Content model

Site content lives in the `_*` collection folders (`_posts`, `_publications`,
`_talks`, `_teaching`, `_portfolio`, `_pages`). Adding a Markdown file with the
right front matter makes it appear on the corresponding listing page (e.g. a new
`_posts/YYYY-MM-DD-slug.md` shows up at `/year-archive/`).
