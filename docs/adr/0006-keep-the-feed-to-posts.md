# Keep the feed to posts

The RSS feed takes only pages in `content/posts/`. I can add a colophon or correct the disclaimer without sending either out as a new piece.

That distinction goes by where the file lives. About has a title and a description and now links to the colophon, but neither page will turn up in a feed reader on its own.

## Considered Options

- **Feed every regular page.** Hugo's stock template saves us a template of our own. But Hugo can take the last change for the date of a page with no publication date, so an edit to About can put it at the head of the feed.
