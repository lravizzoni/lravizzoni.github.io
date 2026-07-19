# lravizzoni.github.io

Personal academic website of **Lorenzo Ravizzoni** — applied microeconomist,
PhD candidate in Economics at Duke University.

Live at <https://lravizzoni.github.io>. Built with [Jekyll](https://jekyllrb.com/)
and served by GitHub Pages. Originally based on the
[Academic Pages](https://github.com/academicpages/academicpages.github.io)
template, since rebuilt with a bespoke, dependency-light design system.

## Run locally

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

If SCSS compilation fails with an "Invalid US-ASCII character" error, your shell
locale is not UTF-8. Prefix commands with `LANG=C.UTF-8 LC_ALL=C.UTF-8`.

## Editing content

- **Site & profile:** `_config.yml` (name, employer, email, social links). The
  homepage contact row and sidebar reveal Google Scholar / ORCID automatically
  once those URLs are filled in.
- **Homepage:** `_pages/about.md` (hero: positioning, research statement,
  research areas).
- **Publications / policy work:** add one Markdown file per item under
  `_publications/`. Set `category` to `journal`, `wp`, `progress`, or `policy`
  (labels defined in `_config.yml`); the Research page shows a category heading
  only when it has entries. The Markdown body becomes the expandable abstract.
- **Teaching:** add files under `_teaching/` (until then the page shows a
  placeholder). **CV:** replace `files/CV.pdf`.
- **Navigation:** `_data/navigation.yml`.

## Design system

- **Tokens:** `_sass/_tokens.scss` — colour, type scale, spacing, and motion as
  CSS custom properties. Light/dark follow the OS preference and an explicit
  `[data-theme]` override (theme toggle in the nav, persisted to `localStorage`).
- **Styles:** `_sass/site/*` (reset, base, layout, components, home, syntax,
  utilities), compiled via `assets/css/main.scss`. No CSS framework.
- **Type:** Lora (serif body) + Raleway (sans headings), self-hosted under
  `assets/fonts/` (latin subset, variable weight).
- **Icons:** inline SVG in `_includes/icons/`. No icon fonts, no jQuery — the
  only script is `assets/js/site.js` (theme toggle).

Licensed under the MIT License (see `LICENSE`).
