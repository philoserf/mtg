# Rebuild every morning

The Worker calls the deploy hook every day at 09:00 UTC. Hugo reads a date without a time as midnight in Detroit. A build the evening before, when it's already tomorrow in UTC, still leaves the post out.

This replaces [ADR 0003](0003-rebuild-on-thursdays.md). I moved from Thursdays to Tuesdays and wanted a piece dated any other day to appear on its day too. When Thursdays came back alongside Tuesdays, only the README needed changing. Most mornings the build has nothing new to publish.

## Considered Options

- **Rebuild on Thursdays.** One scheduled build a week did the job while every post was a Thursday post. Moving the timer to Tuesday would leave the same problem for a piece due on Wednesday.
