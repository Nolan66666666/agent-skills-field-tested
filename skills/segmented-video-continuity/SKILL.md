---
name: segmented-video-continuity
description: Produce a multi-segment AI video with locked references and verified continuity across every segment before claiming it is complete.
license: MIT
---

# Segmented Video Continuity

## Lock the continuity contract before generating

- Extract the fixed elements from the request before generating anything. Cover each person's reference identity, face, clothing and proportions, the setting layout, camera side and axis, lighting, time of day progression, weather, props, dialogue wording, speaker order and aspect ratio.

- Treat every fixed element as a constraint to preserve across all segments, not as inspiration for each segment to reinterpret. Carry the same reference inputs and the same fixed-element wording into every segment prompt.

- Split the script into segments that each fit the generation tool's duration limit. Keep dialogue in its scripted order and assign each line to its scripted speaker.

- Record which reference belongs to which person and which elements may change and which must not. Reuse that mapping unchanged for regenerations unless the user changes it.

## Generate and check segment by segment

- Generate one segment at a time or in a tracked batch, and keep a per-segment record of its prompt, references and result so a faulty segment can be redone alone.

- Extract and inspect frames from every finished segment before splicing. Compare each segment against the references and against the first accepted segment, not only against its own prompt.

- Check faces and clothing for drift, count and place windows, doors and major props against the fixed layout, and confirm camera side, left and right relationships, lighting, weather and time of day still match the contract.

- Check that people and objects move through complete physical actions. Flag anything that appears, vanishes, duplicates or teleports between or within segments.

- Verify dialogue wording, speaker and lip movement where the tooling allows it. Say plainly which of these you could not verify instead of implying they were checked.

## Repair before claiming completion

- Regenerate only the segments that fail the frame check, changing only what failed and keeping everything else unchanged. Re-check the replacement frames against the same contract before splicing.

- Splice only after every segment has passed or its remaining defects have been disclosed to the user. Confirm the spliced result has the full segment count, the right order and the expected total duration.

- Never report continuity as fixed, acceptable or complete before the per-segment frame check supports that claim. Report the specific segments checked and any defect that remains.

- When a defect is unresolved, spend the reply on repairing it and disclosing its status. Do not pitch a reusable template, a new default workflow or future process changes ahead of the repair, and do not treat a proposed template as approved unless the user approves it.

## Alternatives for better results

- Ask for additional reference photos when face fidelity is the limiting factor, then regenerate only the affected segments with the stronger references.

- Shorten or re-split a segment when dialogue or action keeps failing at the current length, rather than regenerating the whole film.
