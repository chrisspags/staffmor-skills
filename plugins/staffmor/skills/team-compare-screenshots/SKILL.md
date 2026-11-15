---
name: team-compare-screenshots
description: "Compare a visual candidate with an approved reference or historical baseline using matched captures and local landmarks. Use for a reported visual regression or fidelity review; App Designer Pro and Web Designer Pro own design creation and taste. Use it to use Team compare Screenshots for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Team compare Screenshots

Compare a visual candidate with an approved reference or historical baseline using matched captures and local landmarks. Use for a reported visual regression or fidelity review; App Designer Pro and Web Designer Pro own design creation and taste.

## Source and licence (provenance, not authority)
- Source key: staffmor/team-compare-screenshots
- Source commit: none recorded (local team copy)
- Source URL: local copy on this Mac (see HANDOFF-SKD inventory)
- SKILL.md sha256: cf36391a90e60979f6e2682f6f041ca77ef287b69d44c3d563ca54c47989eb96
- Licence: No licence file in source
- Attribution: No licence file in the source copy on this Mac; included in Staffmor on Chris's direction (14 Nov 2026, round 1114SKD) as a team/owner-supplied skill. Source is provenance, not authority.
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
No licence file was present in the source copy; see attribution. Included on Chris's direction (14 Nov 2026).
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
No licence file was present in the source copy (see attribution in the catalog entry).

## Carried files (verbatim upstream/team text)

----- carried file: SKILL.md (sha256 cf36391a90e60979f6e2682f6f041ca77ef287b69d44c3d563ca54c47989eb96) -----
---
name: team-compare-screenshots
description: Compare a visual candidate with an approved reference or historical baseline using matched captures and local landmarks. Use for a reported visual regression or fidelity review; App Designer Pro and Web Designer Pro own design creation and taste.
---

# Compare visible results

Read the original visual requirement and App Designer Pro's guidance (Web Designer Pro for web pages) when doing product design. This procedure adds reference-comparison evidence; it does not duplicate them, create a reviewer or authorize capture, dependency installs or publication. Use permitted existing tools and the [landmark method](references/landmarks.md).

1. Identify the intended target. An owner-approved reference and corrections govern; a historical screenshot is an earlier attempt and may be wrong. If intent is materially ambiguous, present the pair and a concrete recommendation through the existing decision route.
2. Confirm comparable viewport, DPR, route, UI/data state, time, framing, fonts and assets. Record differences; fix capture setup or limit the claim to a comparable region. Keep original captures and clearly label crops or alignment images.
3. Before changing code, measure visible anchors in the target: glyphs, rule endpoints, icon edges, silhouette and local contrast. Record reference → candidate → delta → pass/fix/uncertain. Distinguish opaque/core edges from transition and faint fringe.
4. Inspect all four boundaries and every foreground feature crossed by a changed effect. Include the full fade and surrounding context. A crop at the component box or a global similarity score can hide clipping, dimmed text or spill.
5. Judge each material divergence against the intended result: missing content, framing, hierarchy, overlap, contrast, blur, spacing or style. Metrics locate differences; a lower distance cannot decide which image is correct. Use only metrics that answer the actual question and available tools that have been inspected.
6. Return one scoped verdict: candidate closer, baseline closer, both need correction, or unresolved. Retain local findings even when the whole image looks attractive. Recapture only the corrected boundary and affected neighbors; carry unaffected evidence.

Use the existing named independent reviewer when the current work requires one. Author inspection remains author inspection. Do not hide detail, crop away a defect or alter the application scale to improve a score. Captured fixtures, installed builds, browser viewport checks and physical-device/live acceptance establish different boundaries.

Derived from David Zhang's MIT-licensed `compare-screenshots`; see [pinned provenance and adaptations](../../provenance/dzhng-skills/README.md). Its optional image scripts and dependencies are not imported.


----- carried file: references/landmarks.md (sha256 7abfdc02d28e280cf0be1f1007f90ab54b7e53875e03c77d6932fb3862cce583) -----
# Local landmarks before global scores

Record capture identity and the intended target, then fill the reference column before tuning the candidate.

| Feature | Reference observation/range | Candidate | Delta | Verdict/evidence |
| --- | --- | --- | --- | --- |
| Rule endpoint | Position relative to last glyph | Measured position | Local distance | Pass, fix or uncertain; crop pointer |
| Soft boundary | Core, transition and outer fringe on each side | Same observations | Extent/contrast difference | Preserve surrounding context |

Inspect top, right, bottom and left independently. Check text, lines, icons and nearby panels for brightness, color, sharpness and continuity through an effect. Legibility alone does not prove the intended contrast survived.

Preserve native-scale originals. If raster dimensions differ, document the mapping; if unknown, compare ratios to a stable landmark and disclose the limitation. Derived crops supplement the full frames. Recheck bounds after geometry changes so a crop does not conceal a new tail or overflow.

When texture or lighting could masquerade as an effect, an authorized same-state effect-on/off pair can isolate it. Label that diagnostic; retain the normal image. If isolation is unavailable, report uncertainty rather than inventing an exact opacity.

Pixel difference, luminance, edge energy, masks or element dimensions may answer specific questions. Whole-frame averages are weak evidence for a local defect. An empty capture can have a misleading similarity score; inspect visible content first. No upstream metric script, image package or fixed numeric acceptance threshold is supplied by this skill.

A neutral reviewer gets the intended target, normal full frames and matched detail crops, without the author's favored answer or prior verdict. Independent agreement cannot cancel an unresolved local discrepancy. After a correction, revisit affected neighbors and the table before declaring that boundary finished.


