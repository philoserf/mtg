# Pass display math through Markdown

Goldmark leaves `$$…$$` and `\[…\]` blocks alone. On a page marked `math: true`, KaTeX sets the equations in the browser. In the piece on the mathematics of Magic, `39.95\%` needs that backslash. Goldmark used to take it out and KaTeX read the percent sign as the start of a comment.

Inline `\(…\)` gets the same protection. KaTeX also reads `$…$`, but by then Markdown has had its turn. I have to keep escapes like `\%` out of that form.

## Considered Options

- **Pass single dollars through too.** It would preserve the escapes, but Goldmark would take the prose between two prices for math even on a page with no equations.
- **Let Markdown handle every formula.** That was enough for the numbers and cost us the percent signs.
