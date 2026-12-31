# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Hugo source for mtg.philoserf.com (Paper Magic). Started from `philoserf/sandbox` and diverges freely; `README.md` lists the differences it started with.

## Content

`content/posts/` is output of the vault's `.scripts/publish.py` (`sync --site mtg`), one-way from the Obsidian vault. Never edit a post here: the next sync overwrites it, and a post with no vault note behind it is removed. `content/_index.md`, `content/about.md`, `content/colophon.md`, and `content/disclaimer.md` are written here by hand.

`DISCLAIMER.md` holds the one copy of Wizards' Fan Content notice, word for word from the [Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy). The Disclaimer page renders the whole file through the `disclaimer` shortcode, and the footer prints its quoted line on every page. Never reword the quoted line. The policy also asks that fan content be free to share and use without credit, so the site's writing is CC0, not the CC BY-NC-SA of `philoserf/site`.

## Commands

All commands use Task (Taskfile.yml). Run `task` or `task help` to see available tasks. `task check` is the gate: the strict build `wrangler.jsonc`'s `build.command` runs on every Workers Build.

## Architecture

Read [docs/adr/](docs/adr/) before proposing architectural changes. For a new decision, follow the existing records in style and structure, with the next four-digit number and a lowercase, hyphenated filename.

- **Config**: hugo.yaml. `enableGitInfo: true`: posts omit `lastmod` and fall back to the git date of their last change.
- **Layouts**: hand-rolled, no theme. `baseof.html` owns `<main id="main">`; templates override the `main-class` block.
- **Home page**: `params.home.featured` and `params.home.startHere` are `pageRef` lists resolved by `layouts/partials/resolve-pagerefs.html`, which fails the strict build on a broken ref. With no `featured`, the newest post is featured; with no `startHere`, the section is left out.
- **Shortcodes**: `callout` and `mermaid`, which `publish.py` emits for Obsidian callouts and mermaid fences.
- **Math**: `layouts/partials/math.html` loads KaTeX on posts with `math: true`. Goldmark passes `$$…$$` and `\[…\]` blocks through untouched (`markup.goldmark.extensions.passthrough`), so escapes like `\%` survive; inline `$…$` is not passed through, because prices in prose would pair up, so inline math must avoid backslash-punctuation escapes.
- **Generated text files**: `robots.txt`, `site.webmanifest`, `llms.txt` render from `layouts/` via custom output formats on the home page.
- **Theme colors**: `params.themeColor` must match `--background-color` in `assets/css/style.css`.

## Deployment

A Cloudflare Worker at `mtg.philoserf.com`, deployed by Workers Builds on every push to `main`. `wrangler.jsonc`'s `build.command` is the whole build; it fetches full history first because Workers Builds clones shallow. A daily cron runs `worker.js`, which POSTs the deploy hook (secret `DEPLOY_HOOK`) so future-dated posts go live.
