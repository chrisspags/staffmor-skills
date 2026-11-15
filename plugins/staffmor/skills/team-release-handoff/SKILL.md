---
name: team-release-handoff
description: "Prepare a Splash Play or Staffmor release handoff with scope approval, reviewed source, artifact parity, rollback and owned next action. Use when handing cleared work to the existing release owner. Use it to use Team release Handoff for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Team release Handoff

Prepare a Splash Play or Staffmor release handoff with scope approval, reviewed source, artifact parity, rollback and owned next action. Use when handing cleared work to the existing release owner.

## Source and licence (provenance, not authority)
- Source key: staffmor/team-release-handoff
- Source commit: none recorded (local team copy)
- Source URL: local copy on this Mac (see HANDOFF-SKD inventory)
- SKILL.md sha256: 106298eae5695642436ae44298141b41cad69fb2c7edf41db1ac161fe5e46445
- Licence: No licence file in source
- Attribution: No licence file in the source copy on this Mac; included in Staffmor on Chris's direction (14 Nov 2026, round 1114SKD) as a team/owner-supplied skill. Source is provenance, not authority.
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
No licence file was present in the source copy; see attribution. Included on Chris's direction (14 Nov 2026).
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
No licence file was present in the source copy (see attribution in the catalog entry).

## Carried files (verbatim upstream/team text)

----- carried file: SKILL.md (sha256 106298eae5695642436ae44298141b41cad69fb2c7edf41db1ac161fe5e46445) -----
---
name: team-release-handoff
description: Prepare a Splash Play or Staffmor release handoff with scope approval, reviewed source, artifact parity, rollback and owned next action. Use when handing cleared work to the existing release owner.
---

# Release handoff

Read [release boundaries](references/release.md), the current release packet and the relevant source-owner instructions. This skill prepares evidence; it does not publish.

1. Bind the original approved scope to the reviewed source, final revision, complete affected file boundary, artifact hashes and necessary acceptance evidence. Resolve technical identity ambiguity internally.
2. Preserve the existing implementation owner and release operator. Keel owns release/data infrastructure, packaging and delivered-byte checks in the cited team process. Confirm current ownership rather than adopting that identity.
3. Include dependencies, exclusions, real control failures, rollback/recovery evidence, required smoke/CI/artifact checks and the exact owned next action. Keep one existing release packet and board.
4. State source-cleared, rendered, installed, published and verified-live results separately. Carry accepted unaffected evidence; do not redo accepted model review at packaging.
5. Under the agreed rule of October 13, hand over one end-to-end command, the six fields with a stop condition and the Shipped message, and record the hand-over in team memory: see "Hand-over under How we work v1" in release boundaries.

Existing approval persists for reviewed fixes within the same scope. A material scope expansion needs the actual owner's decision after a concrete result is prepared. No second chat approval or owner-pasted hash is required solely to bind an already approved scope. Real tool denials remain binding; report action, target, control and stated reason. Never broaden permissions or switch routes to bypass them.


----- carried file: references/release.md (sha256 aac1240c31dcf1a1fdaddd5bbf26906c685e0f71022e4a4406ae758cbbb05442) -----
# Release boundaries

Sources: DISPATCH “Deploy once — Chris, September 30,” current October 9 supplement, COACHING and GRAPH. Resolve via [sources.json](../../../provenance/sources.json). CURRENT_RELEASE is a mutable locator, never a frozen approval copied into this library.

The earlier September 23 one-release permission cleanup instruction is superseded by September 27 guarded publish configuration. That is historical configuration evidence, not proof of today's installed permission and not authorization to inspect or edit credentials/settings. The September 30 scope-approval rule supersedes duplicate exact-hash or second-chat approval chores. Neither supersedes actual denials, explicit exclusions or the required guarded release checks.

Handoff fields: outcome; original owner/task; approved scope and evidence; exact final source and built artifact; affected paths/consumers; reviewed checks and limitations; rollback source and proof appropriate to impact; current release owner; next executable action or exact blocker. Link the existing packet rather than duplicating its history.

Before publication, the rightful release owner checks current approval, head/artifact parity, CI/smoke, stop-builds/locks and rollback using the established process. This library supplies no publisher command or credential path. A default-off switch alone is not proof that a broad change is low risk.

After actual authorized release and live verification, the existing process calls for one concise release summary, deduplicated by deployed revision. State what changed, why it helps and material limitations; label lab evidence as lab evidence. Preparing this handoff does not itself authorize sending that summary.

Example: an approved retry fix is rebased onto a newer live parent and receives a required correctness correction. Rebind and review the affected change within existing scope; do not ask Chris to paste a SHA. A newly added customer feature remains outside that approval.

## Hand-over under How we work v1 (in force October 13, 2026)

Source: HOW_WE_WORK_V1_20261013. A hand-over carries: ONE command that runs the change end to end on the release candidate; the six fields of the current-work template with its stop condition (after how many tries or hours the seat stops and reports the blocker); the author's own planted faults, run once; and the "Shipped:" message written for Chris. Done means a saved result and a check result that can be opened, not a finished conversation.

Before preparing it, run `python3 -I ~/Documents/Mara/team-memory/mem.py for handover` (TEAM_MEMORY_TOOL_20261013). When it is handed over, record it: `mem.py handover --seat <name> --job <job> --asked "<the ask>" --result "<saved paths>" --checks "<the one command and its result>" --usage "<if known>"`. A correction found afterwards, by the reviewer or by Chris, is recorded against that number with `mem.py correct --handover <n> ...`.

Any time of day written into a packet, post or evidence file is read off the clock (`date`) in the same step that writes it, never from memory (seen twice: October 5 and October 13; team memory key estimated-clock-stamp).

An ask made during hand-over names what the asker will do if no answer comes and the clock time; never for what only Chris decides, a deploy, an install or a deletion.


