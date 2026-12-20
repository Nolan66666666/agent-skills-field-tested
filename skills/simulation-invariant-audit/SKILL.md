---
name: simulation-invariant-audit
description: Build or revise a rule-bound simulation or interactive system by auditing every entry point and role against its real-world invariants before claiming it complete.
license: MIT
---

# Simulation Invariant Audit

## Derive the invariants before building

- Extract the rules the simulated world must obey before writing code. Cover who may act on whom, which procedures gate money, personnel, policy and discipline, what data is real reference data, and which outcomes must follow from evidence and procedure rather than from a single command.

- Research how the real counterpart actually works when the user asks for realism, and proactively add the mechanisms that reality requires even when the user did not name them. Name each added mechanism and the real process it mirrors so the user can reject it knowingly.

- Preserve every confirmed part of the existing design while adding or repairing mechanisms. Change only what the correction requires, and say what you deliberately left unchanged.

- Treat unavailable real data as unavailable. Label it, offer an import path, and never fill the gap with invented names, boundaries, counts or records.

## Audit every entry point against every role

- List every way a state change can enter the system before delivery. Include structured forms and buttons, free text instructions, messages, voice input, meetings, policy and budget actions, personnel actions, discipline or investigation actions, scheduled ticks and any direct action API.

- Test each entry point as each role that can reach it, not only as the main character. Try the forbidden version of each action, such as a subordinate ordering a peer, a lower role commanding a vertical department, or an actor dismissing someone above them.

- Check that a rule enforced on one path holds on all sibling paths. When you fix a bypass, search the other entry points for the same invariant before reporting the fix, because a gate on the form means nothing if free text, a meeting vote or a discipline action walks around it.

- Verify procedure, not just permission. Confirm quorum and vote counting, budget source and balance limits, approval chains, waiting periods and consequence chains actually run, and confirm no action completes instantly where reality requires steps.

- Confirm every role, post and entity the interface offers exists in the shared world state with the same identity everywhere. Flag title-only promotions, posts that vanish or refill at random, and copy that names a role the state does not contain.

## Verify counts, wiring and flow

- Reconcile every headline count against its parts and state the counting basis. Check that subcategories sum to the total and that unlike categories are not mixed into one number.

- Exercise each advertised feature end to end and confirm it is wired to the shared state. Flag controls that render but do nothing, procedures that exist in copy but never run, and panels that read stale or separate data.

- Check the experience for fatigue as a defect in its own right. Confirm routine matters resolve without the user, only decisions that truly need the user demand attention, and the world keeps moving without being pushed turn by turn when that is the design.

- Distinguish what you verified by running it, what you verified only on the server or in automated tests, and what still needs the user's hands-on check, such as touch feel, voice input or real device lag.

## Report the audit honestly

- Report which entry points and roles you tested, which bypasses you found and fixed, and which remain open. Never claim a rule holds everywhere when you tested only the path the user named.

- When your own audit finds sibling bypasses after a fix, disclose them in the same report and propose the repair instead of presenting the named fix as complete.

- Lead with the result and keep the report structured and concise. Separate verified behavior, unverified behavior and known gaps.

## Alternatives for better results

- Write the forbidden-action tests as a repeatable script or checklist beside the project so each revision reruns the same entry point and role matrix instead of relying on memory.

- Compare against a named reference product or real institution mechanism by mechanism, then keep the differences that give the build its own character rather than copying the reference.
