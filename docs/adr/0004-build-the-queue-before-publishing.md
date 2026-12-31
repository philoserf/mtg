# Build the queue before publishing

Every deploy builds the site twice. Hugo first renders drafts and future posts in memory. A warning stops the build while I still have time to fix next week's post. Then the build clears `public/` and Hugo writes just what can go live. Hugo leaves old files in place, so without that step a withdrawn post could still be served.

The second pass catches things the first can't. I can name a featured essay in `hugo.yaml` that exists in the first pass and is still a week away in the second. The home page fails the build if it can't find the essay. With no choice made it takes the newest post, as it did at the start.

## Considered Options

- **Build only what's due.** One pass saves a render but leaves a bad post in the queue until the morning it's meant to appear.
