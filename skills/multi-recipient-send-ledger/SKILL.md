---
name: multi-recipient-send-ledger
description: Prepare, preview, send and verify a personalized message bundle to many named recipients, with a frozen roster and a per-recipient ledger, so nobody is silently omitted or sent twice.
license: MIT
---

# Multi-Recipient Send Ledger

Sending "the same thing, personalized" to many named people fails in two quiet ways: someone is omitted and nobody notices, or a retry duplicates a send that actually went through. A total count hides both. This skill makes the roster a ledger and reconciles it by name at every stage.

## Freeze the roster before preparing anything

- Write the roster as one ledger row per person or group before opening any conversation. Record the exact account name, the conversation, every item in that recipient's bundle, and the personalized text bound to that row.

- Keep three counts separate and reconcile them by name: the roster count, the sendable count after exclusions and substitutes, and the sent count. A roster-to-sendable mismatch stops preparation until the differing name is found; a sendable-to-sent mismatch at the end names exactly who is still unsent.

- Mark excluded people and substitutes in the ledger itself, not in a side note. An excluded person never enters a preview, a prefill or a send batch, and a substitute sends only when the user promotes them.

- Treat a complaint about an omission as a complaint first. A short angry message naming what went wrong is not a new roster rule; changing who receives what on that reading compounds the original miss. Confirm before changing the roster when the reading is genuinely ambiguous.

- Freeze a configuration that passed a real test, including roster mapping, batch size and page setup. Improve it in increments on top of the frozen version, and never retest a configuration already measured as failing just because it would be faster if it worked.

## Prepare and preview from the ledger

- Prefill each conversation from its own ledger row and read the filled text back against that row. Personalized text in the wrong conversation is a failed preparation, however good the text is.

- Build personalization only from information the person made public or the user supplied. Mark thin evidence as insufficient and use a natural generic line instead of guessing, and never let the message reveal that the person was profiled.

- Verify shared facts once for the whole run, such as date, weather and any news item, then reuse that one verified version. Personalized lines differ per person while the shared structure stays present in every message.

- When the user asked for confirmation, show the final preview for every sendable recipient before a real send, in the message itself or as an attachment to it. A summary plus a ledger file path asks the user to approve text they have not seen, so it is not a preview however complete the ledger is. A preview missing a recipient, carrying an excluded person, swapping two people or dropping part of the agreed structure is not ready; saying so plainly beats presenting it as ready.

- Work backwards from a time-bound send window using measured preparation time when confirmation is required. Deliver the preview early enough for the user to confirm before the window opens, state the confirmation deadline and what no reply means, and hold the send when that is the agreed rule. A preview that arrives after the window opens has already spent the confirmation time it needed.

- Surface the conflict when a per-run confirmation gate repeatedly makes a deadline unreachable, and let the user choose between an earlier preview, standing authorization for the frozen roster and structure, or accepting missed windows. Never drop the gate silently to hit the deadline, and never keep reporting a held send as merely waiting once its window has passed. Escalate once while recovery is still possible, naming who expires first.

- Honor standing authorization as a settled decision once the user grants it. Record its scope with the ledger — the roster and exclusions, the bundle structure, the send window and the after-send report — then send inside that scope without asking for preview confirmation again. The internal per-recipient check before sending and the report after it still happen every run: the authorization removes the user's confirmation step, not the verification. Anything outside the recorded scope, such as a new recipient, an excluded person, a changed bundle structure or a moved window, returns to confirmation first, and a revocation takes effect on the next run without argument.

## Send each bundle whole and verify it in place

- Send every item in a recipient's bundle as one unit, such as the shared item plus the greeting together. Sending one item to everyone and meaning to add the rest later is how recipients get silently dropped.

- Work the ledger row by row and mark each row only from evidence in that conversation. A clicked share button or a closed panel proves nothing until the item appears in the message list.

- Check the conversation before any retry. A timeout or a stuck panel does not prove the send failed, and sending again without checking creates duplicates the user then has to explain.

- Choose batch size and parallelism from measured results on the actual service, not from hope. When parallel panels time out and single-page continuous work succeeds, the slower-looking method is the faster one.

- Stop and surface the risk when the service shows a captcha, a swallowed message, a rate limit or unconfirmed interactions. Continuing routine activity through those signals can cost the account the access the scheduled send depends on, so the tradeoff belongs to the user.

- Stay inside the supported route. Preparing pages, prefilling text and sending through the browser or an official connector is the work; building an auto-click mass-send script to get around platform limits is not a faster version of it.

## Report from the ledger, not from effort

- Report per recipient what was verified sent, what failed and what remains unsent, with names. A total without the names hides exactly the omission this skill exists to prevent.

- Separate done, tested, not done and unsupported in every report. Preparation finished, a test passed and a real send completed are three different claims.

- Quote timing only as measured, from first send to last send, and name what the measurement covers. Never promise a duration no real run has achieved.

- Keep the run log with the ledger after the send, including failures, retries and risk signals. The next run starts from that record instead of rebuilding the roster from memory.

## Alternatives for better results

- Run a staged test before the first real scheduled send, with the user confirming each stage. A mapping test, a preparation timing test and a small real send each catch failures the others cannot.
