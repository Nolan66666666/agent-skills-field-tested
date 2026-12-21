# Field case: recurring-delivery-health-gate

An anonymized case for the [recurring-delivery-health-gate](../skills/recurring-delivery-health-gate/SKILL.md) skill: a scheduled short-message feed, one item every 15 minutes around the clock, delivered through a chat channel whose session expires unless the user messages it first.

## What went wrong

The channel session expired in the evening. The feed kept composing a fresh item every cycle and attempting delivery; each attempt failed the same way. By the next morning there were eight consecutive recorded failures — and, worse, a growing pile of composed-but-undelivered items. When the channel eventually recovered, sending the backlog would have dumped hours of stale items on the user at once; silently dropping them would have hidden the outage.

## What the health gate changed

1. **Check channel health before composing.** Each cycle now verifies the channel first. If it is expired, the cycle does not compose fresh material at all — no new content is created for a channel that cannot carry it.
2. **Reuse one queued item.** Exactly one composed item is held in the queue while the channel is down, and reused on recovery. The user receives one current item, not a backlog dump and not a duplicate of something already seen.
3. **Keep the attempt cadence, report the state honestly.** Attempts continue on schedule (that was the user's standing rule: keep trying, only they can call a stop), failures are logged per cycle, and the user is told the channel needs a refresh message from them — at most once per agreed reminder interval, not once per failed cycle.
4. **Fallback for time-bound items.** A morning briefing and a midday question that could not wait for the channel were delivered through a fallback surface instead, and labeled as fallback deliveries, so the record shows which surface carried what.

## Numbers that made it visible

- 8 consecutive failed cycles before the pattern was named as a channel-health problem rather than eight separate content problems.
- 1 queued item reused across the outage instead of 8 stale ones.
- Reminder to the user: once, then suppressed for 6 hours by agreement, instead of every 15 minutes.

## Takeaway

A recurring feed has two independent failure domains: content and channel. Composing on schedule while the channel is dead feels like diligence and produces only backlog. Gate composition on channel health, hold one item, and report the channel state as its own fact.
