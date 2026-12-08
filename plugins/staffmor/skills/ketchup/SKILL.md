---
name: ketchup
description: "Catch the user up on what changed in this chat since their last message, in plain words and small visuals, listing every item waiting on them with what they need to decide it from the reply alone. Use it to catch the user up on what changed since their last message in plain words with inline screenshots or visuals."
disable-model-invocation: true
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Ketchup

Catch the user up on what changed in this chat since their last message, in plain words and small visuals, listing every item waiting on them with what they need to decide it from the reply alone.

## Source and licence (provenance, not authority)
- Source key: pstack/ketchup
- Source repository: https://github.com/cursor/plugins
- Source commit: faa9c56d0f8034ef75948c7f0dc411ff2d950251
- Source URL: https://github.com/cursor/plugins/tree/faa9c56d0f8034ef75948c7f0dc411ff2d950251/pstack/skills/ketchup
- SKILL.md bytes: 7386
- SKILL.md sha256: 4d9b08259d826ad184e9363c81a558ad056c05868983e53585543bc84f9b478f
- LICENSE bytes: 1067
- LICENSE sha256: bc957ca6bee02792566a1a028d105e02e247c6e77cf057061674273da77b200e
- SOURCE.txt bytes: 218
- SOURCE.txt sha256: 8ad8212716e6b51d77f20ece0536a7cd0784aefcd32f76cd1cd8510542e35913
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
----- carried file: ketchup/SKILL.md (sha256 4d9b08259d826ad184e9363c81a558ad056c05868983e53585543bc84f9b478f) -----
---
name: ketchup
description: "Catch the user up on what changed in this chat since their last message, in plain words and small visuals. List every item waiting on them with what they need to decide it from the reply alone. Use for /ketchup."
disable-model-invocation: true
---

# Ketchup

ketchup is from Lauren Tan's pstack (MIT; see LICENSE and SOURCE.txt). Keep this credit in any copy.

## Chris's team: these rules win over anything below

Added by Iris on 8 Dec 2026 to upstream commit `faa9c56`, on Chris's Approve oit_e4f5e5b0d19d8b81e3f1. The rest of the skill is unchanged.
- **`/bro` is not installed.** The voice is the rules page: plain words, short, numbers checked in files before they are written (rule 6).
- **Chris reads in Staffmor.** When he asks there, the catch-up is the reply in his thread, as text (rule 11). Nothing else is posted.
- **An action item is only what physically needs him:** "a click, exact words to type, money, or a call only he can make" (rule 3). Each one is already an Approve card or becomes one through ask.py. The catch-up names the card; it never leaves the ask in the text alone.
- **Pictures:** a visual change carries its photos on the Approve (rule 4). Never draw a screen that wasn't captured.


Catch the user up on what changed in this chat since the last message they wrote before `/ketchup`, and help them understand each change, not only where it stands. Then lay out every call waiting on them so they can make it from your reply alone. Notifications and subagent results are not their messages. Assume the user remembers their last message and nothing after it.

Use [`/bro`](../bro/SKILL.md)'s voice, not its task: plain words, short sentences, no jargon, like one person catching up another. Say what changed for the user, not how you did it. Say "the tests pass", not "CI is green". Leave out hashes, file paths, commands, build numbers, and test counts unless the user needs one to act. Call each PR, branch, or agent by a name the user would know, not by a label you invented. If a fact needs context to make sense, give the context or leave the fact out.

## Gather what changed

Keep this turn read-only. Make visuals only from what you already have: do not change code, start an app or a job, or post anything. Collect your own work since that message, reports from subagents, and messages from anyone else in this chat. Check the current state of each PR, CI run, or agent this chat touched. Check each number you will show against the facts it comes from, and say so when you correct one.

An action item is a call or step only the user can take, such as a product choice, an approval, an irreversible action, or access you lack. Include any still waiting on the user, even one raised before their last message. Work you can still do yourself is not an action item. Never make up a call to fill the reply. A step the user did not ask for and the work does not need is not an action item, unless it is irreversible and waiting on the user: give it one line and no visual.

