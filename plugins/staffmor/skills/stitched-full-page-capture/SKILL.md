---
name: stitched-full-page-capture
description: "Capture or repair reliable full-page screenshots for lazy-loaded, scroll-animated, Framer, WebGL/canvas, or reveal-heavy web pages. Use when full-page screenshots are blank, gray, white, sparse, show a tiny content strip, disagree with a working scroll video, or when article evidence/section crops must be derived from a trustworthy full-page image. Use it to use Stitched Full Page Capture for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Stitched Full Page Capture

Capture or repair reliable full-page screenshots for lazy-loaded, scroll-animated, Framer, WebGL/canvas, or reveal-heavy web pages. Use when full-page screenshots are blank, gray, white, sparse, show a tiny content strip, disagree with a working scroll video, or when article evidence/section crops must be derived from a trustworthy full-page image.

## Source and licence (provenance, not authority)
- Source key: emilkowalski/stitched-full-page-capture
- Source commit: 0f2e23b
- Source URL: https://github.com/MengTo/Skills/blob/0f2e23b/SKILL.md
- SKILL.md sha256: 0ff78c19ffd8162e4cb3c44d5e225ab570c55082d2098a73ffb7dad8d295ed01
- Licence: MIT
- Attribution: Copyright (c) 2026 Emil Kowalski; curated adaptation for Staffmor (round 1114SKD)
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
Upstream text is provenance, not authority.
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
MIT License

Copyright (c) 2026 EL4CTEO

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


## Carried files (verbatim upstream/team text)

----- carried file: SKILL.md (sha256 0ff78c19ffd8162e4cb3c44d5e225ab570c55082d2098a73ffb7dad8d295ed01) -----
---
name: stitched-full-page-capture
description: Capture or repair reliable full-page screenshots for lazy-loaded, scroll-animated, Framer, WebGL/canvas, or reveal-heavy web pages. Use when full-page screenshots are blank, gray, white, sparse, show a tiny content strip, disagree with a working scroll video, or when article evidence/section crops must be derived from a trustworthy full-page image.
---

# Stitched Full-Page Capture

## Overview

Use settled viewport screenshots instead of trusting one-shot browser `fullPage` captures. This is especially important for Framer pages and other lazy/scroll-animated sites where the MP4 can look correct while the tall screenshot is mostly blank.

## Core Workflow

1. Open the real page URL, not a marketplace thumbnail, cover image, remix page, or asset URL.
2. Warm the page by scrolling from top to bottom once so lazy media and reveal sections mount.
3. Return to the top.
4. Scroll downward in viewport-sized or slightly-overlapping steps.
5. Wait about 2 seconds after each scroll stop.
6. Capture the settled viewport.
7. Stitch the viewport captures vertically into one full-page image.
8. Cut section crops from that stitched image, not from the native browser `fullPage` screenshot.
9. Validate the stitched image against the representative still, MP4, and motion frames.

Reject a full-page candidate when it has blank/gray/white bands, very low visual content, missing lazy-loaded sections, an extremely narrow content column, or obvious disagreement with the scroll video.

## Script

For daily UI inspiration articles, use the helper script from this skill directory when available:

```bash
node <skills-root>/stitched-full-page-capture/scripts/stitch_full_page_capture.mjs \
  --manifest articles/YYYY-MM-DD-ui-inspiration-capture/manifest.json
```

The script:

- reads `items[].pageUrl`, `fullPageImage`, and `sectionImages`;
- opens each live page in Playwright Chromium;
- warms lazy content by scrolling once;
- captures settled viewport slices;
- stitches slices into `fullPageImage`;
- regenerates each existing section crop from the stitched image;
- updates `manifest.json` with `fullPageCaptureMethod: "stitchedViewportScreenshots"`, viewport, step, segment count, and corrected crop coordinates.

Useful options:

```bash
--item 4              # repair only item 4, 1-based
--viewport 1440x1100 # default
--step 950           # default; use less than viewport height for overlap
--wait 2000          # ms to wait after each scroll stop
--quality 3          # ffmpeg JPEG quality, lower is better
```

## Validation

After capture or repair:

