# sidereal

Personal blog by Zack Linkletter, built with Astro and MDX. Posts live in the `src/content/posts` collection; some include React islands ported from the old Gatsby site.

## Requirements

- Node 26 (`nvm use` reads `.nvmrc`)
- npm

## Commands

| Command | Description |
| --- | --- |
| `npm install` | Install dependencies |
| `npm run dev` | Start the dev server at `http://localhost:4321` |
| `npm run build` | Build the static site to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npx astro check` | Type-check the project |

## Writing a post

Create `src/content/posts/<folder>/index.mdx` with frontmatter:

```mdx
---
title: my post
date: 2026-01-01
description: short excerpt shown on cards and in metadata
tags:
  - General
slug: "/posts/my-post"
---

Post body...
```

The URL comes from `slug` (keep it stable). Headings inside the body should start at `##`; they feed the sticky table of contents automatically. Any assets or widget components go next to `index.mdx` in the same folder.

## Project layout

- `src/pages/` — routes (`/`, `/posts`, `/posts/[slug]`, `/tags`, `/tags/[tag]`, `/404`, `/rss.xml`)
- `src/content/posts/` — MDX posts and their local widgets/assets
- `src/content.config.ts` — post schema (title, date, description, tags, slug)
- `src/layouts/Base.astro` — page shell, SEO/meta, theme toggle, header
- `src/styles/global.css` — design tokens and site styles (shared palette/fonts with linkletter.dev)
- `public/` — favicons, manifest, robots.txt

## Deployment

Static output (`dist/`) is deployed by GitHub Actions: pushes to `master` go to `s3://besidereal.com` (`besidereal.com`), and pull requests go to `s3://stg.besidereal.com` (`stg.besidereal.com`).

## AI Disclosure

AI agents were used to create the site template, themes, and website code. All written content (posts) is my own.
