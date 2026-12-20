---
name: paired-device-troubleshooting
description: Diagnose a fault on the user's own paired computer or device and deliver software to it ready to run, by reproducing their exact symptom and verifying on the device.
license: MIT
---

# Paired Device Troubleshooting and Software Delivery

## Reproduce the exact symptom first

- Restate the fault in the user's own terms before touching anything, including what they do, what happens next and what they expected. A nearby fault you can see is a hypothesis, not their symptom.

- Reproduce that exact sequence on the device and watch it happen before naming a cause. When you cannot reproduce it, say so and ask what differs in their attempt instead of declaring the device healthy or the user mistaken.

- Treat a correction about the symptom as new evidence that resets the diagnosis. Drop the earlier cause, reproduce the corrected sequence, and do not defend the first reading.

## Isolate one variable at a time

- Change one thing per test and record the result before the next change. Muted against unmuted, one site against another, extension on against off and one output device against another are separate tests, and stacking them hides which one mattered.

- Prefer reversible checks before installs and settings changes. A workaround installed before the cause is isolated becomes another suspect, and every change you leave behind needs a named way to undo it.

- Stop and hand control back when the user is actively using the keyboard or mouse. Fighting for input corrupts both the test and whatever they were doing, so name where you stopped and wait for their go-ahead.

- Protect the user's working state while you operate their machine. Do not overwrite their clipboard, close their apps or move their windows to make your step easier, and disclose at once anything of theirs a step already displaced.

- Keep device work quiet when you are talking by voice. Trigger the approval prompt and give one short cue, without reading the prompt text aloud, announcing that you are recording a preference, or narrating each step. Report the result and the one thing the user needs to do next.

## Claim a fix only from the original sequence

- Verify a fix by running the user's original sequence end to end, not a neighbouring action that happens to work. A shortcut responding, a setting saved or a page reloading proves that step, not that their fault is gone.

- Ask the user to confirm on their own attempt when the fault involves their input, their hardware or anything you cannot fully observe. Report your test as your test until they confirm theirs.

- Report what was reproduced, what each test ruled in or out, what you changed and how to undo it, and what remains unknown. An honest open fault with the next test named beats a confident cause the next attempt disproves.

## Deliver software to the device ready to run

- Preflight the target machine before packaging anything for it. Check the operating system and architecture, the runtimes and tools the package needs, whether each one is really installed rather than a store stub or placeholder, whether it is on the PATH, and whether the user can open the archive format you plan to send. Anything you could not check counts as absent, not as probably fine.

- Prefer a self-contained delivery, such as a built executable, a bundled runtime or an installer, over a build script the user has to run. When building on their machine is unavoidable, the script finds its interpreter by known install locations as well as the PATH, checks every prerequisite up front, and stops with one plain sentence naming the single missing item instead of failing partway.

- Write scripts in the target platform's own conventions and verify the bytes, not just the text. A Windows batch file needs CRLF line endings, a window that stays open on both success and failure, and a log file written beside the script that you can read back from the device.

- Give every revised package a distinct version name and have the script print that version as its first line. Sending a fixed archive under the same filename as the broken one leaves the user running the old copy and you diagnosing a version that is no longer current.

- Verify the delivered copy on the device before asking the user to run it. Confirm the file that landed carries the new version, size and timestamp, and after the run confirm the produced executable or output exists with its size before calling the delivery done.

- Read the log back yourself instead of making the user read a console aloud. Ask them what the window says only when the log cannot be reached, and say that limit plainly rather than guiding clicks blind.

## Alternatives for better results

- Ask the user to perform the failing sequence while you watch when your own attempt behaves differently. The difference between the two attempts is often the diagnosis.

- Compare against a second app, site or device before changing settings on the first. A fault that follows the user across apps points below the app, and one that stays in a single app points at it.
