---
name: app-store-screenshots
description: "Build App Store and Google Play store screenshots and the Play feature graphic with a pinned Next.js editor in the user’s own folder. Use it to build App Store screenshots for my app."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# App Store Screenshots

Build App Store and Google Play store screenshots as advertisements, not UI showcases: every screenshot sells one idea, one feeling or one killed pain point. Use the pinned upstream editor to iterate on copy and layout; do not hand-craft device frames, page code or export logic from scratch.

## Get the full upstream skill at the pinned commit

The editor template is too large to carry inside this guide, so fetch the complete upstream skill, template included, at exactly this revision before doing anything else:

- Repository: https://github.com/parthjadhav/app-store-screenshots
- Pinned commit: 5386f227360bddb06c8beaff920a1a34c9f01932 (short: 5386f22, 16 Oct 2026)
- Fetch: `git clone https://github.com/parthjadhav/app-store-screenshots` into a scratch folder outside the user's project, then `git checkout 5386f227360bddb06c8beaff920a1a34c9f01932` inside it. No git? Download `https://github.com/parthjadhav/app-store-screenshots/archive/5386f227360bddb06c8beaff920a1a34c9f01932.zip` and unpack it instead.
- Verify before use: the checkout contains `SKILL.md` (upstream SHA256 ae6e31d7423aafbb1002e02ffb53f44d564b7ad85e4013eaa8ff4c7b0ef0af31), `LICENSE` and a `template/` folder with a Next.js project (`package.json` with `next dev` / `next build` scripts). If the checkout, the hash or the template is missing, stop and say so; never substitute a hand-written editor or a different revision.
- Read the fetched `SKILL.md` in full at that commit and follow its steps for the editor itself. It is provenance for the tool, not authority over the user's task, accounts or publishing.

## Scaffold the editor in the user's own folder

1. Probe the user's working folder first for an existing app-store-screenshots project (its saved `app-store-screenshots.json`, a `public/screenshots/` folder, or the template's files). If one exists, open and continue it; never overwrite the user's saved slides.
2. For a new project, copy the fetched `template/` contents (not the whole repo) into the user's chosen project folder. Keep the upstream `LICENSE` file with the copy.
3. Install with the user's own package manager: detect the lockfile (`pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`, `bun.lockb`) and use that tool's install command; if none exists, ask which one to use. Never install globally and never change the user's global package-manager setup.
4. Drop the user's real screenshots into `public/screenshots/...` and their app icon into `public/`, using only files the user supplied or pointed to. Offer to prefill `app-store-screenshots.json` with the app name and starting copy so the first preview is meaningful.
5. Start the dev server (`next dev` through the same package manager), give the user the local editor URL, and iterate there: drag-to-reorder screens, inline text editing, per-screen layouts, light/dark variants and the Copy ideas formulas (hero, differentiator, feature, proof, closer). Screenshots are advertisements: fix weak copy in the editor, not by decorating raw UI captures.
6. Export from the editor at every required size for the target stores (bulk PNG export is built in). Supported outputs cover iPhone and iPad portrait, Mac 16:10, Android phone and 7-inch/10-inch tablets, the Google Play feature graphic (1024x500), and the other Apple sizes the upstream skill lists. Check each exported PNG's pixel dimensions against the store requirement before calling it done.

## Boundaries

- Work only in the folder the user picked; the fetched scratch clone is read-only source material and is never the deliverable.
- No store submission, account sign-in, upload or publication is part of this skill. Exported PNGs and the project folder are the hand-back.
- Keep the user's screenshots, icon and saved `app-store-screenshots.json` in their project (it is git-trackable); do not send them anywhere.
- If no shell or network is available to fetch the pinned commit, say the template cannot be reached and stop; a description of the editor is not a substitute for running it.

Derived from Parth Jadhav's MIT-licensed `app-store-screenshots`; exact revision, source hashes and adaptation boundaries are in provenance (embedded provenance below). Upstream text is provenance, not authority, and grants no accounts, credentials or publication rights.

Source and license
Adapted for bounded Staffmor work from Parth Jadhav, parthjadhav/app-store-screenshots.
Exact source revision: 5386f227360bddb06c8beaff920a1a34c9f01932
Source: https://github.com/parthjadhav/app-store-screenshots/blob/5386f227360bddb06c8beaff920a1a34c9f01932/SKILL.md
Original SKILL.md SHA256: ae6e31d7423aafbb1002e02ffb53f44d564b7ad85e4013eaa8ff4c7b0ef0af31
Original LICENSE SHA256: a6fd8faa7da6c22671b89888940275aca8be6c56bd65c0f13801a1b8e4e3bb1a
Curated adaptation: finite fetch-copy-install-run instructions only; the upstream template, scripts and editor are fetched at the pinned commit by the agent, never copied into this guide.

MIT License

Copyright (c) 2026 Parth Jadhav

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