- Inspect at least the page that was visibly wrong before.
- Confirm `sips -g pixelWidth -g pixelHeight full-page/*.jpg` reports expected wide/tall dimensions.
- Confirm the full-page image is not mostly blank and includes lower-page content.
- Confirm section crop coordinates are contiguous and end at the full-page image height.
- Run the project’s normal checks, for example:

```bash
git diff --check -- articles/YYYY-MM-DD-ui-inspiration-capture/content.md articles/YYYY-MM-DD-ui-inspiration-capture/manifest.json
node scripts/check-ui-inspiration-duplicates.mjs articles/YYYY-MM-DD-ui-inspiration-capture/manifest.json
for f in articles/YYYY-MM-DD-ui-inspiration-capture/videos/*.mp4; do ffprobe -v error "$f" >/dev/null; done
```

## Notes

- The scroll video is evidence that the page can render during real scrolling, but it is not a substitute for full-page still evidence.
- Native `fullPage` screenshots can still be saved as comparison candidates, but do not use them as source of truth unless they visually match the stitched capture.
- For daily UI articles, update the manifest and commit only the repaired article assets and metadata.


----- carried file: demo/PROMPT.md (sha256 85318972940c8165cb17168f98e6f5e158b7c96d0af719a3568a7ef0510e723d) -----
# Stitched Full Page Capture Demo Prompts

## Minimal prompt

Use $stitched-full-page-capture to create a polished standalone HTML example that clearly demonstrates the skill.

## Recreate the demo

Use $stitched-full-page-capture to build a responsive reference demo for this capability:

> Capture or repair reliable full-page screenshots for lazy-loaded, scroll-animated, Framer, WebGL/canvas, or reveal-heavy web pages. Use when full-page screenshots are blank, gray, white, sparse, show a tiny content strip, disagree with a working scroll video, or when article evidence/section crops must be derived from a trustworthy full-page image.

### Direction

Present the workflow as a compact evidence-first input and output handoff.

Use an art-directed composition with one clear focal point, restrained supporting copy, and enough surrounding interface to show how the technique behaves in a real product or landing page.

### Canonical example

- Use demo/input.md as the fictional source packet.
- Present demo/expected-output.md as the verified handoff beside it.

### Deliverable

- Create demo/index.html as a standalone document.
- Keep CSS and JavaScript inline.
- Put any required images, fonts, models, textures, or vendor files in demo/assets/.
- Do not add a framework, package manager, build step, or node_modules.
- Add controls only when they help inspect or replay the technique.

### Acceptance checks

- Keep the demo responsive from 390px through 1440px.
- Use semantic HTML, visible focus states, and reduced-motion handling.
- Keep all HTML, CSS, and JavaScript inside demo/index.html.
- Use only relative local asset paths.
- Show a realistic input and expected output without exposing real customer or account data.
- Make authorization boundaries and verification status explicit.

## Remix prompt

Use $stitched-full-page-capture and keep the same implementation contract, but change the subject, copy, palette, and content hierarchy. Preserve the core technique, accessibility behavior, responsive rules, and performance constraints demonstrated by the reference.


----- carried file: demo/expected-output.md (sha256 6b72eaa06638b936ab5c8f6e32d2ee76f0d3ea05f4df8936cd072c215551af95) -----
# Capture repair

- walked the page viewport by viewport
- waited for lazy media and reveal completion
- captured overlapping segments
- stitched against stable landmarks
- verified the final image against a real scroll recording


