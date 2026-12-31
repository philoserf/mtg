# Take post revisions from Git

Hugo takes a post's publication date from the note and its last change from Git here. A post I send over a month ahead has the two in reverse order. The sitemap takes the later of the two, and the page reports a revision only if the change came after publication.

That makes the history part of the build. Workers Builds supplies a shallow clone, so the build fetches the rest before Hugo runs and stops if it can't. What counts is when the change reached this repository, however long it sat in the vault.

## Considered Options

- **Set `lastmod` by hand.** I do that on About. It takes precedence over Git and would need keeping up with each edit to a note.
- **Use the shallow clone.** It saves a fetch but gives every post the date of the tip of the branch.
