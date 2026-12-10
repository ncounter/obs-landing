# AGENTS.md

## Setup
- Jekyll site, Ruby version from `.ruby-version`: `bundle install`, then `bundle exec jekyll serve --future` (http://localhost:4000).
- Docker alternative: `docker compose up`.

## Test & lint
- No tests or linters. Verify with `bundle exec jekyll build --future` (what Netlify runs for deploy previews, ~5s). Run it after any change to layouts, includes, plugins, `_config.yml` or the Gemfile.
- CI (`.github/workflows/build.yml`) runs the same build on every pull request to `master`.

## Conventions
- Blog posts live in `_posts/<category>/YYYY-MM-DD-slug.md`. Start from `_posts/MARKDOWN_TEMPLATE`; post-mortems use `_posts/deployments/MARKDOWN_TEMPLATE`. Post images go in `images/posts/`.
- Production builds omit `--future`, so posts dated in the future only appear on that date.
- Never edit the generated manuals (`help/manuals/obs-*-guide/`, `files/manuals/`): they are built from openSUSE/open-build-service-documentation and get overwritten.
- Pushing to `master` deploys to production through Netlify.
- Commit messages: the title says what changed, the body says why.
