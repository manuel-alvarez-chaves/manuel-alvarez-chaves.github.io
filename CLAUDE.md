# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Manuel Álvarez Chaves's personal academic website, built on the [Academic Pages](https://academicpages.github.io/) Jekyll template (itself a fork of Minimal Mistakes). It deploys to GitHub Pages (`manuel-alvarez-chaves.github.io`) automatically when `master` is pushed. There's no separate build or deploy step and no test suite.

The last review of the website with Claude was on Oct 30, 2026. Manuel keeps a list of pending content updates (CV, About page, and so on) in `TODO.md`. It's excluded from the build in `_config.yml`. When working on the site, check it and tick off items as they're completed.

## Commands

```bash
bundle install                                # install Ruby deps (delete Gemfile.lock and retry if it fails)
bundle exec jekyll serve -l -H localhost      # local preview at localhost:4000 with livereload
docker compose up                             # same, in Docker (uses _config.yml,_config_docker.yml)
npm install && npm run build:js               # rebuild assets/js/main.min.js after editing assets/js/*.js
```

Jekyll does not pick up changes to `_config.yml` while serving. Restart the server after editing it.

## Structure

Most edits are content: Markdown files with YAML front matter. The theme code (`_layouts/`, `_includes/`, `_sass/`) rarely needs changing.

- **`_config.yml`** is the single source of site settings: author sidebar info and social links, `site_theme`, collections, and per-collection front-matter `defaults` (layout, `author_profile`, `share`, `comments`).
- **Collections** are `_publications/`, `_talks/`, and `_portfolio/` (shown as "Software" in the nav), plus `_posts/` for the blog. Each item is a Markdown file whose front matter drives how it renders. Copy an existing file in the same collection when adding a new one.
- **Publications page grouping:** `_pages/publications.html` groups entries by matching each publication's `category` front-matter value against the keys of `publication_category` in `_config.yml` (`books`, `manuscripts`, `conferences`). If a publication's `category` matches none of these keys, the page silently leaves it out.
- **`_pages/`** holds top-level pages (`about.md` is the homepage; `cv.md` embeds a PDF from `files/`). Header nav order is set in `_data/navigation.yml`. `tag-archive.html` and `sitemap.md` aren't in the nav but are linked from post tags and the footer, so keep them.
- **`files/`** holds static downloads (CV PDF, slides), served at `/files/<name>`. When the CV PDF is replaced with a new dated filename, update the iframe `src` in `_pages/cv.md`.
- The repo was trimmed of unused template material: the teaching collection, the talk map, `markdown_generator/`, sample pages and images, and the comments and authors data. The theme's `_includes/` and `_layouts/` still contain guarded code paths for these features, and that code is inert.
