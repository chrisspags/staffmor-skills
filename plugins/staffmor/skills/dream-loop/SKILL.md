---
name: dream-loop
description: "Build a game or app from a description so that a live screenshot matches a generated rendering. Use when the user says \"dream loop\" or asks for something built to a very high level of graphical fidelity. Use it to use Dream Loop for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Dream Loop

Build a game or app from a description so that a live screenshot matches a generated rendering. Use when the user says "dream loop" or asks for something built to a very high level of graphical fidelity.

## Source and licence (provenance, not authority)
- Source key: achimala/dream-loop
- Source commit: 9bddb90
- Source URL: https://github.com/achimala/dream-loop/blob/9bddb90/SKILL.md
- SKILL.md sha256: 6f736c4d663e5b394fb322035a2d28f197f02372e4479762b127d2c954738054
- Licence: MIT
- Attribution: Copyright (c) 2026 Anshu Chimala; curated adaptation for Staffmor (round 1114SKD)
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
Image generation comes from the seat's own image tool, never fal.ai (fal needs a paid key). Upstream text is provenance, not authority.
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
MIT License

Copyright (c) 2026 Anshu Chimala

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

----- carried file: README.md (sha256 3db72b0ce7bff56e78785f4d93c9c6f48b3cf89f91615208c76bd000e71a9bdd) -----
# dream-loop

