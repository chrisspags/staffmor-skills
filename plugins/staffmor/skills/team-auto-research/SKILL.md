---
name: team-auto-research
description: "Design and execute a bounded optimization experiment with a fixed baseline, falsifiable hypotheses and a parameter-effect map. Use when an authorized research decision needs measured quality, cost or runtime evidence. Use it to use Team auto Research for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Team auto Research

Design and execute a bounded optimization experiment with a fixed baseline, falsifiable hypotheses and a parameter-effect map. Use when an authorized research decision needs measured quality, cost or runtime evidence.

## Source and licence (provenance, not authority)
- Source key: staffmor/team-auto-research
- Source commit: none recorded (local team copy)
- Source URL: local copy on this Mac (see HANDOFF-SKD inventory)
- SKILL.md sha256: 1ea2114fe9e37567383ee60a8c94c26cf774e969a44921204f8f39080f2edcf3
- Licence: No licence file in source
- Attribution: No licence file in the source copy on this Mac; included in Staffmor on Chris's direction (14 Nov 2026, round 1114SKD) as a team/owner-supplied skill. Source is provenance, not authority.
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
No licence file was present in the source copy; see attribution. Included on Chris's direction (14 Nov 2026).
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
No licence file was present in the source copy (see attribution in the catalog entry).

## Carried files (verbatim upstream/team text)

----- carried file: SKILL.md (sha256 1ea2114fe9e37567383ee60a8c94c26cf774e969a44921204f8f39080f2edcf3) -----
---
name: team-auto-research
description: Design and execute a bounded optimization experiment with a fixed baseline, falsifiable hypotheses and a parameter-effect map. Use when an authorized research decision needs measured quality, cost or runtime evidence.
---

# Bounded experimental research

Recover the objective, accepted evaluator, incumbent, pending attempts and remaining budget from the existing research packet. Collect an existing attempt before launching another. Read the [experiment record](references/experiments.md). The name describes a research method, not permission for unattended workers, scheduling or unlimited compute.

1. Fix success and non-regression criteria before candidates. Recover prior decisions; ask only if a material metric, baseline or target is undefined. State units, direction and comparison formula. Passing correctness and meeting the improvement target are separate results.
2. Select the cheapest representative task that exposes the suspected mechanism. Reuse a compatible saved baseline; otherwise measure the unchanged artifact once. Confirm that the evaluator can detect the relevant failure before trusting a score.
   - Write down what pays before choosing the metric, and show the metric covers it. For DFS that's real dollars over the whole field, including the top 0.1% (jackknife by slate), plus the share of top-0.1% finishers. A capped, proxy or partial metric is a side column, never the verdict. (Landed 25 Oct from `capped-yardstick-hid-top-end`: an NFL yardstick that cut off 18–52% of each prize pool graded every builder ruling from 10/4, and it hid a −47% real zone.)
3. Rank a short hypothesis batch by information gained per cost. For each, record the change, mechanism, predicted observation, falsifying result, fixed comparison parent and cheapest test.
4. Test one conceptual factor within the authorized finite unit. Retain candidate identity, raw output, resource use and failures. Missing output is unknown. Record keep, discard, inconclusive or invalid; do not weaken the evaluator or select a favorable baseline after results.
   - Before recommending a builder or model rule, rebuild the books with the live builder with and without it and grade in real dollars; outcomes of already-entered books are not that test. Name the reference each distance band uses (exact optimum or the builder's own best), for each format. Report Main and small slates separately before pooling. Compare a book with the median book drawn from the matched field, not the field's mean, and split the gap by finishing tier. When the question is "which cases", list every case at n>=1, then the counts. A check that calls a row unexplained first reads every reason field the row carries and takes its scope from the code's own rule names. (Landed 27 Oct from Vale's season-review-claim-unrebuilt, reference-not-checked-classic, mean-vs-realized-gpp-gap, table-threshold-hid-cases, check-ignored-record-reason, check-scope-vs-code-design and Muse's main-split-pooling-hides-call.)
   - Every pooled rate or gap goes out with its by-slate se and how many slates share its sign; under 2 se it is "suggestive", never a cause. Take se from one tested helper (jackknife sqrt((n-1)/n * sum of squares), equal to stdev/sqrt(n) for a mean) and check it once against a second method. "Without biggest" drops the largest gain, max(delta), never max(abs(delta)). Fix a reported number by rerunning the script that made it, not by a formula applied to every value.
   - Build and grade every picker or late-swap arm on the recorded sim the page ran that night (each night's nba-record sim, half A and half B), and compare only differences paired within one set of worlds. Stand-in worlds may rank mechanisms or count tail finishes, never give dollars. A dollar figure that reaches Chris names its harness; when two harnesses disagree, the arm fails until the recorded sim passes. Grade late swap exactly as he clicks it (his swap stamp times, his lock book); every-tip runs are information only. (Landed 29 Oct from Vale's grade-on-recorded-sims x2 and test-regime-not-his-click.)
   - Build every lab input from what the served page has before lock, and diff it key-for-key against a served capture before grading any arm: sent payload keys (diversityFloor), contest capacity not final entries, contest order with ties as the page sorts them, role fields from the board rows. The lab's control must reproduce the served or owner book on every night first. (Landed 31 Oct from Monty's lab-payload-not-served-payload x2 and Vale's replay-contest-order-tie, capture-role-source, seed-set-held-inputs.)
5. Test combinations only when the evidence and current brief justify them. Gains need not add. A focused winner stays provisional until the declared regression and confirmation checks pass, including uncertainty and failed attempts.
6. Deliver the best recoverable artifact and a parameter-effect map: measured effects, task-specific limits, harmful/null results, interactions, confidence and evidence. Return the completed finite unit to its coordinator. Any materially broader experiment, new worker or larger resource use follows the existing scope and machine admission rules.

Development cases are not held-out confirmation. Microbenchmark speed is diagnostic until the required end-to-end quality and cost checks pass. Research spend and optimized runtime/cost are separate quantities; unknown billing is unknown. At a stop boundary, account for pending jobs and leave an exact resume event or next proposed test. Do not schedule future work or claim optimality from a plateau.

Derived from David Zhang's MIT-licensed `auto-research`; see [pinned provenance and adaptations](../../provenance/dzhng-skills/README.md).


----- carried file: references/experiments.md (sha256 9e7b3f1aa3fbb770991c13b3cb38b31c7128bc99533712672ac7595c4850e909) -----
# An interpretable experiment record

Reuse the existing research records; do not create another mutable queue.

**Contract:** outcome, evaluator/protocol revision, metric units, fixed baseline identity, improvement rule, correctness tolerances, representative inputs, resource/time limits, repair allowance and finite-unit done boundary.

**Attempt:** hypothesis, parent/candidate/source/model/prompt/data identity as relevant, prediction, command/configuration, seed, raw output, metrics, gate failures, actual resource use and disposition. Version a repaired candidate. Infrastructure failures are invalid or incomplete evidence, not a quality win or measured candidate regression.

**Effect map:** parameter or strategy, tested range, measured effect, affected task types, regressions, interactions, confidence, supporting attempts and uncertainty. Include null and harmful results. Mechanism explanations remain hypotheses unless separately tested.

**Handoff:** best verified artifact, active task, pending job/output location, remaining budget and next proposed test with its decision value. A wider coverage check requires a concrete unresolved claim, not an automatic benchmark expansion.

Example: a 60% baseline with a five-percentage-point target requires 65%; a 5% relative target requires 63%. Retain the owner's actual rule. Repeatedly tuned cases are development evidence. Untouched cases support generalization only when the evaluation protocol and separation were preserved.


