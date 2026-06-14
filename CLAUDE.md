# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Jekyll static site for **Internet2 CLASS** (Cloud Learning and Skills Sessions), a workforce development program for research and higher education. The site is deployed via GitHub Pages using a remote theme (`raviriley/agency-jekyll-theme`).

## Commands

```sh
bundle install          # install dependencies (do this first)
bundle exec jekyll serve --trace   # local dev server at http://localhost:4000
bundle exec jekyll build           # build static output to _site/
```

After any change to `Gemfile`, run `bundle update`.

## Architecture

### Remote Theme Pattern

The site uses `remote_theme: raviriley/agency-jekyll-theme` in `_config.yml`. This means most layouts and includes are **inherited from the upstream gem** and not present in this repo. Only files that override or extend the theme exist locally. The local `_layouts/`, `_includes/`, `_sass/`, and `assets/` directories override their upstream counterparts.

### Content Lives in `_data/sitetext.yml`

Nearly all visible site text — section titles, body copy, event tables, navigation labels — is stored in `_data/sitetext.yml` under locale keys (e.g., `en`, `en-US`). The `en-US` locale key simply aliases `en` via YAML anchors (`<<: *DEFAULT_EN`). **Editing event listings, section text, and the incubator description all happen here**, not in HTML files.

Templates pull content with patterns like:
```liquid
{{ site.data.sitetext[site.locale].calendar.body | markdownify }}
```

### Navigation

`_data/navigation.yml` drives the navbar. Nav items can link to a page `url` or scroll to an on-page `section` anchor. The section anchor must match the `section:` key defined in `sitetext.yml` for that block.

### Styling

`assets/css/agency.scss` is the entry point — it reads color and image variables from `_data/style.yml` and imports all partials from `_sass/`. To change the primary accent color, `contact-image`, or `header-image`, edit `_data/style.yml`.

### Pages

- **Home page** (`index.md`, layout `home`): renders `navheader.html` + all major section includes in sequence.
- **Custom pages** (`learningmodules.md`, `resources.html`, `pastevents.html`, `legal.md`): use the `page` layout, which wraps content in a container with the standard non-home navbar. Set `background: grey` in front matter for a light background.
- **Portfolio** (`_portfolio/*.md`): each file generates a portfolio grid card; image/caption metadata lives in YAML front matter.

### Key Configuration (`_config.yml`)

- `remote_theme` — points to upstream theme; changing this version can affect all layouts
- `locale` — controls which `sitetext.yml` and `navigation.yml` block is active (currently `en-US`)
- `email` — used in contact templates and the privacy policy page
- `logo.path` / `logo.height` — logo image config

### `_site/` Directory

This is the Jekyll build output and should not be edited directly. It is committed to the repo (no `.gitignore` excludes it), which means GitHub Pages can serve the pre-built site. When serving locally, Jekyll regenerates this directory automatically.
