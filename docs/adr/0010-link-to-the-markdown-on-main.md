# Link to the Markdown on main

Each post and each page like About points to its Markdown on GitHub through a `rel="alternate"` link. `llms.txt` tells readers where to find it. The file is the one Hugo reads, complete with front matter and any shortcodes the vault supplied.

The link follows `main`. A correction can be there while the site still serves the earlier wording. The publication schedule governs what Hugo puts on the site, and a queued post is already in the public repository.

## Considered Options

- **Link only to the rendered pages.** That's what the first `llms.txt` did. It gave readers the same text the site served but left them to find the source file themselves.
