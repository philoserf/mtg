# mtg

Hugo source for [Paper Magic](https://mtg.philoserf.com/): Mark Ayers' notes on Magic: The Gathering played with cards on a table. Served by a Cloudflare Worker at `mtg.philoserf.com`.

## What this repo is

The rendering half of a two-repo pipeline, like [philoserf/site](https://github.com/philoserf/site). The writing lives in an Obsidian vault; the vault's `publish.py` writes every note marked `status: publish` and `site: mtg` into `content/posts/` and opens a pull request here. Those posts are read-only output: edit the note, not the post.

Layouts, styles, Taskfile, and the Workers build come from [philoserf/sandbox](https://github.com/philoserf/sandbox), a staging copy of `site`. This repo started from it and diverges freely; nothing keeps the two in step. Differences from `sandbox` at the start:

- `baseURL`, the title, and the identity params in `hugo.yaml` (real, not placeholder)
- No vCard, and no Now, Uses, or books pages: About and Posts only
- The Worker's `name` and route in `wrangler.jsonc`, and a Thursday cron
- `index.html` leaves out Start here until `params.home.startHere` names posts
- `bunfig.toml` excludes `content/posts/`, as `site` does

## Tasks

```bash
task setup   # install dependencies via Homebrew
task dev     # hugo server -D -F (drafts + future content visible)
task build   # hugo --gc --minify --panicOnWarning (production)
task check   # build.command's validate and strict passes, in memory (the integration test)
task format  # bun fmt
task links   # lychee over public/ (external links and anchors)
task deploy  # build and deploy by hand; pushes to main deploy on their own
```

## Publishing

Posts are dated Thursdays and go live on their date: the Worker's Thursday 09:00 UTC cron POSTs its deploy hook (the secret `DEPLOY_HOOK`), which rebuilds the site so a future-dated post appears.

## License

Code under the [MIT License](LICENSE); writing dedicated to the public domain under [CC0 1.0](CONTENT-LICENSE.md), as Wizards of the Coast's Fan Content Policy asks. See [DISCLAIMER.md](DISCLAIMER.md) for Wizards' notice.
