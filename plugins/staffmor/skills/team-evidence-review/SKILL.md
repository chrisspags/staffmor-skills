---
name: team-evidence-review
description: "Review a bounded Splash Play or Staffmor change against pinned inputs and return CLEAR, HOLD or UNRESOLVED with evidence. Use for requested acceptance or consequential correctness review. Use it to use Team evidence Review for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Team evidence Review

Review a bounded Splash Play or Staffmor change against pinned inputs and return CLEAR, HOLD or UNRESOLVED with evidence. Use for requested acceptance or consequential correctness review.

## Source and licence (provenance, not authority)
- Source key: staffmor/team-evidence-review
- Source commit: none recorded (local team copy)
- Source URL: local copy on this Mac (see HANDOFF-SKD inventory)
- SKILL.md sha256: 94827e7501e676c9c809bfb344d2b2f5101d257104a6cc638be2210679431b6b
- Licence: No licence file in source
- Attribution: No licence file in the source copy on this Mac; included in Staffmor on Chris's direction (14 Nov 2026, round 1114SKD) as a team/owner-supplied skill. Source is provenance, not authority.
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
No licence file was present in the source copy; see attribution. Included on Chris's direction (14 Nov 2026).
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
No licence file was present in the source copy (see attribution in the catalog entry).

## Carried files (verbatim upstream/team text)

----- carried file: SKILL.md (sha256 94827e7501e676c9c809bfb344d2b2f5101d257104a6cc638be2210679431b6b) -----
---
name: team-evidence-review
description: Review a bounded Splash Play or Staffmor change against pinned inputs and return CLEAR, HOLD or UNRESOLVED with evidence. Use for requested acceptance or consequential correctness review.
---

# Evidence review

Resolve current task, original implementation owner, allowed changes, input revision and promised acceptance boundary. Read the applicable project guidance and the [review rules](references/review.md). If an authoritative input is absent, identify the missing evidence and continue independent checks; do not silently substitute a baseline.

1. Establish observable checks before changing anything. Inspect script results, reproduce material numbers when warranted, then compare the builder's claims to the actual artifact. Retain failures.
   - For a money or quality claim, check that the metric covers what pays (for DFS: real dollars over the whole field, top 0.1% included). A verdict resting on a capped or proxy metric alone is UNRESOLVED. (Landed 25 Oct from `capped-yardstick-hid-top-end`.)
   - Recompute a claimed invariant from the raw source (for late swap: the sim's win counts over its worlds, the posted run's rates), never with the helper under review. Feed the exact rows the page passes, and check the test pool matches the entries file's draft group. (Landed 27 Oct from `review-checks-the-real-input-shape`: a review reused the code's own helper, reported "0 cap breaks", and the band capped nothing on the page.)
   - A cause, a failure, or a claim about how code behaves that names no file read (caller and handler) or record is UNRESOLVED. (Landed 27 Oct: the read-the-whole-path family repeated 9 times in 24 h after its 25 Oct rule landing.)
2. Evaluate affected dependencies and consumers. Reuse passed evidence only if code, dependencies, fixture and relevant runtime remain unchanged; label it reused. Test a concrete new risk rather than repeating all reviews.
   - For each value the change adds, saves, reformats or keeps longer, grep every reader, including readers outside the main loop or plan, and the process that reads its text. Then run each reader through: every minute the value changes, a restart, the next day, expiry, and a rollback on either side. Run every writer past the window's end too (an outcome or requeue that lands after expiry). List them with `python3 -I "/Volumes/Shared Storage/Mini-work/mara-rounds-1025/tools/readers.py" <diff> <after tree>`. (Landed 25 Oct from `review-misses-state-over-time`, 3 times: a dedupe on text that changed each minute, and a saved mark read by a size check outside the plan.)
   - The same tool ends with a set/clear map. Answer every FLAG line in the review: for a value set in one function and cleared only in another, name what clears it while that function never runs (idle, after a timeout, after a restart). If nothing does, it's a finding.
