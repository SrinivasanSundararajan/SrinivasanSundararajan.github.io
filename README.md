# SrinivasanSundararajan.github.io

Personal portfolio site, published via GitHub Pages at:
**https://srinivasansundararajan.github.io**

## Live Setup

- **Hosting**: GitHub Pages, served directly from the `main` branch (no build step / GitHub Actions workflow configured).
- **Entry point**: `index.html` is a static, self-contained page (inline CSS, no external assets or build tooling) — this is what actually renders at the site root.
- **Secondary page**: `leetcode.html` shows LeetCode stats. It fetches data client-side at page load, trying in order:
  1. `https://leetcode.com/graphql`
  2. `https://leetcode-api-fawn.vercel.app/<username>` (fallback)
  3. `https://leetcode-stats-api.herokuapp.com/<username>` (fallback)
- **Navigation**: `index.html` links to `leetcode.html` and back.

## Current Baseline (content)

The site presents:
- **About**: Staff Software Engineer summary (14+ years, distributed systems, performance optimization, cloud-native migrations).
- **Skills**: Core expertise, languages, frameworks, performance/systems tooling, cloud & architecture, dev tools, databases, operating systems.
- **Work Experience**:
  - Staff Software Engineer — Synopsys (May 2012 – Present)
  - Software Engineer I — Markit on Demand (March 2011 – May 2012)
- **Education**:
  - M.S. Computer Engineering — Syracuse University (2008–2010)
  - B.E. Electrical & Electronics Engineering — Anna University (2004–2008)
- **Contact**: GitHub, LinkedIn, Email, and a link to the LeetCode stats page.

## Repository Structure

```
index.html      # Live homepage (static HTML/CSS)
index.md        # Jekyll-flavored markdown source of the same content (currently unused by the live page — no _config.yml/theme wired up)
leetcode.html    # LeetCode stats page (client-side fetch with fallbacks)
```

> Note: `index.md` and `index.html` are maintained in parallel and should be kept in sync when updating content, since `index.html` is the one actually served.

## Making Changes

1. Edit `index.html` (and mirror the change in `index.md` if keeping it as a content source).
2. Commit and push to `main` — GitHub Pages redeploys automatically, typically within a minute or two.
3. Verify at https://srinivasansundararajan.github.io
