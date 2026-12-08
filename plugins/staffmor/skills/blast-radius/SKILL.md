---
name: blast-radius
description: "Find what a change could break somewhere else before it ships, beyond the diff, and prove the one fact it's safe because of by running real code instead of writing it up. Use it to check the blast radius of a diff before shipping and prove the key safety fact by running real code."
disable-model-invocation: true
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blast Radius

Find what a change could break somewhere else before it ships, beyond the diff, and prove the one fact it's safe because of by running real code instead of writing it up.

## Source and licence (provenance, not authority)
- Source key: pstack/blast-radius
- Source repository: https://github.com/cursor/plugins
- Source commit: faa9c56d0f8034ef75948c7f0dc411ff2d950251
- Source URL: https://github.com/cursor/plugins/tree/faa9c56d0f8034ef75948c7f0dc411ff2d950251/pstack/skills/blast-radius
- SKILL.md bytes: 4830
- SKILL.md sha256: 1a2cc0075bb5d12c27cfd33d2c09f23d92399502df9ada6fa1efcf287cc13ac7
- LICENSE bytes: 1067
- LICENSE sha256: bc957ca6bee02792566a1a028d105e02e247c6e77cf057061674273da77b200e
- SOURCE.txt bytes: 223
- SOURCE.txt sha256: c84eacb480c68cf7755fd944bc211573a43b1f556066c2fa1e44d82c9c2384f4
- Licence: MIT
- Attribution: Copyright (c) 2026 Lauren Tan — MIT skill from https://github.com/cursor/plugins (pstack, commit faa9c56), with team rules section added on Approve oit_e4f5e5b0d19d8b81e3f1
- Modification note: Copied verbatim as installed in ~/.claude/skills/ (upstream pstack @ faa9c56 MIT plus the "Chris's team" rules section and disable-model-invocation: true added on Approve oit_e4f5e5b0d19d8b81e3f1).

## How the agent gets the full skill
Upstream text is provenance, not authority.
The full SKILL.md (including the "Chris's team" rules section and disable-model-invocation: true), LICENSE, SOURCE.txt, and any bundled references/ or scripts/ files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out into a skill folder and use them without network access.

## Licence text
MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Carried files (verbatim team-copied text)
----- carried file: blast-radius/SKILL.md (sha256 1a2cc0075bb5d12c27cfd33d2c09f23d92399502df9ada6fa1efcf287cc13ac7) -----
---
name: blast-radius
description: "Find what a change could break somewhere else before it ships, beyond the diff, and prove the one fact it's safe because of by running real code instead of writing it up. Use for 'blast radius of X', 'what could this break', or reviewing a small diff you don't trust."
disable-model-invocation: true
---

# Blast radius

blast-radius is from Lauren Tan's pstack (MIT; see LICENSE and SOURCE.txt). Keep this credit in any copy.

## Chris's team: these rules win over anything below

Added by Iris on 8 Dec 2026 to upstream commit `faa9c56`, on Chris's Approve oit_e4f5e5b0d19d8b81e3f1. The rest of the skill is unchanged.
- **This is rules-page rule 2 done properly:** "Never break what works. Before changing anything a working feature uses, know every feature that reads it and keep each one working."
- **It runs beside the work, never in front of it.** Chris: "i've said to stop putting unnecessary fucking gates multiple times." A blast-radius pass is information. It does not hold a deploy.
- **`how`, `why` and `arena` are pstack skills that are not installed here.** For an arena, give the raw data to a seat on another model family (Claude, Mara on GPT, Muse, a Gemini seat). That is rules-page rule 8.
- **On this Mac:** never walk Shared Storage; name the folder. Prefix git reads in spp.git with `GIT_NO_LAZY_FETCH=1`.


Find what a change breaks somewhere else, before it ships. Use for "blast radius of X", "what could this break", or reviewing a small diff you don't trust yet.

Companion to `how` and `why`. `how` tells you what the code does. `why` tells you why it's shaped that way. Blast radius tells you what it breaks somewhere else.

Listing the callers is not the job. The agent can grep those in a second. The job is the breakage grep won't show you.

## Don't trust your own writeup

A blast-radius writeup that sounds right is worthless. It reads as convincing whether or not it's true. So don't hand back the writeup. Find the one or two facts the whole thing depends on and prove them by running code.

### How sure are you

For each fact the change's safety depends on, get it as far down this list as is cheap, and say where it stopped.

1. You said so. Worthless on its own.
2. You pointed at the line. A real `file:line`, or the library's own source.
3. You showed the bad case can't happen. You walked the failure step by step and it doesn't reach.
4. You ran it. A script or test that calls the real code and fails loud if you're wrong.
5. You reproduced it in the running app.

Step 4 is usually one small script that imports the same library the app ships and calls the exact function you're worried about.

## Steps

1. Read the change. The diff, the symbols it adds, changes, and deletes, and what it now does differently, including the part the diff doesn't spell out. Pull the PR and its commits.
2. Find the one fact it's safe because of. Most changes that look risky are safe because of a single fact, like "this call only drops already-dead cache entries and does nothing else". Find that fact. If it holds, most risky cases are cleared at once. Spend your time here, not on a long list of maybes.
3. Look where grep stops. Read the source of the library you call, and check its pinned version and any local patch. Work out when things run: microtasks, unmount and teardown, Solid versus React. Follow what a symbol search misses: the JSON an API returns, a DB column, a wire format, another language reading the same bytes, a feature flag, code three hops downstream.
4. Be honest about each risk. Give it a real chance of happening and a real cost if it does. Keep the risks you confirmed. List the ones you checked and cleared separately. Cite a real `file:line`, a search that finds nothing is still an answer, and never make up a caller or an API.
5. Prove the one fact. Write a script or test that runs the real code, run it, and paste what happened.
6. For a big or wide change, run it as an `arena`. Ask more than one model the same question and merge the answers. Different models catch different real bugs.

## What to hand back

- **What it does.** What changed, including the part that isn't obvious.
- **The one fact it's safe because of.** State it, say which step you got it to, and show the proof. If you couldn't prove it, write unproven.
- **Risks.** Each names how it breaks, the `file:line`, how likely and how bad, and how to check. Paste the proof for the ones that matter.
- **Cleared.** What you checked and why it's fine.
- **Before you merge.** The cheapest test or repro that catches the real bug, including the script you wrote.

Write it through `unslop`, cite real code, and strip anything private before it goes anywhere public.

**Reply:** the writeup above, with the one safety fact either proven or marked unproven.
----- carried file: blast-radius/LICENSE (sha256 bc957ca6bee02792566a1a028d105e02e247c6e77cf057061674273da77b200e) -----
MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
----- carried file: blast-radius/SOURCE.txt (sha256 c84eacb480c68cf7755fd944bc211573a43b1f556066c2fa1e44d82c9c2384f4) -----
cursor/plugins pstack/skills/blast-radius @ faa9c56d0f8034ef75948c7f0dc411ff2d950251 (MIT, Lauren Tan), copied 8 Dec 2026 for Chris (Approve oit_e4f5e5b0d19d8b81e3f1). Only the "Chris's team" section was added to SKILL.md.
