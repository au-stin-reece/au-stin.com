# au-stin.com

au_stin's personal site (au-stin.com). Static [Astro](https://astro.build), no client JavaScript.

## Run locally

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs dist/
npm run preview  # serves dist/
npm run check    # type-check
```

## Add a post

Create `src/content/writing/<slug>.md`. The filename becomes the URL (`/writing/<slug>/`).

```md
---
title: On something
date: 2026-12-12
summary: One sentence for the index, RSS, and link previews.
draft: false # optional; true keeps it off the site and out of RSS
---

Post body in Markdown.
```

Projects on the home page live in `src/data/projects.ts`.
