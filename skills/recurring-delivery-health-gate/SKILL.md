---
name: recurring-delivery-health-gate
description: Run a recurring scheduled message or feed through a channel that can expire: check channel health first, queue one item, escalate once, recover cleanly.
license: MIT
---

# Recurring Delivery Health Gate

## Check the channel before composing

- Read the last run result and the failure streak before researching or writing anything. A fresh item composed for a channel already known to be down is work spent on a send that cannot land.

- Classify the failure from the actual error before choosing the next step. An expired session or context that only the user can refresh, a transient network error, a content refusal and an unknown outcome each need different handling, and one signature repeated across rounds is a state, not a string of separate accidents.

- Use a verified no-side-effect health check or probe first when the connector or helper offers one. Treat an unclear probe result as unknown rather than healthy, and never send a real test message just to probe unless the user approved that exact test.

- Gate the composition, not the cadence, once the same user-action failure repeats. Keep attempting the send at the agreed interval with the queued item, using the probe to decide whether fresh composition is worth starting, and pause, slow or stop the schedule only when the user decides that.

## Queue one item, not a backlog

- Keep at most one undelivered item queued, with the time it was composed and the point where it goes stale. Reuse that item as the attempt payload while the channel is down instead of composing a replacement every cycle.

- Replace the queued item only when it expires, turns date-bound and wrong, or repeats material already sent. Date-sensitive items expire on their date however good they were when written.

- Log each attempt compactly with the time, the error signature and the streak count. Appending a full fresh item to the log every cycle buries the state the next round needs to read first.

- Verify the outcome before resending after an ambiguous failure such as a dropped connection. Check the send ledger or the conversation where the service allows it, and use an idempotency key when the helper supports one, so recovery does not deliver duplicates.

## Escalate once and recover cleanly

- Tell the user once when the state changes to needing an action only they can take, naming the exact action, what keeps running meanwhile and what will not arrive until they act. Do not repeat the same request every cycle, and raise it again only on a new consequence or when they engage on the topic.

- Propose the exact wording change when a recurring job body needs this health-first order written into it, and apply it only after the user agrees. A worker that never sees the order will keep composing first however sound the method is.

- Verify the first delivery after recovery before declaring the channel back. Send current material, discard the stale queue instead of dumping the backlog, and report the gap once with its length and what was missed.

- Resume fresh composition only after a verified delivery or a probe that actually proves the send path. One round with a different error is a new state to classify, not proof of recovery.

## Alternatives for better results

- Offer a fallback channel the user already reads when the primary channel needs their action to recover, and switch only with their agreement. A silent switch changes where they expect the feed and can duplicate it on recovery.

- Offer a slower cadence or a pause as the user's choice when an outage runs long, with the cost stated plainly. Presenting it as an option respects their rule, while applying it unasked breaks it.