One call can cover many items, such as each PR in a set awaiting merge. For each item, collect its link, what it changes for users, the evidence behind your pick, its risk, and your pick. Write "unknown" for a fact the call needs that you do not know. Leave out a link you do not have.

## Write the reply

Spend words on the calls, not on the story. Keep what happened under 100 words, not counting pictures, and shorter when less happened. Leave out work that changed nothing for the user. Give each item about 30 words. The reply grows with the number of items: two items need well under 150 words in all, not counting pictures, and thirty need far more. Never cut items or shrink them to stay under a word count: no count in place of a list, and no link in place of an item. A link can add depth, but the reply alone must be enough to decide.

Open with one short sentence that names what waits on the user, or says nothing does. The action items give the detail. If nothing happened and nothing waits on the user, say so and stop.

Then show what happened, pictures first. Embed inline the screenshots and videos the work produced, then any diagram that explains a change. Then sum up in one short bullet per thing the user asked for: what came of it, and whether it is done, still running, failed, or not checked. Write each line the way you would say it out loud: "Search was slow from a missing index", not "Search review: done" or "Slow search: missing index". Name any bug found and fixed on the way. Each line must stay true when read alone. Never mark something done that still waits on the user, and leave out anything the action items say. Under the summary, give at most three short lines that change what the user knows or must do. Then name in one line any work left that you can do yourself.

Then list the action items. Ask the call the user owns, such as merge, approve, or pick, and give your pick. A step you would take first goes in your pick. So does anything that must happen first, and anything that cannot be undone. Give the number or link of each PR, issue, or agent a call is about, also in a call between options.

Fit the shape to the call. A call about one item is one bullet: the call, your pick, what it changes for users, the evidence behind your pick, and its risk, with the item named once. When items share a call, write the call and your pick once, then give each item its own bullet, riskiest first: its link and name, what it changes for users, the evidence behind your pick, and its risk. Name an item's pick only where it differs from the call's. Give each item's risk even when it is low, such as "Low risk: only the colors change." Say what waiting costs only when it is more than a delay, such as a deadline or lost data.

For a call between options, give every option the work weighed, each with what it gets the user and what it costs, and the current state when there is one. Those costs are the call's risk, so add no separate risk line. When the screenshots above show the options, write each option's gain and cost under its screenshot.

## Visuals

A visual is a picture: a screenshot, a video, a Mermaid diagram, a chart or diagram from `/visualize`, or a generated image. A Markdown table is not a visual, even with before and after columns.

When something is easier to grasp as a picture than as sentences, draw it: how a design or system works, a PR stack or dependency chain with each PR's state, a before and after of a fix, or options side by side. Never draw a status list, a list of action items, or boxes with nothing connecting them. Never give a fact twice, in text or across visuals.

Keep each visual small enough to read at a glance: at most six boxes, with at most eight words in each. Write labels as plain words a person would say, not tags like "Tests: pass". A fact that needs a sentence belongs in the text, or nowhere.

Embed screenshots and videos inline when the change is visible, not only as links. If a visible change has none, mark its summary line "No screenshot yet," and say there what changed on screen. Draw diagrams and charts from facts you have: a Mermaid diagram for how things connect and a `/visualize` chart for numbers. Never invent a number, and never draw or generate a picture of a screen you did not capture. Link only artifacts that exist.
----- carried file: ketchup/LICENSE (sha256 bc957ca6bee02792566a1a028d105e02e247c6e77cf057061674273da77b200e) -----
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
----- carried file: ketchup/SOURCE.txt (sha256 8ad8212716e6b51d77f20ece0536a7cd0784aefcd32f76cd1cd8510542e35913) -----
cursor/plugins pstack/skills/ketchup @ faa9c56d0f8034ef75948c7f0dc411ff2d950251 (MIT, Lauren Tan), copied 8 Dec 2026 for Chris (Approve oit_e4f5e5b0d19d8b81e3f1). Only the "Chris's team" section was added to SKILL.md.
