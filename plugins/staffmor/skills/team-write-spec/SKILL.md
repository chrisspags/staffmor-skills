---
name: team-write-spec
description: "Turn a complex authorized feature into small verifiable contracts with explicit seams, preserved behavior and a current handoff. Use when a feature needs several finite units or an overloaded unit needs reslicing. Use it to use Team write Spec for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Team write Spec

Turn a complex authorized feature into small verifiable contracts with explicit seams, preserved behavior and a current handoff. Use when a feature needs several finite units or an overloaded unit needs reslicing.

## Source and licence (provenance, not authority)
- Source key: staffmor/team-write-spec
- Source commit: none recorded (local team copy)
- Source URL: local copy on this Mac (see HANDOFF-SKD inventory)
- SKILL.md sha256: d9d495b6940e3584e4ae57886ef0a3d31624daabf75725f1a7d1f9142f4e52fd
- Licence: No licence file in source
- Attribution: No licence file in the source copy on this Mac; included in Staffmor on Chris's direction (14 Nov 2026, round 1114SKD) as a team/owner-supplied skill. Source is provenance, not authority.
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
No licence file was present in the source copy; see attribution. Included on Chris's direction (14 Nov 2026).
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
No licence file was present in the source copy (see attribution in the catalog entry).

## Carried files (verbatim upstream/team text)

----- carried file: SKILL.md (sha256 d9d495b6940e3584e4ae57886ef0a3d31624daabf75725f1a7d1f9142f4e52fd) -----
---
name: team-write-spec
description: Turn a complex authorized feature into small verifiable contracts with explicit seams, preserved behavior and a current handoff. Use when a feature needs several finite units or an overloaded unit needs reslicing.
---

# Write a finite spec

Recover the existing goal, scope decisions, project conventions and accepted evidence before drafting. Reuse the current spec or task packet. Read the [contract checklist](references/contracts.md) for a multi-unit feature. No agent fan-out, permission change or release follows from writing a plan.

1. Define the user outcome, exclusions, constraints and first useful observable result. Inspect code before asking source-answerable questions. Record compatibility, migration, privacy and recovery requirements from actual consumers; never assume a hard cutover is safe.
2. Research only the unfamiliar dependency that affects the next decision. Use primary sources and exact revisions. If porting a proven experiment, read and freeze its code, inputs, configuration and evidence before redesigning it.
3. Divide work at a meaningful API or behavior seam. Each unit has one question, one writer, pinned inputs, explicit outputs, acceptance evidence, allowed edits and a stop boundary. Name dependencies; do not require parallel agents merely because work can be divided.
4. For visual work, retain the approved direction and the App Designer Pro or Web Designer Pro process. Provide a runnable surface or captured example suited to the question. Isolate one material visual variable when useful; fixtures, rendered behavior and actual device acceptance remain distinct.
5. Map preserved behavior to its owning unit and parity check. Name deliberately delegated implementation choices. A material unassigned choice is a gap to resolve, not a silent new requirement.
6. Gap-check the brief before it launches. Read it as the worker who gets nothing else and list every question that worker would have to guess: the bar, what must not change, each consumer, the inputs and where they live, how the result is proven and by whom, what happens on failure. Answer each from the code, the rules page and team memory (`mem.py find`), and write the answer into the brief. Only a question none of those can answer, and that changes what gets built, goes to the owner, as one line with your pick. Repeat until a pass finds nothing new. This is part of writing the brief, never a hold on work already running.
7. Read the plan for duplicated ownership, missing consumers and forgotten owner corrections. When an implementation reveals extra scope, reslice that affected unit instead of broadening its patch.

Keep a short current handoff: completed result, next finite unit, exact blockers, remaining checklist and source/evidence pointers. The coordinator verifies a finished unit and authorizes the next through the existing process. A plan is ready when another worker can execute the next unit without reverse-engineering the chat. A plan marked complete is not a shipped feature; reconcile all promised decisions and actual delivery evidence before that claim.

Derived from David Zhang's MIT-licensed `write-spec`; see [pinned provenance and adaptations](../../provenance/dzhng-skills/README.md).


----- carried file: references/contracts.md (sha256 420dca65a6a883a6fb9164c300e28ebdfcc903276700677093416216442c9326) -----
# Contract and preservation checks

For each unit record:

- Original goal/task and accountable writer; exact allowed files and relevant consumers.
- Pinned source/data/runtime, input/output contract and dependency on prior accepted work.
- The smallest artifact someone can run, inspect or reproduce.
- Observable acceptance, meaningful failure control where needed, and unchanged behavior that must remain true.
- Deliberately delegated choices, known limitations, completion boundary and owned next action.

For an accepted experiment, make a compact **behavior → evidence → unit → parity check** table. Preserve the actual winner, including behavior whose contribution is unknown. Separate required differences from experiments. Check matched requests, decisions, complete outputs and relevant recovery through the production entry point before costly confirmation; a template resemblance is not parity.

For UI or imagery, name the intended target and comparable capture state. App Designer Pro (apps) or Web Designer Pro (web pages) owns exploration and taste. Comparison evidence may use team-compare-screenshots; do not declare a fixture to be an installed or live result. Reuse unaffected accepted evidence.

Material missing credentials or dependencies stay explicit. A labelled placeholder can advance independent work, but cannot close an actual integration requirement. Required owner decisions remain pending; a reversible implementation choice already within scope does not need another approval.

Before closeout, reconcile every promised decision against the final artifact, including decisions that never became their own unit. Record implemented, no change required, deferred by owner, or unresolved. Keep the current handoff concise and retire superseded instructions with a pointer.