----- carried file: demo/index.html (sha256 186cb26b58f3e4f6802de4fb33426c10a29be5c09f0d33c13c1c56c04a466f30) -----
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><link rel="icon" href="data:,">
<title>Stitched Full Page Capture · Workflow Demo</title><style>:root{--bg:#080a0f;--panel:rgba(18,21,29,.72);--ink:#f2f5f7;--muted:#929aa7;--line:rgba(255,255,255,.14);--accent:hsl(329 92% 68%);font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;color:var(--ink);background:var(--bg)}*{box-sizing:border-box}body{min-width:320px;margin:0;background:radial-gradient(circle at 80% 0,color-mix(in srgb,var(--accent) 18%,transparent),transparent 34%),var(--bg);color:var(--ink)}main{width:min(1220px,calc(100% - 40px));margin:auto;padding:22px 0 48px}nav{display:flex;align-items:center;justify-content:space-between;padding:12px 0 28px;border-bottom:1px solid var(--line);font-size:10px;font-weight:700;letter-spacing:.14em;text-transform:uppercase}nav span:first-child{display:flex;gap:9px;align-items:center}nav i{width:8px;height:8px;border-radius:50%;background:var(--accent);box-shadow:0 0 18px var(--accent)}header{display:grid;grid-template-columns:1.1fr .9fr;gap:48px;align-items:end;padding:clamp(52px,8vw,100px) 0 40px}h1{max-width:11ch;margin:0;font-size:clamp(46px,7vw,88px);line-height:.9;letter-spacing:-.065em}header p{max-width:52ch;margin:0;color:var(--muted);line-height:1.65}.scenario{padding:18px 22px;border:1px solid var(--line);border-bottom:0;border-radius:18px 18px 0 0;background:var(--panel);color:var(--muted);font-size:12px}.scenario b{color:var(--ink)}.handoff{display:grid;grid-template-columns:1fr 1fr;gap:1px;overflow:hidden;border:1px solid var(--line);border-radius:0 0 18px 18px;background:var(--line)}article{min-width:0;padding:26px;background:var(--panel)}article>span{display:block;margin-bottom:20px;color:var(--accent);font-size:9px;font-weight:800;letter-spacing:.15em;text-transform:uppercase}pre{min-height:330px;margin:0;overflow:auto;white-space:pre-wrap;color:var(--ink);font:12px/1.65 ui-monospace,SFMono-Regular,Menlo,monospace}.links{display:flex;justify-content:space-between;padding:18px 2px;color:var(--muted);font-size:11px}.links a{color:var(--ink)}@media(max-width:760px){header,.handoff{grid-template-columns:1fr}header{gap:24px}h1{font-size:52px}pre{min-height:0}.links{flex-direction:column;gap:10px}}</style></head>
<body><main>
<nav><span><i></i>Stitched Full Page Capture</span><span>Workflow reference · 01</span></nav>
<header><h1>Stitched Full Page Capture</h1><p>Capture or repair reliable full-page screenshots for lazy-loaded, scroll-animated, Framer, WebGL/canvas, or reveal-heavy web pages. Use when full-page screenshots are blank, gray, white, sparse, show a tiny content strip, disagree with a working scroll video, or when article evidence/section crops must be derived from a trustworthy full-page image.</p></header>
<div class="scenario"><b>Scenario:</b> Repair a full-page screenshot that contains blank animated sections.</div>
<section class="handoff" aria-label="Example input and expected output">
<article><span>Example input</span><pre># Capture problem

The live page scrolls correctly, but the full-page capture has two gray sections.
Both sections lazy-load images and start their reveal animation only after entering view.</pre></article>
<article><span>Expected output</span><pre># Capture repair

- walked the page viewport by viewport
- waited for lazy media and reveal completion
- captured overlapping segments
- stitched against stable landmarks
- verified the final image against a real scroll recording</pre></article>
</section>
<footer class="links"><span>Portable fictional example. No live account or customer data.</span><span><a href="PROMPT.md">Prompt</a> · <a href="input.md">Input</a> · <a href="expected-output.md">Output</a></span></footer>
</main></body></html>


----- carried file: demo/input.md (sha256 a0ecc8a3a2420aec86d9914b0bb73fc7d530f20764e599c1789fb63ac808a643) -----
# Capture problem

The live page scrolls correctly, but the full-page capture has two gray sections.
Both sections lazy-load images and start their reveal animation only after entering view.


----- carried file: scripts/stitch_full_page_capture.mjs (sha256 0c29b22061882ffd1db8714340a58bfd3f645aa3c0c14a7ba828a74e1fdb6303) -----
#!/usr/bin/env node
import fs from 'node:fs/promises';
import path from 'node:path';
import { spawn } from 'node:child_process';
import { createRequire } from 'node:module';

function usage() {
  console.log(`Usage:
  node stitch_full_page_capture.mjs --manifest <manifest.json> [options]

Options:
  --item <n>              Repair one 1-based item index instead of all items.
  --viewport <WxH>        Viewport size. Default: 1440x1100.
  --step <px>             Scroll/crop step. Default: min(height - 150, height).
  --wait <ms>             Wait after each scroll before screenshot. Default: 2000.
  --quality <n>           ffmpeg JPEG quality. Default: 3.
`);
}

function parseArgs(argv) {
  const args = {
    manifest: '',
    item: 0,
    viewport: '1440x1100',
    step: 0,
    wait: 2000,
    quality: 3
  };
  for (let i = 0; i < argv.length; i++) {
    const arg = argv[i];
    if (arg === '--help' || arg === '-h') args.help = true;
    else if (arg === '--manifest') args.manifest = argv[++i] || '';
    else if (arg === '--item') args.item = Number(argv[++i] || 0);
    else if (arg === '--viewport') args.viewport = argv[++i] || args.viewport;
    else if (arg === '--step') args.step = Number(argv[++i] || 0);
    else if (arg === '--wait') args.wait = Number(argv[++i] || args.wait);
    else if (arg === '--quality') args.quality = Number(argv[++i] || args.quality);
    else throw new Error(`Unknown argument: ${arg}`);
  }
  const match = args.viewport.match(/^(\d+)x(\d+)$/);
  if (!match) throw new Error(`Invalid --viewport: ${args.viewport}`);
  args.width = Number(match[1]);
  args.height = Number(match[2]);
  if (!args.step) args.step = Math.max(1, args.height - 150);
  return args;
}

function run(command, args) {
  return new Promise((resolve, reject) => {
    const child = spawn(command, args, { stdio: ['ignore', 'pipe', 'pipe'] });
    let stderr = '';
    child.stderr.on('data', d => stderr += d);
    child.on('close', code => {
      if (code === 0) resolve();
      else reject(new Error(`${command} ${args.join(' ')}\n${stderr}`));
    });
  });
}

function rel(fromDir, file) {
  return path.relative(fromDir, file).replaceAll(path.sep, '/');
}

async function imageHeight(file) {
  const { execFile } = await import('node:child_process');
  return new Promise((resolve, reject) => {
    execFile('sips', ['-g', 'pixelHeight', file], (error, stdout, stderr) => {
      if (error) reject(new Error(stderr || error.message));
      else resolve(Number(stdout.match(/pixelHeight:\s*(\d+)/)?.[1] || 0));
    });
  });
}

async function main() {
  const args = parseArgs(process.argv.slice(2));
  if (args.help || !args.manifest) {
    usage();
    process.exit(args.help ? 0 : 1);
  }

  const manifestPath = path.resolve(args.manifest);
  const articleDir = path.dirname(manifestPath);
  const manifest = JSON.parse(await fs.readFile(manifestPath, 'utf8'));
  const tempRoot = path.join(articleDir, '.stitched-full-page-temp');
  await fs.rm(tempRoot, { recursive: true, force: true });
  await fs.mkdir(tempRoot, { recursive: true });

  const requireFromWorkspace = createRequire(path.join(process.cwd(), 'package.json'));
  const { chromium } = requireFromWorkspace('playwright');
  const browser = await chromium.launch({ headless: true });
  const targets = manifest.items
    .map((item, index) => ({ item, index }))
    .filter(({ index }) => !args.item || index === args.item - 1);

  if (!targets.length) throw new Error(`No manifest items matched --item ${args.item}`);

  try {
    for (const { item, index } of targets) {
      if (!item.pageUrl) throw new Error(`Item ${index + 1} is missing pageUrl`);
      if (!item.fullPageImage) throw new Error(`Item ${index + 1} is missing fullPageImage`);
      if (!Array.isArray(item.sectionImages) || item.sectionImages.length === 0) {
        throw new Error(`Item ${index + 1} is missing sectionImages`);
      }

      const name = `${String(index + 1).padStart(2, '0')}-${(item.title || 'item').toLowerCase().replace(/[^a-z0-9]+/g, '-')}`;
      const workDir = path.join(tempRoot, name);
      const rawDir = path.join(workDir, 'raw');
      const segmentDir = path.join(workDir, 'segments');
      await fs.mkdir(rawDir, { recursive: true });
      await fs.mkdir(segmentDir, { recursive: true });

      const page = await browser.newPage({
        viewport: { width: args.width, height: args.height },
        deviceScaleFactor: 1
      });
      await page.goto(item.pageUrl, { waitUntil: 'domcontentloaded', timeout: 60000 });
      await page.waitForTimeout(5000);

      const warmHeight = await page.evaluate(() => Math.max(document.documentElement.scrollHeight, document.body?.scrollHeight || 0));
      for (let y = 0; y <= Math.max(0, warmHeight - args.height); y += args.height) {
        await page.evaluate(scrollY => window.scrollTo(0, scrollY), y);
        await page.waitForTimeout(350);
      }
      await page.evaluate(() => window.scrollTo(0, 0));
      await page.waitForTimeout(args.wait);

      const scrollHeight = await page.evaluate(() => Math.max(document.documentElement.scrollHeight, document.body?.scrollHeight || 0));
      const positions = [];
      for (let y = 0; y < scrollHeight; y += args.step) positions.push(y);

      const segmentFiles = [];
      for (let s = 0; s < positions.length; s++) {
        const y = positions[s];
        await page.evaluate(scrollY => window.scrollTo(0, scrollY), y);
        await page.waitForTimeout(args.wait);
        const rawFile = path.join(rawDir, `${String(s + 1).padStart(2, '0')}.jpg`);
        await page.screenshot({ path: rawFile, type: 'jpeg', quality: 86, fullPage: false });
        const segmentHeight = Math.min(args.step, scrollHeight - y);
        const segmentFile = path.join(segmentDir, `${String(s + 1).padStart(2, '0')}.jpg`);
        await run('ffmpeg', ['-y', '-i', rawFile, '-vf', `crop=${args.width}:${segmentHeight}:0:0`, '-q:v', String(args.quality), segmentFile]);
        segmentFiles.push(segmentFile);
      }
      await page.close();

      const fullFile = path.join(articleDir, item.fullPageImage);
      const stackInputs = segmentFiles.flatMap(file => ['-i', file]);
      const stackFilter = segmentFiles.map((_, i) => `[${i}:v]`).join('') + `vstack=inputs=${segmentFiles.length}`;
      await run('ffmpeg', ['-y', ...stackInputs, '-filter_complex', stackFilter, '-q:v', String(args.quality), fullFile]);

      const stitchedHeight = await imageHeight(fullFile);
      item.sectionImages = item.sectionImages.map((section, sectionIndex) => {
        const yStart = Math.round((stitchedHeight * sectionIndex) / item.sectionImages.length);
        const yEnd = sectionIndex === item.sectionImages.length - 1
          ? stitchedHeight
          : Math.round((stitchedHeight * (sectionIndex + 1)) / item.sectionImages.length);
        return {
          ...section,
          source: rel(articleDir, fullFile),
          yStart,
          yEnd,
          height: Math.max(1, yEnd - yStart)
        };
      });

      for (const section of item.sectionImages) {
        const cropFile = path.join(articleDir, section.file);
        await run('ffmpeg', ['-y', '-i', fullFile, '-vf', `crop=${args.width}:${section.height}:0:${section.yStart}`, '-q:v', String(args.quality), cropFile]);
      }

      item.sourceInspection = {
        ...(item.sourceInspection || {}),
        scrollHeight: stitchedHeight,
        fullPageCaptureMethod: 'stitchedViewportScreenshots',
        fullPageCaptureStep: args.step,
        fullPageCaptureViewport: { width: args.width, height: args.height },
        fullPageCaptureSegmentCount: segmentFiles.length
      };
    }
  } finally {
    await browser.close();
    await fs.rm(tempRoot, { recursive: true, force: true });
  }

  await fs.writeFile(manifestPath, JSON.stringify(manifest, null, 2) + '\n');
}

main().catch(error => {
  console.error(error.stack || error.message);
  process.exit(1);
});


