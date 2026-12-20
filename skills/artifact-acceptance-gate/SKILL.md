---
name: artifact-acceptance-gate
description: Build or revise an app, dashboard or interactive artifact and pass a core-feature, reachable-entry-point and evidence check before claiming it complete.
license: MIT
---

# Artifact Acceptance Gate

## Name the core before building

- Write down the core features from the user's own request before building. Mark which single feature the whole thing exists for, such as the map on an intelligence board or the recognizable machine in an explainer.

- Treat a named real object, place, dataset or workflow as core by definition. A generic stand-in for a named thing is a placeholder, however tidy it looks.

- Decide the acceptance check for each core feature up front. Name what you will open, tap, drag, filter or read back to prove it works, and on which viewport.

- Keep the user's confirmed scope, style and constraints in the same list. Check the finished build against that list, not against what the build happened to produce.

- Treat the entry point as a core feature. Record which device, app, sidebar, link or local address the user will open it from, exactly as they named it.

## Build the core, not a stand-in

- Build the core feature in the same pass. Never report a build complete with a core feature parked as an optional later addition.

- Add the missing model, view, data path or interaction type when the existing components cannot express the request. Downgrading to a generic component because it already exists is the failure this skill exists to stop.

- Label any unavoidable placeholder as temporary and incomplete in the interface and in your report. State what replaces it, and track that replacement as required follow-up work rather than an idea.

- Say plainly when a requested capability is outside what the platform allows, and build the closest honest version. Never dress a written log, sample data or a static panel up as a live view, a real feed or a takeover surface.

- When the named entry cannot be built, say so before building a substitute, and state plainly where the substitute will and will not open. A yes to a substitute surface is not a yes to losing the device or entry the user asked for, so confirm again with the reachability limit in the open.

- Show freshness wherever the build claims to be live or current. Display the last update time, mark stale or idle states as stale or idle, and close out interrupted work at once instead of leaving it shown as running.

- Label sample, simulated and unavailable data where it appears. Never invent coordinates, counts, records or readings to fill a panel that real data did not reach.

## Check it the way the user will see it

- Open the finished build at a phone viewport and screenshot it before reporting. Read the screenshot for overlap, overflow, unreadable labels, wrong proportions and anything that does not look like the named thing. A phone viewport screenshot of a build the user's phone cannot open proves layout only, never delivery.

- Exercise every core control yourself. Tap, drag, filter, switch layers and submit the main action, then confirm the visible result and any readback state changed as intended.

- Verify each data panel against its source. Confirm the values, timestamps and coverage shown match what the source actually returned, and note any source that failed or covers only part of the claim.

- Check sibling surfaces for the same defect before reporting a fix. A placeholder, stale state or unwired control fixed on one screen often survives on the next.

- Repeat the check after the last edit, not before it. A screenshot or test from an earlier version proves nothing about the version you deliver.

## Report completion only from evidence

- Report each core feature as verified, temporary and incomplete, blocked, or awaiting the user's own device check. Never collapse those states into a single done.

- Attach or link the evidence in the same message, such as the phone screenshot, the interaction result or the source readout. A claim without the item itself is not a delivery.

- Give the exact entry steps in the delivery message, naming the device and the tap or address that opens it. Passing tests on a machine the user is not holding is not a delivery, and a build the user cannot open from the agreed entry is reported as not yet delivered, however complete its features are.

- Name what you could not verify, such as touch feel, pinch behavior, voice input or real device lag, and say exactly what the user would need to try to settle it.

- Disclose a placeholder, missing core feature or stale state in the delivery message itself, before the user finds it. Finding it yourself and saying so is the repair, and waiting to be corrected is the defect.

## Alternatives for better results

- Keep a short acceptance list beside the project and rerun it on every revision, so the check survives context loss and does not depend on remembering the original complaint.

- Build the riskiest core feature first and show it early. A working core with plain surroundings earns more trust than a polished shell around a placeholder.
