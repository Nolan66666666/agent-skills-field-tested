# Send ledger template

Copy this file per run (or keep one ledger and append a run section). It implements the [multi-recipient-send-ledger](../skills/multi-recipient-send-ledger/SKILL.md) skill. The point is reconciliation by name: three counts, every row verified in its own conversation.

## Run header

- Date / send window:
- Bundle structure (every item, in order):
- Authorization: per-run confirmation | standing authorization (scope recorded below)
- Shared facts verified once (date, weather, news item) and their source:

## Counts (reconcile before preparing)

- Roster count:
- Excluded (names):
- Substitute-only (names):
- Sendable count = roster − excluded − substitute-only:
- Sent count (fill at the end; mismatch must name who is unsent):

## Rows

| # | Recipient (exact account name) | Conversation | Personalized text (bound to this row) | Item 1 verified in conversation | Item 2 verified in conversation | Notes / risk signals |
|---|---|---|---|---|---|---|
| 1 |  |  |  | ☐ | ☐ | priority-first? |
| 2 |  |  |  | ☐ | ☐ |  |

Rules that make the table work:

- Mark a checkbox only from evidence in that conversation (the item visible in the message list), never from a click or a closed panel.
- Before any retry, check the conversation first — a timeout does not prove failure, and an unchecked retry is how duplicates happen.
- Personalization comes only from public information or what the user supplied; thin evidence gets a natural generic line, marked as such.
- Excluded and substitute-only people get rows too, marked as such, so they can never drift into a batch unnoticed.

## Standing authorization scope (if granted)

- Roster and exclusions covered:
- Bundle structure covered:
- Send window covered:
- After-send report owed:
- Anything outside this scope returns to confirmation first. Revocation takes effect on the next run.

## Run log (fill during/after)

- First send time / last send time (measured, not promised):
- Failures, retries, make-up sends (which rows, why):
- Risk signals (captcha, swallowed message, rate limit) and what was done:
- Final reconciliation: sendable vs. sent, unsent names if any:
