# Lexlegis.ai — App Dashboard + Release Notes

A faithful clone of the `app.lexlegis.ai` V2 shell (sidebar, top bar, footer
status bar) with two pages:

| File | Purpose |
|---|---|
| `index.html` | Dashboard (home) — greeting, matter context, Welcome-to-V2 banner, Quick jump, Your matters. This is the entry point. |
| `release-notes.html` | Versioned release notes — new features, improvements and bug fixes per version, with per-version blog-style popups. |

**Flow:** on the dashboard, open the help menu (the **?** icon next to the bell)
and choose **Release Notes** to reach the release-notes page. The "Read more"
button on the Welcome-to-V2 banner links there too.

## Files

- `index.html` — dashboard page
- `release-notes.html` — release notes page
- `release-notes.css` — the app shell (design tokens, sidebar, top bar, footer,
  dark mode) **plus** release-notes-specific styles. Shared by both pages.
- `dashboard.css` — dashboard-only styles (layered on top of the shell).
- `assets/` — brand mark / favicon.

## Publishing a new release

Releases are staged in the **Changelog Google Sheet** (see the changelog
process). To publish to this page:

1. Open `release-notes.html` and copy the commented `<article class="rn-version">`
   template at the top of `#versionsList`.
2. Paste it as the first version block (newest on top), fill in the
   customer-facing summaries from the sheet's *External Summary* column, and set
   each item's `data-cat` (feat / enhance / fix) and `data-mod` (module).
3. Move the **Current** badge to the new version and update the hero + summary
   card. Add a matching row to the timeline (and an optional story `<template>`).
4. Commit through the normal labelled-PR flow; GitHub Pages redeploys on merge.

## Local preview

```bash
python3 -m http.server 8744
```

Then open <http://localhost:8744/index.html>.
