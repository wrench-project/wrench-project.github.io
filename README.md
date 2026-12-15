# wrench-project.github.io

Source for [wrench-project.org](https://wrench-project.org) — the website of the
WRENCH cyberinfrastructure simulation workbench. It is a single-page Jekyll site.

## Building locally

```bash
jekyll serve      # → http://localhost:4000
```

## Layout

| Path | What it is |
|------|------------|
| `index.html` | The site. Sections: hero (with the animated simulation demo), `#why`, `#how` (also answers the old `#framework`), `#features`, `#use-cases`, `#impact`, `#install`, `#publications` (cite), `#ecosystem`, `#about` (team), `#community` |
| `_layouts/default.html` | Page shell |
| `_layouts/redirect.html` | Shell for the stubs in `redirects/` |
| `redirects/` | Keeps the pre-2026 URLs alive (`/install`, `/about`, `/publications`, `/usages`, `/previousreleases`, `/presentations/`) by redirecting to the matching anchor |
| `_includes/` | `head`, `nav`, `footer`, `icon.html` (inline SVG icon set), `logo.html` and `mark.html` (the WRENCH logo as inline SVG) |
| `images/wrench-*.svg` | The WRENCH logo: mark only, horizontal (dark and light wordmark), and stacked |
| `assets/css/wrench.css` | The whole design system — one file, no framework |
| `assets/js/site.js` | All behaviour — vanilla JS, no dependencies |
| `_data/` | Content: releases, citations, team, funding |

## Editing content

Everything that changes regularly lives in `_data/`:

- **New release** → prepend an entry to `releases.yml`. Version, date, SimGrid
  version, and notes propagate to the nav, hero, install section, and footer.
- **Someone cited WRENCH** → `citations.yml`. `type:` must be one of `Journal`,
  `Conference`, `Workshop`, `PhD Thesis`, `Report` to appear in the chart.
  `self: False` marks an external group; `usage: True` marks work that built a
  WRENCH-based simulator.
- **Team change** → `team_current.yml` / `team_previous.yml`.
- **New grant** → `funding.yml`. Funding appears only in the footer statement,
  which lists entries with `acknowledge: true`; NSF award numbers are linked to
  nsf.gov automatically.

Counts on the page (releases, citations, contributors) are computed from these
files. `numbers.yml` holds only the figures that cannot be derived: lines of
code and the eduWRENCH module/simulator counts.

## Notes

- The logo files come from `WRENCH_editable_logos.pptx` (brand colours
  `#C51F28`, `#FF790B`, `#FFBA00`, wordmark `#303030` in Arial Bold, converted to
  outlines). `logo.html` draws the wordmark in `currentColor`, so the same include
  works on the dark hero and on white. `favicon.ico`, `favicon.svg`,
  `apple-touch-icon.png`, `images/logo-horizontal.png` (kept for external
  hotlinks) and `images/og-wrench.png` (social card) are all rendered from it.
- The hero's Gantt chart is an illustration, not a real WRENCH trace. Its bars are
  listed inline in `index.html` (`kind:start:end`, as % of the timeline);
  `site.js` animates it and leaves the finished state for no-JS/reduced-motion.

- Icons are inline SVG via `{% include icon.html name="github" %}` — add new ones
  to `_includes/icon.html`. There is no icon font.
- The citation chart's palette is validated for colour-vision deficiency; if you
  change it, re-check adjacent-pair separation.
- Long lists collapse to a preview behind a "Show all" button (`data-expand`),
  and expand automatically while a search or filter chip is active.
- Only the **current** release's API documentation is published under
  `/wrench/<version>/`; older versions are not hosted, and page names use
  underscores (`wrench_101.html`, `installation.html`).