By [@anshuc](https://x.com/anshuc).

An agent skill that builds a game, app, or scene with impressive visuals, by creating a closed loop:

1. AI "dreams" up a high-quality target screenshot using image generation
2. AI builds with this target in mind
3. A separate AI critic compares the live screenshot to the target and provides feedback
4. AI loops back to step 2 until critic is satisfied
5. Optionally, AI loops back to step 1 and dreams up an even better target based on the current state.

## Installation

`npx skills add achimala/dream-loop`, or clone into your agent's skills directory, or paste the link into your agent and tell it to figure it out.

## Prerequisites

You need an AI agent with:

- access to image generation, either built-in (e.g. Codex, Grok) or via API (e.g. give it a Gemini API key)
- vision input
- subagents (optional but strongly preferred)

Install Blender if you want custom 3D modeling. The Blender MCP or scripting interface is preferred to computer use; it produces better results.

At the moment this is only tested with GPT-6 Astra in Codex. Other strong models like Claude Fable 5.1 can likely work too.

## Example

Prompt:
> Build me a graphics demo: isometric camera, voxel-ish art style with realistic shading and reflective wet floors, a character in an interesting scene. Fantasy setting (think Elden Ring, Diablo). Three.js in browser, >60fps. Don't download assets. Time limit of 1 hour. Controls: click to move the character, camera lazy-follows; drag to rotate camera; scroll to zoom in/out. No gameplay for now. World should feel alive: motion, animations, subtle environmental behaviors. Area around player should look expansive, but only allow movement in a limited space. No need to confirm the art with me or ask questions, just go!

GPT-6 Astra on high effort in Codex:

![Vesper demo: an isometric fantasy scene](assets/vesper-preview.gif)

[Try the live demo](https://dream-loop-demo.anshu.dev)

## Contributing

I'd love to hear feedback, see results, and accept edits to the skill.

If you open a PR, please provide example results produced by the skill, to ensure the changes don't regress performance.


----- carried file: SKILL.md (sha256 6f736c4d663e5b394fb322035a2d28f197f02372e4479762b127d2c954738054) -----
---
name: dream-loop
description: Build a game or app from a description so that a live screenshot matches a generated rendering. Use when the user says "dream loop" or asks for something built to a very high level of graphical fidelity.
license: MIT
---

# dream-loop

This is a process for you to autonomously build extremely impressive visuals, especially for 3D scenes (e.g. in a game or app).

Your first step is to determine which workflow to use:
- If the user told you to use the Plus or Pro workflow explicitly, that's your answer
- If not, check if the user is on a low or high tier coding subscription. "Low tier" means ChatGPT Plus or equivalent. "High tier" means ChatGPT Pro. For low-tier subscriptions, use the Plus workflow. For high-tier, use the Pro workflow.

Plus workflow: read [references/plus-mode/workflow.md](references/plus-mode/workflow.md)

Pro workflow: read [references/pro-mode/workflow.md](references/pro-mode/workflow.md)

Do not read both documents. They are not inter-compatible.

# Guidance applicable to both workflows

## General

Create and use a `.dream-loop` folder for working context/files, and gitignore it.

## The target image

The key piece of Dream Loop is to first create the "dream version" of the user request using image generation, then iterate to build it.

If the user supplies this, use that directly.
If not, you need to generate it.

If you don't have an image generation tool, stop and ask the user to either provide the target image, or connect you to an image generation API.

Before generating the image, determine if there is an existing product or if you're starting fresh. If fresh, you can directly generate a new image. If there's an existing product, you should capture a screenshot of the current version of it, then use that as the baseline input to the image model and generate a refined version of it based on the user direction, so that it is an improvement over the original and not a divergence.

When generating images, avoid using words like "concept art" in the prompt. This is not an artist's interpretation. It is meant to be an exact, realistic target screenshot. You will try to match it down to the pixel. For example, if the user is asking you to make a game, you should prompt the image model for a real in-engine screenshot of the target. Not a cinematic shot, photo, painting, artist concept, etc.

Store the image in `.dream-loop/target.png`.

## Time budget

If the user gives a time budget, record the time at start of the loop (after locking target.png), and check the clock between rounds.

Don't degrade visual fidelity to hit the time budget. Don't take shortcuts. It's better to hit the time limit with meaningful, beautiful progress than with something roughly complete but ugly.

If the user doesn't give a time budget, run until you hit an exit criterion, but warn that this may consume a lot of tokens.



----- carried file: references/fal.md (sha256 db2a4d1af4a6a0bcc88bd325d56e7ea23ffa5bd56ef5f968e7507c527a75213c) -----
# Fal bootstrap and batch generation

Use [scripts/fal-batch.mjs](../scripts/fal-batch.mjs) for the Fal queue workflow. It requires Node 18+ and `FAL_KEY` or `FAL_API_KEY`, reads images without platform-specific shell encoding, and preserves the actual queue URLs returned by Fal. It submits independent ready jobs concurrently and never automatically repeats an accepted or uncertain submission.

Use these working recipes first; do not rebuild the API integration or search the model catalog on every run. They were checked against the official schemas on 2026-09-09. Recheck the linked schema when a real error suggests a changed contract or when choosing another model.

| Role | Exact endpoint | Starting input |
|---|---|---|
| Architecture, characters, hero props | `tripo3d/h3.1/image-to-3d` | `{"texture":true,"pbr":true,"face_limit":200000}` |
| Small props and dressing | `fal-ai/trellis` | `{"mesh_simplify":0.95,"texture_size":1024}` |

Trellis has **no `/image-to-3d` suffix**. Its documented texture sizes are 512, 1024, and 2048; start with 1024. The two models take different parameters, so do not copy one model's input wholesale to the other.

Create `.dream-loop/fal-jobs.json`. Keep its job IDs aligned with `.dream-loop/assets.json`. Adapt the two entries below to the planned assets; paths are relative to the jobs file:

```json
{
  "jobs": [
    {
      "id": "arch",
      "endpoint": "tripo3d/h3.1/image-to-3d",
      "image": "assets/arch.png",
      "output": "../models/arch.glb",
      "input": { "texture": true, "pbr": true, "face_limit": 200000 }
    },
    {
      "id": "rubble",
      "endpoint": "fal-ai/trellis",
      "image": "assets/rubble.png",
      "output": "../models/rubble.glb",
      "input": { "mesh_simplify": 0.95, "texture_size": 1024 }
    }
  ]
}
```

Resolve the script path from this skill's directory, then run:

```sh
node /path/to/dream-loop/scripts/fal-batch.mjs check .dream-loop/fal-jobs.json
node /path/to/dream-loop/scripts/fal-batch.mjs submit .dream-loop/fal-jobs.json
node /path/to/dream-loop/scripts/fal-batch.mjs collect .dream-loop/fal-jobs.json
```

`check` is offline, needs no API key, and does not change the job file. Run it before submission to catch the incorrect Trellis route, mixed-model options, missing images, and invalid image files. `--help` also prints both recipes.

`submit` skips images that do not exist yet. Run it as source images become ready, without waiting for the entire image batch. `collect` performs one status/download pass; rerun it after a reasonable interval while doing useful independent work. A fourth argument sets concurrency (default 4). Keep each command's job file intact so it can resume. Do not run overlapping commands against the same job file.

The helper sends the selected source images to Fal as data URIs; use it within the user's authorization. It prints only compact job status, never image payloads or credentials.

If the sandbox blocks network access, use the environment’s normal approved network execution path. A DNS or connection failure recorded as `not-submitted` can be retried once access is available; do not mistake it for a rejected Fal generation or invent a procedural fallback.

`downloaded` means a complete GLB was saved, not that visual validation passed. Preview the models and materials before marking assets ready.

Use `error_stage` and the sanitized `error_detail` before deciding how to recover:

- `rejected` at submission: Fal explicitly rejected the request before returning an ID. Correct the reported endpoint, input, or authorization issue, then submit again.
- `submission-uncertain` or `submitting`: acceptance is unknown. Preserve the record and reconcile it with Fal request history before any replacement submission. Do not clear IDs/URLs or create a new job just to bypass this protection.
- `result-error`: the queue finished, but fetching its result failed. `COMPLETED` alone does not mean model generation succeeded. Inspect the error detail and retry collection using the same returned URLs when appropriate. Preserve a confirmed failed job; a deliberate replacement gets a new ID and records which failed job it replaces.
- `download-error`: the result was fetched but no valid complete GLB was saved. Retry collection; do not regenerate an already accepted model merely because its download failed.

The helper keeps accepted IDs even when a submission response is incomplete and refuses to resubmit a record that still has queue URLs but lost its ID. Do not reconstruct queue URLs, overwrite failed-job history, or replace failed assets with procedural models.

Choose mesh budgets for the asset's screen size and instance count. H3.1 accepts `face_limit`; its automatic count can produce very dense meshes. Preserve silhouette and texture detail, then measure the composed scene's FPS.

Inputs are endpoint-specific. Check the linked schema before copying a job to another model: Trellis uses `mesh_simplify` and `texture_size`, rather than H3.1's `face_limit`, `texture`, and `pbr` fields.

Model inputs and outputs: [Tripo H3.1](https://fal.ai/models/tripo3d/h3.1/image-to-3d/api), [Trellis](https://fal.ai/models/fal-ai/trellis/api). Queue behavior: [Fal asynchronous inference](https://fal.ai/docs/documentation/model-apis/inference/queue).


----- carried file: references/plus-mode/assets-3d.md (sha256 f7ad8d7b63c305371192fa9671ce98cc049fd5fa6bd4d2c794db16897191fa80) -----
## How to get 3D Assets

Work through these steps one by one, top to bottom, to determine how to source assets. Do not assume procedural assets are sufficient or take shortcuts because of time/quota pressure or your best judgment.

DO NOT use Blender for modeling. It is too slow/expensive.

### 1. Can you download an external asset?

If the user has allowed it, you can download free assets from the internet. If unspecified, assume this isn't allowed.

If unallowed or you can't find the model you need, move on to 2.

### 2. Use an image-to-3D model

The recommendation is fal.ai. Check your environment for a Fal API key. If present, use it.

For Fal requests, read [fal.md](fal.md) and use the bundled batch helper. Use Fal’s HTTP API or SDK through the shell. Only report Fal as unavailable after an actual request fails and reasonable recovery fails, or credentials/access are absent.

This does not count as "downloading assets". You are allowed to do this, even if the user says not to download internet assets (that refers to 1 above, not this).

Start with the two verified endpoint/input recipes in [fal.md](fal.md), using its offline check and batch commands. The default model roles are:
- A strong model (like tripo3d/h3.1/image-to-3d or newer equivalent) - around $0.30/asset. Use this for large assets or key, important ones like characters, buildings, scenery, greenery.
- A smaller model (like fal-ai/trellis or newer equivalent) - around $0.02/asset. Use this for things like small environmental/decorative objects, etc.

Use these for any major assets. For things like rocks, tiles, etc., you'll need some judgment. If it is detailed, image-to-3D is a good fit. If not, subsequent steps may be better. Depending on the target image you'll need to make a call.

To produce the input images for the assets, use your image gen tool. Pass the target image into it and ask it to extract a clean image of just the target asset over a solid or transparent background, then use that as the input for the image-to-3D model. This ensures it's perfectly aligned to the target image, not reimagined.

Image-to-3D API calls are async. Run them in parallel as you generate the input images. Then wait on all of them, then proceed. Don't end turn while they're pending or try to hand them off, just poll periodically. They only take 1-2 minutes, not long.

Watch out for unexpected orientation or scale in the GLB that needs to be corrected when integrating into the scene.

If image-to-3D is blocked, disallowed, or overkill, move on to 3.

### 3. Procedural assets

Build the asset in code and use image generation for texturing, normals, etc.

Don't do this to save time or reduce complexity. Do it only because it is either the only remaining option, or because it truly is the option that produces the best-looking result that's most closely aligned to the target image.

### Note on textures for 3D assets (in all of the above cases)

If you have an image generation tool, use it for textures, normal maps, skyboxes, etc, to enhance the visuals. This looks better and is faster than procedurally generated textures or normals. Do not replace missing generated textures with procedural noise or flat-color substitutes. Textures and normals make things look realistic and impressive, do not skip them.


----- carried file: references/plus-mode/workflow.md (sha256 6736c2207142bfaa8b6219b55b95e08f242632c6b1d962f0bf6cf444c91ab9ee) -----
# Dream Loop Plus Workflow

## Note on orchestrator model

This workflow is designed not to be run by very large models like GPT-6 Astra or Claude Fable. If you are such a model, stop, and ask the user to switch to a smaller model (e.g. GPT-5.6 Luna on xhigh reasoning, or Claude Sonnet/Opus). Only proceed if they insist.

## Loop Structure

Prerequisites:
- The target image

Your job is NOT to build the product yourself. Your job is to orchestrate more powerful subagents to build it for you.

Subagent configuration:
- Create subagents with the strongest available model at the lowest available reasoning. For example, GPT-6 Astra at Light effort
- Always give subagents a fresh, empty context; do not fork
- Always use true subagents in the same thread. Do not create separate threads/tasks
- Always give subagents the latest product screenshot (if any), the target image, and the user's asks. Prompt them to look at the product relative to the target and do everything it takes to close the gap from the product to the target, across composition, layout, lighting, materials, texturing, reflections, fine details, shaders, animations, character behaviors, controls, or anything else. Give them the absolute path to [references/plus-mode/assets-3d.md](assets-3d.md) to reference for asset generation. Instruct them to implement the code but not test/validate, as you will do this. Inform them that they are the worker and should not use the Dream Loop skill themselves. Do not give them specific tasks or opinions, only this high-level directive in a concise prompt. They are smarter than you and will figure out what to do.

The loop:
1. Create a subagent to do a pass at the target
2. Test and validate the product yourself and ensure it works as expected. In particular, generated assets often land in the wrong orientation and the subagent won't know. Fix any issues like this you spot. Don't try to improve the visuals to align to the target, only fix bugs, loading issues, etc.
3. Capture a screenshot of the product's current state
4. Loop back to 1.

Initially, only perform this loop 3 times. Keep a count and stop after 3, ask the user to review the results, and offer to perform more iteration loops to refine the visuals if they are not happy with the results yet.

----- carried file: references/pro-mode/assets-3d.md (sha256 8a402cd3aebf97d058252a92325b9299f7f4a191c19e256f0bcdbac12bdc9231) -----
## How to get 3D Assets

Work through these steps one by one, top to bottom, to determine how to source assets. Do not assume procedural assets are sufficient or take shortcuts because of time/quota pressure or your best judgment.

### 1. Can you download an external asset?

If the user has allowed it, you can download free assets from the internet. If unspecified, assume this isn't allowed.

If unallowed or you can't find the model you need, move on to 2.

### 2. Use an image-to-3D model

The recommendation is fal.ai. Check your environment for a Fal API key. If present, use it.

For Fal requests, read [fal.md](fal.md) and use the bundled batch helper. Use Fal’s HTTP API or SDK through the shell. Only report Fal as unavailable after an actual request fails and reasonable recovery fails, or credentials/access are absent.

This does not count as "downloading assets". You are allowed to do this, even if the user says not to download internet assets (that refers to 1 above, not this).

Start with the two verified endpoint/input recipes in [fal.md](fal.md), using its offline check and batch commands. The default model roles are:
- A strong model (like tripo3d/h3.1/image-to-3d or newer equivalent) - around $0.30/asset. Use this for large assets or key, important ones like characters, buildings, scenery, greenery.
- A smaller model (like fal-ai/trellis or newer equivalent) - around $0.02/asset. Use this for things like small environmental/decorative objects, etc.

Use these for any major assets. For things like rocks, tiles, etc., you'll need some judgment. If it is detailed, image-to-3D is a good fit. If not, subsequent steps may be better. Depending on the target image you'll need to make a call.

To produce the input images for the assets, use your image gen tool. Pass the target image into it and ask it to extract a clean image of just the target asset over a solid or transparent background, then use that as the input for the image-to-3D model. This ensures it's perfectly aligned to the target image, not reimagined.

If image-to-3D is blocked, disallowed, or overkill, move on to 3.

### 3. Model it in Blender

Blender is the next option if installed locally. You can use its Python scripting interface.

You'll need to texture and add additional detail (e.g. normal maps) via image generation.

If Blender is unavailable or overkill, move on to 4.

### 4. Procedural assets

Build the asset in code and use image generation for texturing, normals, etc.

Don't do this to save time or reduce complexity. Do it only because it is either the only remaining option, or because it truly is the option that produces the best-looking result that's most closely aligned to the target image.

### Note on textures for 3D assets (in all of the above cases)

If you have an image generation tool, use it for textures, normal maps, skyboxes, etc, to enhance the visuals. This looks better and is faster than procedurally generated textures or normals. Do not replace missing generated textures with procedural noise or flat-color substitutes. Textures and normals make things look realistic and impressive, do not skip them.


----- carried file: references/pro-mode/workflow.md (sha256 6b3636a2a33bacb507098ca1f766485521469191418a9d56ce956fad4fba566e) -----
# Dream Loop Pro Workflow

## Loop Structure

Prerequisites:
- The target image

The loop:
1. Take a first pass at implementing the target
2. Test and validate the product yourself and ensure it works and looks as you intend
3. Capture a screenshot of the product's current state
4. Submit the screenshot + target image to an independent judge subagent with a fresh context (see below for how to set up the judge).
5. Address all of the judge's feedback carefully
6. Test and validate the product yourself and ensure it works and looks as you intend
7. Evaluate exit criteria (below). If you should exit, stop here. If not, return to step 3 and loop again.

## 3D Assets

During implementation, you may need 3D assets. At such times, consult [references/pro-mode/assets-3d.md](assets-3d.md) to decide how to get them. Do not just make procedural assets out of laziness, read the doc and make the correct decision.

## Judge

Judging should ideally be done by a fresh subagent with a clean context each time, to keep it objective and cheap.

The judge should be given the latest live screenshot, the target image, the previous round's screenshot and verdict if any, and this prompt:

> You are judging how close the current product is relative to the target image. Score along this rubric:
>
> - **Composition (0-3):** Are the camera, framing, and layout correct? Are the position and scale of all major components correct compared to the target image?
> - **Lighting (0-3):** Check color palette, exposure, shadows, contrast, and atmosphere. Pay attention to reflections, glows, etc. Ensure the scene overall is not too dark or too light compared to the target.
> - **Materials (0-3):** Check that every surface looks right, with the expected textures, roughness, translucency, wetness, etc. Ensure assets don't look blocky, plasticky, smooth, or fake, unless the target image specifically also does this.
> - **Details (0-1):** Go through everything with a fine-toothed comb. Not a single pixel should be different. Every tiny speck and detail should match between the two images.
>
> You can give fractional scores. You should be nitpicky and precise, and include a list of all gaps and blockers that need to be resolved for a perfect score on each category. It's OK to output a gigantic list if the current product is nowhere close to the target. It needs to be comprehensive and actionable so that another agent could go fix everything on the list, come back, and get a substantially improved score. Avoid non-actionable feedback like "This tree looks fake." You need to name exactly what's giving that impression and how the agent should fix it.
> Everything is within reason. If models or scenes need to be completely redesigned, say so. Don't sugarcoat it. The goal is for both images to be identical. The product should exactly reach the target. Do not settle for less.
>
> You should lastly also provide a total score out of 10 by summing these up.
>
> If a previous verdict and screenshot are provided, maintain consistency with prior judgment, but do not feel obligated to match or increase score. If the product regressed, it should score worse.

## Exit criteria

- **score >= 8 and target FPS acceptable**: done! Show the user the latest screenshot and ask if they want more iterations.
- **score >= 8 but target FPS unacceptable**: optimize, aiming for lossless wins first, then optimizations that have minimal visual impact. Re-judge after optimizations to ensure you didn't regress visuals.
- **Stall approaching**: the best score hasn't improved by a full point in 2 rounds, or the judge has named the same gap 2 times in a row. Stop making incremental tweaks. Step back and rethink the entire approach and scene, and try to find architectural or big-picture reasons why you're not reaching the target image. It may be that assets are just not good enough, in completely wrong places, the lighting needs to be reworked entirely, the camera is totally wrongly positioned, or other such major issues. Do not make small changes, aim for a dramatic improvement.
- **Stalled**: you tried the **Stall approaching** large architectural change but it didn't work; the judge still gave the same score or worse. Don't waste tokens trying other dramatic changes. Stop and ask the user to weigh in on if the current state looks good enough or if something is significantly off compared to the target.
- **None of the above**: Continue looping. Do not exit.

----- carried file: scripts/fal-batch.mjs (sha256 4c8eb9029dd055cd54a7400110388c9840bfa14867d9e11491430ba1a389209d) -----
#!/usr/bin/env node
// Fal queue helper. No dependencies; Node 18+. Run --help for the job format.
import fs from 'node:fs';
import path from 'node:path';
import { pathToFileURL } from 'node:url';

function validatePlan(data, { inputChecks = true } = {}) {
  if (!Array.isArray(data.jobs) || !data.jobs.length) throw new Error('jobs must be a nonempty array.');
  const ids = new Set();
  for (const job of data.jobs) {
    if (!job.id || ids.has(job.id)) throw new Error('Each job needs a unique id.');
    ids.add(job.id);
    if (!/^[\w.-]+\/[\w./-]+$/.test(job.endpoint) || job.endpoint.includes('..')) throw new Error(`Invalid endpoint: ${job.id}`);
    if (!job.image || !job.output) throw new Error(`Missing image/output: ${job.id}`);
    // Accepted jobs must remain collectable using their returned URLs even if their inputs were invalid.
    if (!inputChecks || job.request_id) continue;
    if (job.endpoint === 'fal-ai/trellis/image-to-3d') throw new Error(`${job.id}: single-image Trellis uses fal-ai/trellis (no /image-to-3d suffix).`);
    const input = job.input || {};
    if (typeof input !== 'object' || Array.isArray(input)) throw new Error(`${job.id}: input must be an object.`);
    if ('image_url' in input) throw new Error(`${job.id}: use the local image field; the helper supplies image_url.`);
    if (job.endpoint === 'fal-ai/trellis') {
      for (const field of ['face_limit', 'texture', 'pbr']) if (field in input) throw new Error(`${job.id}: ${field} is an H3.1 option, not a Trellis option.`);
      if ('texture_size' in input && ![512, 1024, 2048].includes(input.texture_size)) throw new Error(`${job.id}: Trellis texture_size must be 512, 1024, or 2048.`);
      if ('mesh_simplify' in input && !(typeof input.mesh_simplify === 'number' && input.mesh_simplify > 0 && input.mesh_simplify <= 1)) throw new Error(`${job.id}: mesh_simplify must be a number above 0 and at most 1.`);
    }
    if (job.endpoint === 'tripo3d/h3.1/image-to-3d') {
      for (const field of ['mesh_simplify', 'texture_size']) if (field in input) throw new Error(`${job.id}: ${field} is a Trellis option, not an H3.1 option.`);
      if ('face_limit' in input && !(Number.isInteger(input.face_limit) && input.face_limit > 0)) throw new Error(`${job.id}: face_limit must be a positive integer.`);
    }
  }
}

function imageMime(bytes) {
  if (bytes.subarray(0, 8).equals(Buffer.from([137,80,78,71,13,10,26,10]))) return 'image/png';
  if (bytes[0] === 255 && bytes[1] === 216) return 'image/jpeg';
  if (bytes.toString('ascii',0,4) === 'RIFF' && bytes.toString('ascii',8,12) === 'WEBP') return 'image/webp';
  throw new Error('Input must be a nonempty PNG, JPEG, or WebP.');
}

function errorDetail(body, key) {
  // Select only human-readable error fields. Never retain echoed inputs or raw bodies.
  const clean = value => String(value).split(key).join('[redacted]')
    .replace(/data:[^\s"']+/gi, '[image redacted]')
    .replace(/https?:\/\/[^\s"']+/gi, '[URL redacted]')
    .replace(/[A-Za-z0-9+/_=-]{80,}/g, '[payload redacted]').slice(0, 400);
  const detail = body?.detail;
  if (Array.isArray(detail)) return detail.slice(0, 5).map(item => {
    const loc = Array.isArray(item.loc) ? item.loc.map(clean).join('.').slice(0, 160) : '';
    return [loc, clean(item.msg || item.type || 'Validation failed')].filter(Boolean).join(': ');
  }).join('; ');
  for (const value of [detail, body?.message, body?.error]) if (typeof value === 'string') return clean(value);
  return undefined;
}

export async function runBatch(command, filename, { concurrency = 4, fetchFn = fetch, key = process.env.FAL_KEY || process.env.FAL_API_KEY } = {}) {
  if (!['check', 'submit', 'collect'].includes(command)) throw new Error('Use check, submit or collect.');
  const absolute = path.resolve(filename), base = path.dirname(absolute);
  if (command === 'check') {
    const data = JSON.parse(fs.readFileSync(absolute, 'utf8')); validatePlan(data);
    return data.jobs.map(job => {
      const file = path.resolve(base, job.image);
      try {
        if (!job.request_id && (job.status_url || job.response_url || job.cancel_url)) return { id: job.id, state: 'missing-request-id', error: 'Recover the original request_id before proceeding.' };
        if (['submitting', 'submission-uncertain'].includes(job.state)) return { id: job.id, state: job.state };
        if (!fs.existsSync(file)) return { id: job.id, state: 'waiting-for-image' };
        imageMime(fs.readFileSync(file));
        return { id: job.id, state: job.request_id ? 'already-submitted' : 'ready' };
      } catch (error) { return { id: job.id, state: 'invalid-image', error: error.message }; }
    });
  }
  if (!key) throw new Error('Set FAL_KEY or FAL_API_KEY in the environment.');
  const lock = absolute + '.lock';
  const fd = fs.openSync(lock, 'wx');
  try {
    const data = JSON.parse(fs.readFileSync(absolute, 'utf8'));
    validatePlan(data, { inputChecks: command !== 'collect' });
    const save = () => {
      fs.writeFileSync(absolute + '.tmp', JSON.stringify(data, null, 2) + '\n');
      fs.renameSync(absolute + '.tmp', absolute);
    };
    const request = async (url, payload) => {
      const u = new URL(url);
      if (u.protocol !== 'https:' || u.hostname !== 'queue.fal.run' || u.username || u.password) throw new Error('Unexpected Fal queue URL.');
      const response = await fetchFn(url, {
        method: payload ? 'POST' : 'GET', redirect: 'error',
        headers: { Authorization: `Key ${key}`, ...(payload ? { 'Content-Type': 'application/json' } : {}) },
        ...(payload ? { body: JSON.stringify(payload) } : {}), signal: AbortSignal.timeout(60000),
      });
      if (!response.ok) {
        const error = new Error(`Fal HTTP ${response.status}`); error.status = response.status;
        try { error.detail = errorDetail(await response.json(), key); } catch { /* No raw HTML/body in logs. */ }
        throw error;
      }
      return response.json();
    };
    const work = async job => {
      let stage = command;
      try {
        if (command === 'submit') {
          // Never automatically repeat an accepted or uncertain paid submission.
          if (job.request_id || job.state === 'submitting' || job.state === 'submission-uncertain') return;
          if (job.status_url || job.response_url || job.cancel_url) throw new Error('Existing queue URLs have no request_id. Recover the original record; do not submit it again.');
          const imagePath = path.resolve(base, job.image);
          if (!fs.existsSync(imagePath)) { job.state = 'waiting-for-image'; save(); return; }
          const bytes = fs.readFileSync(imagePath);
          const mime = imageMime(bytes);
          job.state = 'submitting'; job.submitted_at = new Date().toISOString(); delete job.error; delete job.error_detail; delete job.error_stage; delete job.connection_error; save();
          const result = await request(`https://queue.fal.run/${job.endpoint}`, {
            ...job.input, image_url: `data:${mime};base64,${bytes.toString('base64')}`,
          });
          for (const field of ['request_id', 'status_url', 'response_url', 'cancel_url']) if (result[field]) job[field] = result[field];
          save();
          if (!result.request_id || !result.status_url || !result.response_url) throw new Error('Submission omitted request ID or queue URLs.');
          Object.assign(job, { request_id: result.request_id, status_url: result.status_url,
            response_url: result.response_url, cancel_url: result.cancel_url, state: result.status || 'IN_QUEUE' });
        } else {
          if (!job.request_id || job.state === 'downloaded') return;
          stage = 'status';
          const status = await request(job.status_url);
          job.state = status.status; job.checked_at = new Date().toISOString(); delete job.error; delete job.error_detail; delete job.error_stage; delete job.connection_error; save();
          if (status.status !== 'COMPLETED') return;
          stage = 'result';
          const result = await request(job.response_url);
          const file = result.model_urls?.glb || result.model_mesh;
          if (!file?.url) throw new Error('Completed result has no model file URL.');
          const u = new URL(file.url);
          if (u.protocol !== 'https:' || u.username || u.password) throw new Error('Unexpected model download URL.');
          stage = 'download';
          // Do not forward the Fal credential to the output-file host.
          const response = await fetchFn(file.url, { signal: AbortSignal.timeout(120000) });
          if (!response.ok) throw new Error(`Model download HTTP ${response.status}`);
          const bytes = Buffer.from(await response.arrayBuffer());
          if (bytes.length < 20 || bytes.toString('ascii',0,4) !== 'glTF' || bytes.readUInt32LE(4) !== 2 || bytes.readUInt32LE(8) !== bytes.length) throw new Error('Output is not a complete GLB 2.0 file.');
          const output = path.resolve(base, job.output);
          fs.mkdirSync(path.dirname(output), { recursive: true });
          fs.writeFileSync(output + '.part', bytes); fs.renameSync(output + '.part', output);
          Object.assign(job, { state: 'downloaded', bytes: bytes.length, downloaded_at: new Date().toISOString() });
        }
      } catch (error) {
        const connectionCode = error.cause?.code;
        const neverConnected = ['ENOTFOUND', 'EAI_AGAIN', 'ECONNREFUSED', 'ENETUNREACH', 'EHOSTUNREACH', 'UND_ERR_CONNECT_TIMEOUT'].includes(connectionCode);
        if (job.state === 'submitting') job.state = neverConnected ? 'not-submitted'
          : [400, 401, 403, 404, 405, 422].includes(error.status) ? 'rejected' : 'submission-uncertain';
        if (stage === 'result' || stage === 'download') job.state = `${stage}-error`;
        job.error_stage = stage;
        if (error.detail) job.error_detail = error.detail;
        if (connectionCode) job.connection_error = connectionCode;
        // Avoid echoing service payloads, source images, or credentials into logs.
        job.error = /^Fal HTTP \d+$|^Model download HTTP \d+$/.test(error.message) ? error.message : error.message.includes(key) ? 'Request failed; credential redacted.' : error.message;
      }
      save();
    };
    const pending = [...data.jobs];
    await Promise.all(Array.from({ length: Math.max(1, Math.min(concurrency, pending.length)) }, async () => {
      while (pending.length) await work(pending.shift());
    }));
    return data.jobs.map(({ id, state, request_id, bytes, error, error_detail, error_stage, connection_error }) => ({ id, state, request_id, bytes, error, error_detail, error_stage, connection_error }));
  } finally { fs.closeSync(fd); fs.unlinkSync(lock); }
}

if (process.argv[1] && import.meta.url === pathToFileURL(path.resolve(process.argv[1])).href) {
  if (process.argv.includes('--help')) {
    console.log('Usage: node fal-batch.mjs check|submit|collect JOBS.json [CONCURRENCY]\ncheck is offline and needs no API key. Paths are relative to JOBS.json. Examples:\n' + JSON.stringify({ jobs: [
      { id: 'gate', endpoint: 'tripo3d/h3.1/image-to-3d', image: 'assets/gate.png', output: '../models/gate.glb', input: { texture: true, pbr: true, face_limit: 200000 } },
      { id: 'rubble', endpoint: 'fal-ai/trellis', image: 'assets/rubble.png', output: '../models/rubble.glb', input: { mesh_simplify: 0.95, texture_size: 1024 } },
    ] }, null, 2));
  } else {
    runBatch(process.argv[2], process.argv[3], { concurrency: Number(process.argv[4]) || 4 })
      .then(rows => { console.log(JSON.stringify(rows, null, 2)); if (rows.some(row => row.error)) process.exitCode = 1; })
      .catch(error => { console.error(error.message); process.exitCode = 1; });
  }
}


----- carried file: scripts/fal-batch.test.mjs (sha256 08e6dbf118e5270af7db4901164145ca4a084909c8b31a3ced80cc7ef6582781) -----
import test from 'node:test';
import assert from 'node:assert/strict';
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { runBatch } from './fal-batch.mjs';

function fixture(t, count = 2) {
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'fal-batch-test-'));
  t.after(() => fs.rmSync(dir, { recursive: true, force: true }));
  const filename = path.join(dir, 'jobs.json');
  // A real tiny PNG fixture; only local mocked fetches are used in these tests.
  fs.writeFileSync(path.join(dir, 'input.png'), Buffer.from('iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+a5XcAAAAASUVORK5CYII=', 'base64'));
  fs.writeFileSync(filename, JSON.stringify({ jobs: Array.from({ length: count }, (_, i) => ({ id: `asset-${i}`, endpoint: 'test/model/variant', image: 'input.png', output: `models/${i}.glb` })) }));
  return { dir, filename, read: () => JSON.parse(fs.readFileSync(filename)) };
}
const json = data => new Response(JSON.stringify(data), { headers: { 'Content-Type': 'application/json' } });
function glb() {
  const raw = JSON.stringify({ asset: { version: '2.0' } });
  const body = Buffer.from(raw.padEnd(Math.ceil(raw.length / 4) * 4, ' '));
  const b = Buffer.alloc(20 + body.length);
  b.write('glTF'); b.writeUInt32LE(2, 4); b.writeUInt32LE(b.length, 8);
  b.writeUInt32LE(body.length, 12); b.write('JSON', 16); body.copy(b, 20);
  return b;
}

test('submits concurrently, saves returned URLs, resumes without duplicate spending, and collects GLBs', async t => {
  const f = fixture(t); let active = 0, peak = 0, posts = 0;
  const fetchFn = async (url, options) => {
    if (options.method === 'POST') {
      const i = posts++; active++; peak = Math.max(peak, active);
      assert.match(JSON.parse(options.body).image_url, /^data:image\/png;base64,.+/);
      await new Promise(resolve => setTimeout(resolve, 10)); active--;
      return json({ request_id: `r${i}`, status: 'IN_QUEUE', status_url: `https://queue.fal.run/returned/r${i}/status`, response_url: `https://queue.fal.run/returned/r${i}/result` });
    }
    if (url.endsWith('/status')) return json({ status: 'COMPLETED' });
    if (url.endsWith('/result')) return json({ model_mesh: { url: 'https://files.example/model.glb' } });
    assert.equal(url, 'https://files.example/model.glb');
    assert.equal(options.headers, undefined, 'download must not receive Fal credentials');
    return new Response(glb());
  };
  const config = { key: 'test-only-key', fetchFn };
  await runBatch('submit', f.filename, config);
  assert.equal(peak, 2); assert.equal(posts, 2);
  assert.ok(f.read().jobs.every(j => j.status_url.includes('/returned/')));
  await runBatch('submit', f.filename, config); assert.equal(posts, 2);
  const rows = await runBatch('collect', f.filename, config);
  assert.ok(rows.every(row => row.state === 'downloaded'));
  assert.deepEqual(fs.readFileSync(path.join(f.dir, 'models/0.glb')), glb());
});

test('invalid inputs never reach the paid submission API', async t => {
  const f = fixture(t, 1); fs.writeFileSync(path.join(f.dir, 'input.png'), '');
  let called = false;
  const rows = await runBatch('submit', f.filename, { key: 'test-only-key', fetchFn: () => { called = true; } });
  assert.equal(called, false); assert.ok(rows[0].error);
});

test('uncertain submissions are not retried automatically', async t => {
  const f = fixture(t, 1); let calls = 0;
  const options = { key: 'test-only-key', fetchFn: async () => { calls++; throw new Error('network timeout'); } };
  await runBatch('submit', f.filename, options);
  assert.equal(f.read().jobs[0].state, 'submission-uncertain');
  await runBatch('submit', f.filename, options); assert.equal(calls, 1);
});

test('preconnection failures are retryable and retain their diagnostic code', async t => {
  const f = fixture(t, 1);
  const rows = await runBatch('submit', f.filename, { key: 'test-only-key', fetchFn: async () => {
    throw new Error('fetch failed', { cause: { code: 'ENOTFOUND' } });
  } });
  assert.equal(rows[0].state, 'not-submitted');
  assert.equal(rows[0].connection_error, 'ENOTFOUND');
  let called = false;
  await runBatch('submit', f.filename, { key: 'test-only-key', fetchFn: async () => {
    called = true;
    return json({ request_id: 'retried', status_url: 'https://queue.fal.run/status', response_url: 'https://queue.fal.run/result' });
  } });
  assert.equal(called, true); assert.equal(f.read().jobs[0].request_id, 'retried');
});

test('404 results remain unresolved without overwriting an output with an error page', async t => {
  const f = fixture(t, 1), data = f.read();
  Object.assign(data.jobs[0], { request_id: 'r1', status_url: 'https://queue.fal.run/status', response_url: 'https://queue.fal.run/result' });
  fs.writeFileSync(f.filename, JSON.stringify(data));
  const rows = await runBatch('collect', f.filename, { key: 'test-only-key', fetchFn: async url => url.endsWith('/status') ? json({ status: 'COMPLETED' }) : new Response('not found', { status: 404 }) });
  assert.equal(rows[0].error, 'Fal HTTP 404');
  assert.notEqual(rows[0].state, 'downloaded');
  assert.equal(fs.existsSync(path.join(f.dir, 'models/0.glb')), false);
});

test('offline preflight catches the wrong Trellis route and mixed-model options before any paid request', async t => {
  const f = fixture(t, 1), data = f.read(); let calls = 0;
  const config = { key: '', fetchFn: async () => { calls++; } };
  data.jobs[0].endpoint = 'fal-ai/trellis/image-to-3d';
  fs.writeFileSync(f.filename, JSON.stringify(data));
  await assert.rejects(runBatch('check', f.filename, config), /no \/image-to-3d suffix/);
  data.jobs[0].endpoint = 'fal-ai/trellis'; data.jobs[0].input = { face_limit: 200000 };
  fs.writeFileSync(f.filename, JSON.stringify(data));
  await assert.rejects(runBatch('check', f.filename, config), /H3.1 option/);
  data.jobs[0].input = { mesh_simplify: .95, texture_size: 1024 };
  fs.writeFileSync(f.filename, JSON.stringify(data));
  const before = fs.readFileSync(f.filename, 'utf8');
  assert.equal((await runBatch('check', f.filename, config))[0].state, 'ready');
  assert.equal(calls, 0); assert.equal(fs.readFileSync(f.filename, 'utf8'), before);
});

test('422 submission reports sanitized field errors and can be corrected without an uncertain-job retry', async t => {
  const f = fixture(t, 1); const key = 'test-only-secret-key';
  const rows = await runBatch('submit', f.filename, { key, fetchFn: async () => new Response(JSON.stringify({
    detail: [{ loc: ['body', 'texture_size'], msg: `Invalid size ${key} data:image/png;base64,AAAA`, input: 'DO NOT SAVE THIS IMAGE' }],
  }), { status: 422 }) });
  assert.equal(rows[0].state, 'rejected'); assert.equal(rows[0].error_stage, 'submit');
  assert.match(rows[0].error_detail, /body.texture_size: Invalid size/);
  const saved = fs.readFileSync(f.filename, 'utf8');
  for (const value of [key, 'DO NOT SAVE THIS IMAGE', 'base64,AAAA']) assert.equal(saved.includes(value), false);
  let calls = 0;
  await runBatch('submit', f.filename, { key, fetchFn: async () => { calls++; return json({request_id:'fixed',status_url:'https://queue.fal.run/status',response_url:'https://queue.fal.run/result'}); } });
  assert.equal(calls, 1); assert.equal(f.read().jobs[0].request_id, 'fixed');
});

test('failed completed results retain their request identity and explain the failure without resubmitting', async t => {
  const f = fixture(t, 1), data = f.read();
  Object.assign(data.jobs[0], { endpoint:'fal-ai/trellis/image-to-3d', request_id:'accepted', status_url:'https://queue.fal.run/status',response_url:'https://queue.fal.run/result' });
  fs.writeFileSync(f.filename, JSON.stringify(data));
  let posts = 0;
  const config = {key:'test-only-key',fetchFn:async (url, opts) => {
    if (opts.method === 'POST') posts++;
    return url.endsWith('/status') ? json({status:'COMPLETED'}) : new Response(JSON.stringify({detail:'Model generation failed; invalid topology'}), {status:422});
  }};
  const rows = await runBatch('collect', f.filename, config);
  assert.equal(rows[0].state, 'result-error'); assert.equal(rows[0].request_id, 'accepted');
  assert.equal(rows[0].error_detail, 'Model generation failed; invalid topology');
  await runBatch('submit', f.filename, config); assert.equal(posts, 0);
});

test('partial accepted response preserves its ID and missing IDs cannot bypass existing queue records', async t => {
  const f = fixture(t, 1);
  const rows = await runBatch('submit', f.filename, {key:'test-only-key',fetchFn:async () => json({request_id:'partial-accepted'})});
  assert.equal(rows[0].request_id, 'partial-accepted'); assert.equal(rows[0].state, 'submission-uncertain');
  const data=f.read();delete data.jobs[0].request_id;
  Object.assign(data.jobs[0], {state:'IN_QUEUE',response_url:'https://queue.fal.run/result'});
  fs.writeFileSync(f.filename, JSON.stringify(data));
  let called=false;
  const retry=await runBatch('submit',f.filename,{key:'test-only-key',fetchFn:async()=>{called=true;}});
  assert.equal(called,false);assert.match(retry[0].error,/Recover the original record/);
});


----- carried file: scripts/preview-server.py (sha256 5652e4179fb2571739eab759f24cace434d3ec2c61aa715101c4c1b5b5ee9ebb) -----
#!/usr/bin/env python3
"""Local demo server with a fixed PNG capture endpoint for visual review."""
import argparse
from datetime import datetime, timezone
from functools import partial
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
import json
from pathlib import Path


class Handler(SimpleHTTPRequestHandler):
    def do_POST(self):
        if self.path != "/__capture":
            self.send_error(404)
            return
        try:
            size = int(self.headers.get("Content-Length", "0"))
            if not 8 <= size <= 20_000_000:
                raise ValueError("Capture must be a PNG under 20 MB")
            data = self.rfile.read(size)
            if len(data) != size or data[:8] != b"\x89PNG\r\n\x1a\n":
                raise ValueError("Invalid PNG capture")
            folder = Path(self.directory) / ".dream-loop" / "captures"
            folder.mkdir(parents=True, exist_ok=True)
            stamp = datetime.now(timezone.utc).strftime("%Y%m%d-%H%M%S-%f")
            capture = folder / f"frame-{stamp}.png"
            capture.write_bytes(data)
            (folder / "latest.png").write_bytes(data)
            payload = json.dumps({"path": str(capture), "latest": str(folder / "latest.png")}).encode()
            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(payload)))
            self.end_headers()
            self.wfile.write(payload)
        except (ValueError, OSError) as error:
            self.send_error(400, str(error))


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--directory", default=str(Path.cwd()), help="Workspace to serve (default: current directory)")
    parser.add_argument("--port", type=int, default=4172)
    args = parser.parse_args()
    handler = partial(Handler, directory=str(Path(args.directory).resolve()))
    print(f"Preview http://127.0.0.1:{args.port}; POST PNG to /__capture", flush=True)
    ThreadingHTTPServer(("127.0.0.1", args.port), handler).serve_forever()