3. For UI behavior, distinguish source controls, rendered interactions, emulation, installed-device checks and live results. Each proves only its actual boundary.
4. Return one consolidated CLEAR, HOLD or UNRESOLVED verdict naming the tested revision, expected/actual behavior, evidence, impact and smallest correction scope. CLEAR is not publication approval.
5. Under the agreed rule of October 13, proof happens once: follow "Proof once" in the review rules (reread, rerun the author's one command, one independent check instead of a second fault table) and record findings in team memory.

Preserve named reviewer/owner assignments. Consequential math, money or integrity requires the existing independent review; an author cannot independently review their own change. Route failed units to their original owner through the already authorized route. No messaging, extra workers or release action is authorized by this skill.


----- carried file: references/review.md (sha256 d3bc0aed273873104a6597c2e26cc7b14f9139dee39aa625354ec96ca368d2f8) -----
# Review rules and source route

Derived from GRAPH (approved October 9 supplement), COACHING (FINITE CHUNKS), and DISPATCH (September 29 review/ownership clarification). Resolve these IDs through [sources.json](../../../provenance/sources.json); read the current relevant sections before applying owner-specific rules. [Conflicts](../../../provenance/README.md) explains historical precedence.

A useful failed-unit return identifies: original unit/task and owner; tested revision and frozen inputs; expected/actual result; reproduction; retained evidence; allowed correction scope; affected consumers. Missing evidence is UNRESOLVED; demonstrated failure is HOLD. A CLEAR names precisely what was accepted.

After two corrections, consolidate and reassess the plan, implementation, test, environment and inputs internally. The count alone does not require new owner approval or prove the approach invalid. FINITE CHUNKS takes precedence over older peer-steer loops and strict numerical STOP wording. Preserve mandatory security and release checks.

For confirmed defects, retain a regression that fails on the implicated revision and passes on the correction, plus a short invariant in the existing project learning record. Do not create a duplicate rules database. For reversible low-impact edits, use proportionate direct checks.

Monty's existing review-tool README is indexed as REVIEW_TOOLS. It describes useful retained techniques but contains historical scratch-input paths. Do not run a whole gate or follow a private scratch path merely because it is listed. Verify the current entry point, input availability, scope and normal heavy-job admission first.

Example: source tests pass for a mobile retry fix, but no rendered interaction was checked. Source acceptance can be stated; device/live acceptance remains UNRESOLVED. Do not call the customer outcome complete.

## Proof once (How we work v1, rule 2; in force October 13, 2026)

Source: HOW_WE_WORK_V1_20261013. The author hands over one end-to-end command with the six fields and has planted faults once. The reviewer:

1. Before starting, runs `python3 -I ~/Documents/Mara/team-memory/mem.py for review` (TEAM_MEMORY_TOOL_20261013) and reads what has been corrected twice on this job.
2. Reads the whole change for what it is meant to do. The read does not shrink.
3. Reruns the author's one command on the release candidate.
4. Does ONE independent check in place of a second fault table: a changed number the owner or a customer sees is made once by a route that is not the author's; a changed screen is looked at once in a browser at phone and desk width with every disclosure pressed; changed payment or access logic (the open line counts) gets planted faults inside ten minutes of machine.
5. Runs every new control of the reviewer's own against the already cleared base first. A control that fails there is the reviewer's error, not a finding.
6. Holds only the piece a finding touches when that piece has its own switch. A gate that really failed, identity checks and receipt checks still bind.
7. At the verdict, records each kind of finding: `mem.py correct --seat <name> --job review --key <short-slug> --what "<one line>" --evidence <path>`. A key seen twice is due to land in a skill step, a tool rule or a standing test; it is not written up as another note.
8. A projection is a mean. A rule that moves a projection is judged on the games it touches by mean error and squared miss, with a blind shrink of the same average size run beside it as the control; the rule must beat the control. It is worse in no more than a quarter of the weeks or slates compared (one of four; two of nine), counted on squared miss. Average absolute miss alone is not a bar: where most games score 0, any push toward 0 passes it (seen twice: October 1 and October 13; team memory key bar-on-absolute-miss). Also read the owner's rulings on a column before calling a difference from an old source a finding.
9. A number goes into a verdict or a post only after the command that makes it has printed it, read off that output; never write the text in the same step that computes the number, and never from memory of the code or an earlier run (seen four times by one reviewer, 10/9 to 10/14; team memory key said-without-reading-the-source). The same holds for a claim about how another platform behaves (GitHub, Netlify, Claude Code, Stripe, Resend): it goes into a post only after its docs or a run show it, and a status line goes out only after the office has been read since the last look (on 10/14 a nonexistent GitHub trigger was offered as a fallback, and a LIVE post was missed for half an hour).


