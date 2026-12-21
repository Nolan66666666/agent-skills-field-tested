# Failure mode: silent omission in batch sends

**Symptom.** A personalized bundle goes to "everyone", the report says a reassuring total, and one recipient quietly never got it — or got only half the bundle. The omission surfaces days later, from the recipient, if at all.

**Why totals hide it.** "Sent to 17 people" is compatible with three different realities: 17 of 17 sendable (complete), 17 of 18 sendable (one omitted), or 17 sends covering 16 people (one duplicate, two omitted). A count cannot distinguish these. Only a by-name reconciliation can.

## The four mechanisms that produce it

1. **Roster drift.** Exclusions and substitutes live in a side note or in memory. The roster count, sendable count and sent count are treated as one number, so a mismatch has nowhere to show up.
2. **Split bundles.** Item 1 goes to everyone, item 2 "right after". A rate limit, a crash or a closed tab between the passes drops item 2 for whoever came after the interruption — and the first pass already reported success.
3. **Click-as-evidence.** A share button was clicked and the panel closed, so the row is marked sent. The item never landed in the conversation. The inverse also happens: a stuck panel looks like failure, an unchecked retry lands a duplicate.
4. **Confirmation gate eating the window.** Preparation finishes, the preview waits for approval, the send window closes. The run is reported as "waiting" long after it has actually failed, so no recovery is attempted while recovery is still possible.

## Countermeasures

- One ledger row per recipient, with exclusions and substitutes marked in the ledger itself; reconcile roster, sendable and sent counts by name before preparing and after sending. See [multi-recipient-send-ledger](../../skills/multi-recipient-send-ledger/SKILL.md) and the [send ledger template](../../templates/send-ledger-template.md).
- Send each recipient's bundle whole, as one unit, row by row.
- Mark a row sent only from evidence in that conversation; check the conversation before any retry.
- If a confirmation gate repeatedly makes the window unreachable, surface the conflict and let the user choose: earlier preview, standing authorization for the frozen roster and structure, or accepted missed windows. Never drop the gate silently, and never report a missed window as still waiting.
- Report per recipient with names: verified sent, failed, still unsent. A total without names is the failure mode wearing a report's clothes.
