# Rebuild on Thursdays

Superseded by [ADR 0008](0008-rebuild-every-morning.md).

The Worker called its own deploy hook every Thursday morning. I could merge several Thursdays' posts at once and leave Hugo to put each one in the feed when its Thursday came. The Worker served the files Hugo left behind.

That tied the clock to the day of the week I chose for publication. A Tuesday piece could sit until Thursday unless another build intervened.

## Considered Options

- **Build on pushes alone.** A push to `main` already built the site, but a Thursday could come and go without a push.
