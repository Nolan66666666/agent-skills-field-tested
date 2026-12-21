# Worked example: multi-recipient-send-ledger

An anonymized run of the [multi-recipient-send-ledger](../skills/multi-recipient-send-ledger/SKILL.md) skill: a daily bundle (one shared item + one personalized greeting) to 18 named recipients, inside a fixed midnight window.

## The ledger before preparation

Three counts, reconciled by name before anything is opened:

- Roster: 20 names.
- Excluded: 1 (marked in the ledger, never prefilled). Substitute-only: 1 (sends only if promoted).
- Sendable: 18. `20 − 1 − 1 = 18`, and the two subtracted names are written down, not remembered.

Each of the 18 rows carries: exact account name, conversation, both bundle items, and the personalized greeting bound to that row. One recipient is priority-first with a separately written greeting; that is a row property, not a mental note.

## What the ledger caught

1. **Confirmation gate vs. window.** An early run prepared 17/17 rows correctly, then waited for per-run confirmation past the window; the whole bundle went unsent that day. The fix was not "try harder" — the user chose standing authorization for the frozen roster and structure, recorded with the ledger, with the internal per-recipient check and after-send report kept. Anything outside that scope still returns to confirmation.
2. **Partial bundle.** In the first authorized run, greetings reached 18/18 but the shared item was rate-limited by the share panel after 7 recipients. Because each row tracked both items separately, the report could say exactly which 11 rows were missing the second item, and a later make-up send completed only those rows — no duplicates to the 7 already served.
3. **Retry without checking.** A stuck share panel looked like a failed send; the conversation check showed the item had in fact landed. Checking before retrying is what kept that row single.

## The report that closes the run

Per recipient, from evidence in each conversation (item visible in the message list), not from clicks:

```
18/18 greetings verified in-conversation
18/18 shared items verified in-conversation (7 in window, 11 make-up, 0 duplicates)
Excluded/substitute rows: untouched
Risk signals: share-panel rate limit at recipient 8; stopped, resumed later
Measured send time: first to last send, as clocked — not promised in advance
```

## Takeaway

None of the three failures above was a writing failure. They were roster, scope and verification failures — which is why the ledger, not the message text, is the core artifact.
