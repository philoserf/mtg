---
title: Colophon
description: "How Paper Magic is designed, set, written, and built."
lastmod: 2026-12-16
---

## Design

The site is laid out like a card on the table. Pages sit on parchment with ink-dark text, and a featured post, a Start here entry, and each post's header are drawn as cards: a black border with rounded corners, a name bar, and a type line. A bar in the five colors of mana runs under the site header. The motto on the home page and the About page is set as flavor text, borrowed from Knotvine Mystic. The site follows your device between light and dark. No game art, mana symbols, or card fonts are used: the frames are drawn with color and borders alone.

## Typefaces

Text and headings are set in your device's own serif: New York on Apple devices, then Iowan Old Style, Charter, Georgia, or Cambria. Navigation and small labels use the system sans-serif, and code the system monospace. No webfonts are served, with one exception: a post with mathematics loads [KaTeX](https://katex.org/), which brings its own fonts to set the equations.

## Writing

Every post begins as a note in my [Obsidian](https://obsidian.md/) vault. A script turns a finished note into a page for this site and opens a pull request; the post goes live when that request merges.

## Tools

The pages are built with [Hugo](https://gohugo.io/), with [Task](https://taskfile.dev/) running the build and checks and [Bun](https://bun.com/)’s formatter tidying the source. Diagrams are drawn by [Mermaid](https://mermaid.js.org/) on the posts that have them. A [Cloudflare Worker](https://workers.cloudflare.com/) serves the built site and rebuilds it each morning, so a post dated ahead appears on its day. The source is on [GitHub](https://github.com/philoserf/mtg).

## Notices

The [disclaimer]({{< relref "disclaimer" >}}) carries Wizards of the Coast’s Fan Content notice. As the Fan Content Policy asks, the site’s own writing is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/); the source code is under the MIT License.
