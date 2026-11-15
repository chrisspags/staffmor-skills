---
name: html-reel
description: "Turn a tweet, a video, a YouTube video or a landing page into a 9:16 reel (Instagram Reels, TikTok, Shorts) that says what the source says and looks like it, with every cut on a word. Read the source (its words, its media, its measured fonts and colours), pick a structure (a promo, a showcase, \"found this\", an explainer, before and after), write the script in the creator's voice from the source's own facts, make the voice with timestamps (their cloned ElevenLabs voice), then build the picture from HTML scenes drawn from one clock (window.__frame(t)) in the source's look, opening on its cover (. Use it to use Html Reel for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Html Reel

Turn a tweet, a video, a YouTube video or a landing page into a 9:16 reel (Instagram Reels, TikTok, Shorts) that says what the source says and looks like it, with every cut on a word. Read the source (its words, its media, its measured fonts and colours), pick a structure (a promo, a showcase, "found this", an explainer, before and after), write the script in the creator's voice from the source's own facts, make the voice with timestamps (their cloned ElevenLabs voice), then build the picture from HTML scenes drawn from one clock (window.__frame(t)) in the source's look, opening on its cover (

## Source and licence (provenance, not authority)
- Source key: emilkowalski/html-reel
- Source commit: 0f2e23b
- Source URL: https://github.com/MengTo/Skills/blob/0f2e23b/SKILL.md
- SKILL.md sha256: 2424e0eccaaa4d92caac7aaad2c97fff3ca500a66758f8e1c6e9230137303789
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

----- carried file: SKILL.md (sha256 2424e0eccaaa4d92caac7aaad2c97fff3ca500a66758f8e1c6e9230137303789) -----
---
name: html-reel
description: Turn a tweet, a video, a YouTube video or a landing page into a 9:16 reel (Instagram Reels, TikTok, Shorts) that says what the source says and looks like it, with every cut on a word. Read the source (its words, its media, its measured fonts and colours), pick a structure (a promo, a showcase, "found this", an explainer, before and after), write the script in the creator's voice from the source's own facts, make the voice with timestamps (their cloned ElevenLabs voice), then build the picture from HTML scenes drawn from one clock (window.__frame(t)) in the source's look, opening on its cover (the hook's best moment as the first frame), its demo video framed and cut to words, and assemble it in Fil's video editor over MCP. The creator is in it from the first draft as a placeholder in the camera layouts (a backlit studio silhouette) (full frame, a bubble, half the frame), swapped for their phone takes when they record, and everything retimed to their own words by word anchors, t = W(τ); a reel can also be faceless. Use when someone wants a reel, a short or a vertical video from a post, a thread, a launch, a landing page, a demo video or a YouTube video, "a reel like this one", or a talking-head promo cut to their own delivery.
---

# HTML Reel

**HTML scenes · DreamCut · Fil's video editor over MCP · ffmpeg.** A scene engine without a framework is in `scripts/reel-clock.js`.

A reel is a voice with pictures cut to it. This skill makes one from a source someone already has, a tweet, a landing page, a YouTube video or a video file, so it says what that source says and looks like it: its words become the script, its media the picture, its fonts and colours the titles. Every picture follows the words: a title lands on its word, the demo cuts on the line that names it, a sound effect hits on the reveal. The creator is in it from the first draft, a backlit silhouette standing where their camera goes, so the reel is complete before they record a word; their takes replace it, and because the scenes are HTML drawn from one clock, everything is retimed to their real delivery without animating anything again.

**Boundary.** Use `html-demo` for a live app window on a web page (no video file). Use `browser-video-recording` for a polished screen recording on its own. Use `website-to-motion-design` to turn a page into a fixed-length motion piece with no voice. Use this skill when the deliverable is a vertical video cut to a voice, from a source.

**Provenance.** Extracted from Meng To's launch reel for HTML Demo (fil.design/skills/html-demo), October 2026: a 24.7 s reference reel's eight layouts studied, a scratch voice in his cloned ElevenLabs voice, four DreamCut recordings of the skill page, an HTML hook and tail rendered frame by frame, three drafts in Fil's video editor, two blind judges a round, then his two phone takes cut into one 33.7 s reel on his own word timings, and later one landscape take, its pauses cut, retimed the same way into 37.5 s. Then made general: each of three of his posts (MiniMax landing pages, a reverse-engineered smart home, the Anatomy skill) turned into a reel in its own look, first faceless, then again with a placeholder in the camera layouts (first an ink drawing of him, then a backlit studio silhouette), cinematic type and captions, previewed locally before Fil. The files and numbers below are from those runs.

## The mechanism

**Everything is placed on word times, and everything drawn is a pure function of t.** Each HTML scene sets every element from `t`, the seconds into the scene, through `window.__frame(t)`, at a fixed 540 × 960 stage rendered at 2× (1080 × 1920). A renderer calls it once a frame and screenshots; nothing reads a clock. So when the real take arrives, word anchors give a piecewise-linear map from the real seconds τ to the scratch seconds t, and the scene renders again at `t = W(τ)`: the same animation, on the new delivery, with no judder.

Take that away and the reel can't follow a person. A scene animated with CSS timelines, GSAP timelines or timers plays at its own pace; to fit a new take it has to be re-animated by hand, line by line, and the cuts drift a few frames each time. A screen recording can't be retimed either, so it's cut at its events and each piece gets its own speed.

```js
// hook.js, on reel-clock.js: times are the scratch voice's words.
const T = { look: 0.27, recording: 1.1, zoom: 3.25, sharp: 4.54, html: 7.22 };
HTMLReel.scene({
  dur: 8.6,
  anchors: ANCHORS,                       // [[τ, t], …] once the real take exists
  draw(t, $) {
    $('#win').style.transform = `scale(${1 + 2.8 * ease(t, T.zoom, T.zoom + 1.2)})`;
    $('#w-recording').style.transform = `translateY(${(1 - word(t, T.recording, 2.2)) * 135}%)`;
    $('#tags').style.opacity = ease(t, T.html - 0.3, T.html);
  },
});
```

`scripts/render-frames.mjs` renders any such page to an MP4 (and checks the safe area every frame); Fil's video editor plays the same page as an HTML scene, stepping its clock frame by frame; a browser plays it live with `?controls`.

## Workflow

1. **Read the source** (`scripts/read-source.mjs <tweet | page | YouTube | file> --out source --follow`, `references/source.md`). Finish `Source.md`: its words word for word, the facts the reel may say, the one idea, the hook, whose work it is, the ask. Finish `Look.md` from what was measured and the frames: the shape, ground, ink, accent, and type as three roles (setup, payoff, labels), background, motifs, motion.
2. **Pick the structure, the shape and the layouts** (`references/structures.md`): a promo (`references/formula.md`, studied from a reference reel), a showcase, "found this", an explainer, before and after; 9:16, 4:5, 1:1 or 16:9; and for each beat its layout, the creator's face growing as the ask grows (none in the hook, a bubble, half the frame, full for the ask). Faceless only when the creator won't be on camera. A reference reel the creator likes gives structure and timing, never its look.
   - **Make the camera placeholder**: a backlit studio silhouette photograph, from a photo of the creator (or of any model), lit only from behind against a softly glowing warm cream backdrop, the face in shadow with its features faint, head and shoulders looking into the lens, upright 9:16, the nose at the frame's centre and the chin about 60% down, labelled CAMERA · PLACEHOLDER (in Fil, an image node with Nano Banana editing the photo). It stands in every camera layout until a take replaces it, and a take framed the same needs no reframing.
3. **Write the script in the creator's voice** from Source.md, one line per beat: their own sentences, shortened; only the facts Source.md lists; other people credited by name. Size it to the voice's pace, not a reader's: a cloned voice reads about 2.2–2.4 words a second with its sentence pauses (a person on camera about 2.6), so 30 s holds about 65–70 words. Write for the ear: numbers and names as they're said ("five point oh", "Rea"), capitals only on screen. Mark each line with its layout, what the picture shows and the word each move lands on.
4. **Make the voice with word timestamps** (`scripts/vo-words.py`: ElevenLabs `with-timestamps`, the creator's cloned voice, the key from the environment and never printed; it saves the whole reply, so the words can be made again for free, and prints the pace). For a faceless reel it's the final voice; with takes coming, a scratch voice. Then:
   - check what it said before building on it: Fil's captions on it, or a local whisper, word by word against the script (names and numbers above all);
   - too long by a second or two: `scripts/tighten-voice.py` cuts the middle of every long pause and moves the words with them, instead of paying for another take;
   - name every word (`scripts/named-times.py`: `T.zoom`, `T.skill2`, `T.htmlEnd`), and cut everything to those names from here on.
   Ask before any spend over $1.
5. **Build the picture in the source's look**, every scene on `scripts/reel-clock.js` with Look.md's variables in its `:root` and `HTMLReel.scene({ shape })`:
   - its cover first: the hook at its best moment (its whole title landed over its best picture) as the reel's first 0.2 s, then the hook from there (`HTMLReel.scene({ cover: T.payoffEnd })` in a full scene, `scripts/frame-video.mjs --cover 3.6` on a body with a title layer), its title inside the 3:4 crop the grids show;
   - the cursor out of a screen recording before it's framed: a recording of a 3D scene or a canvas usually shows the macOS hand, and `scripts/decursor.py` finds it (the grab and open hands, six sizes) only in the spans the pieces play (`scan src.mp4 track.json --pieces pieces.json`), tiles its finds before and after (`sheet`), and paints it out into `src-clean.mp4` (`clean`), the video frame-video frames from then on (`--video src-clean.mp4`); it needs OpenCV in a venv (`references/source.md`);
   - a demo video framed and cut to words: its pieces (`from`, `to`, and the word each lasts until) into `scripts/frame-video.mjs`, several videos in one body (a post's and the post it quotes), a full-frame card spliced in as a piece, a title layer drawn from t over it (`scripts/render-frames.mjs --alpha`), checked as stills over the body first (`--test … --under body.mp4`);
   - full scenes for the hook, a title card or the tail, rendered with `scripts/render-frames.mjs`; a hook that shows the source's video inside its own frame draws the video's frames as pictures (extracted once at 60 fps, decoded in `setup`, `draw` setting the one for t and awaiting it), so it retimes like the rest;
   - a product the source doesn't show, recorded with DreamCut (`scripts/record-window.mjs`, `scripts/flash-crop.mjs`), the pointer's moves timed to words.
   Everything read stays inside the safe area (y 280–1640 of 1920 on 9:16).
6. **Preview it locally** (`scripts/preview-reel.mjs plan.json`): the picture, the placeholder in each camera layout at the editor's own `set` values, cinematic captions word by word, the voice and the sound effects, at −14 LUFS, with a contact sheet. Judge the layouts with words on them here, where a change costs a minute; an export costs a window and a wait.
7. **Assemble in Fil's video editor over MCP** (`references/fil-editor.md`): the picture as the story; the placeholder over it as overlays in each camera layout (full, the bubble with its shrink, a half), so a take can `replace` it later keeping every crop, place and keyframe; the voice on its own lane; sound effects at volume 0.1–0.2; cinematic captions on the seam or under the picture, under the chin for a full-frame face (a caption range), never on the face; the beats as chapters. Export, download, look at the frames.
8. **Score it to 8/10 with blind judges** (`references/judging.md`): two absolute judges on frames and a contact sheet, the lower score counts, plus a paired judge on before/after. Fix what both name; stop when two rounds come back flat.
9. **The creator records**: put the script in a canvas document as a teleprompter (headings and `[directions]` show but aren't read), add Record on your phone, and hand them the QR code as a picture. Their takes land on the canvas, the voice cleaned. `replace` each placeholder with its take, then retime everything to their words (`references/retime.md`):
   - join the takes (`scripts/join-takes.py`): pauses over ~0.45 s trimmed, 15 ms fades, each join on a layout change;
   - word times from Fil's captions (`look.max_words: 1`, then `get_video` captions `list`, `scripts/fil-words.py`);
   - align scratch and real words into anchors (`scripts/timemap.py`), render the scenes again on them, split and speed the video pieces;
   - lay in the camera: the bubble (`set.corner_radius` in the editor, or `scripts/bubble.mjs`) and the split (`scripts/split-flip.mjs`);
   - captions again from the real voice, chapters, export, and `scripts/verify-export.mjs`.

## Rules, each with the failure it prevents

- **Say only what the source says.** Every number, name and claim comes from Source.md's facts. An invented result in a reel about a real post is the one thing its author can't forgive, and viewers check.
- **Take the look from the source.** Fonts, colours, motifs and motion come from Look.md; the clock's defaults (a serif, a heavy condensed payoff, an orange dot) are one reel's look. A reel in the wrong look reads as an ad for someone else.
- **Cinematic type, at full size.** The source gives the fonts; the reel gives them its scale and rhythm: in the hook, the tail and every title card, the setup line at about 52 px on the 540 stage and the payoff word at 90–110 px, heavy, landing on its word through its mask, ending on the accent; the ask's keyword as large as its word fits across the frame (about 200 px for a short word in a condensed face, less for a long one or a wide face). Titles squeezed into a band over a framed video read as a slideshow; the big type is what stops the scroll.
- **Captions are cinematic too.** A heavy sans at about 78 px (Inter Tight 800, or the source's own heavy face from Fil's list), the ink colour with the spoken word in the accent, a 5 px dark outline, word by word, up to 3 words on one line, on the split's seam or under the picture. Plain small captions undo the type.
- **The first frame is the cover.** Instagram's and TikTok's grids, the feed before a reel plays, and Fil's video edit node all show a reel's first frame unless a cover is set, so a hook that starts mid-animation opens on a half-risen word over an empty frame (all four first drafts did: "This", "Reverse engin…", "One"). Open on the cover instead: the hook's best moment, its whole title landed over its best picture, held for the first 0.2 s, then the hook plays from its start. Keep its title inside the 3:4 crop (y 280–1640 of 1920), readable at 360 px wide, with no caption over it (the first starts after 0.2 s), and save the frame as cover.jpg for the platforms' own cover upload.
- **The creator is in the draft.** A reel with an empty space where the face goes can't be judged; a backlit silhouette in every camera layout, the draft reads as the finished reel, and each take drops in with `replace`.
- **Credit other people's work on screen.** A quoted post, a linked repo, someone's skill: their name and handle where the viewer reads, and in the voice. Presented as the creator's own, it gets called out in the comments.
- **The demo is the picture; change the framing every 2–4 s.** A new piece, a crop on the detail, a title card. One box that never changes reads as a screen recording with captions. A list said fast ("lights, doors, AC, robot") is the exception: one piece per item, on its word, however short.
- **Check what the voice said before building on it.** A cloned voice reads "5.0" as "five", a name as another word, a capitalised word as letters. Read its words back (Fil's captions or whisper) against the script; fixing a word after the scenes are timed to it costs a render.
- **Mind the source's own glitches.** A demo video can hide a dropped frame or a flash between pages. read-source lists its scene cuts (`cuts`), but not a short glitch or scan lines inside a shot (Anatomy's had both, at 15.8 s and from 20.6 s); look at every piece's ends at 0.1 s steps, and through it at 0.25 s, before keeping it.
- **Paint the cursor out of a post's video.** The cursor in a post's screen recording is the first thing blind judges name: in the drafts of two reels made from Meng's posts (the Opus 5.5 ship and the valley boat scene), all four named the macOS hand first, before the type, the layout or the ask. `scripts/decursor.py` found it in 854 and 1,138 frames and painted it out with its soft shadow. Look at its sheet before cleaning. Another white cursor outlined dark (the pointing hand) gets a template cut from a frame of the same recording first (`template`), never from Apple's own cursor files. It doesn't find the arrow (black, outlined white).
- **Cut to words, never to guesses.** Draft 1 was timed by reading speed and every beat landed early or late; draft 2, cut to the scratch voice's word timestamps, landed on all of them. Name every time after its word (`T.zoom`, `T.html`) so the script reads like the voiceover.
- **Draw scenes from t alone.** No CSS animations, transitions, timers or `Math.random` on the stage: a scene that keeps time anywhere else renders differently every run and can't be retimed. reel-clock.css turns animations and transitions off on `#stage`.
- **Retime by anchors, not by stretching.** Stretching a whole scene to a new length moves every beat by a different error. Word anchors (24 in the 8.6 s hook) pin each beat to its word and only the gaps between stretch. Keep the map monotone; add manual pairs where the creator reworded a line ("happens", "jumps", "demos", "fil").
- **Speed changes duration.** A screen piece of 3.853 s at speed 1.471 lasts 2.619 s on the timeline. Split recordings at their events (the scrub, each step jump) and set each piece's speed so its event lands on its word; keep speeds between 0.5 and 2.2 or the motion reads as fast-forward.
- **Join takes on a layout change.** A jump cut in the middle of a full-frame face is visible; the same cut hidden under the bubble's shrink or the split's flip isn't.
- **Captions are one track, placed by stretch.** They sit on the split's seam for the whole reel (`position: "middle"`, `offset: 0`), so give each full-frame camera beat a caption range of its own: `{"op":"captions","ranges":[{"start":6.23,"end":7.33,"position":"bottom","offset":-380}]}` puts a 78 px line's centre at y 1332, under the chin of the drawing at scale 1 (its nose at y 960), and the line goes back to the seam when the beat ends (Fil 0.433.0). Each command replaces every range, so send them all at once, and read them back in `get_video`. Keep the face where a take frames it (`scale: 1`, `y: 0`) rather than reframing it above the seam (scale 1.3, y −290), and keep the beat's captions rather than removing them. Remove the lines under big type that says the same words (the hook, a credit, the ask) (`{"op":"caption","caption":…,"remove":true}`): the big type is already the words, and the shipped reel showed none under its hook.
- **Keep the face out from under the words.** Captions sit mid-frame on the split's seam (y ≈ 960) or under the chin on full camera (a range at the bottom, offset −380: y ≈ 1332), never on the face or a window's controls; the hook and tail keep their titles inside y 280–1640 so the app's buttons and a 3:4 crop don't cut them.
- **The face grows as the ask grows.** No face in the hook, a bubble for the proof, half the frame for the demo, full frame for the offer and the ask. A face too early costs the hook; a bubble for the CTA costs the trust.
- **Sound effects stay under the voice:** 0.1 to 0.2 volume, on real events only (a press, a reveal, a card landing), placed last at absolute times.
- **Overlays in Fil stay overlays.** Add camera placeholders, bubbles and cards with `overlay: true`: they then play over the story, and trimming, replacing or removing them never moves the scenes (Fil 0.424.0; before it, `replace` turned a picture overlay into a story scene, and `trim from` on a video overlay squashed scenes to 0.1 s). Closing a gap still moves everything after it, sound effects included: remove with `close_gap: false`, or move the effects back afterwards.
- **A rounded bubble is one setting.** `set: { corner_radius: 30 }` on a video or picture in Fil draws it in a rounded box with a soft shadow; a square crop with half its width makes a circle. Before 0.424.0 the bubble had to be composited locally.
- **Pictures cover the frame at scale 1.** In Fil's editor a picture's `scale: 1` fills the frame; a card or a bubble PNG needs `fit: "fit"` (then scale 1 fits it whole).
- **Export from a fresh window.** `export_video` renders in whichever Fil window has the canvas open. A window opened before the uploads may claim the job and fail with "This file isn't available": close it, or open the edit in a fresh tab and use Export › Save to canvas, then read the link with `get_video`.
- **Hand over the phone link as a picture.** The link works on the first device that opens it. A link clicked in an agent's browser pane claims it there, with no camera. Send the QR code as an image; never open the link to test it.
- **Settings live in the cloud, on the node.** The teleprompter's script, prompter and follow-my-voice are the recording node's own (`update_node` `script_doc`), the same in every window and on the phone. Never keep a reel's settings in one window's local storage.
- **Renders take minutes, more on a busy machine.** Every frame is a browser screenshot or an ffmpeg pass: at a load average of 350 a 1,017-frame caption layer took 9 minutes. Run them niced (`nice -n 10`), one at a time, in the background, and judge on `--test` stills and contact sheets before rendering a whole film.
- **Verify the export, not the timeline.** Download the MP4, tile frames every 0.5 s, measure loudness (ebur128), check lip sync on a plosive, and compare the voice's high band with the raw take to confirm Studio Sound is in it. Positions read from the docs were wrong twice; the frames weren't.

## Numbers from the three posts (drafts with the placeholder)

| what | value |
| --- | --- |
| length | 29.5–33.9 s, 1080 × 1920, 30 fps, −14.4 to −14.7 LUFS |
| voice | one ElevenLabs take each, about 400 characters; 2.2–2.4 words a second; one tightened from 31.8 s to 29.5 s |
| camera | no face in the hook (3–6 s); full frame 0.9–2.7 s; a bubble 3–7.5 s; half the frame 9–22 s; the top half for the ask, 3.7–4.1 s |
| pieces | 7–19 a reel, speeds 0.26 (a still window) to 2.02, a crop on the detail every few pieces |
| titles | setup 52 px, payoff 100–104 px on the 540 stage; the ask's keyword fitted to 492 px (seven letters: 96–112 px) |
| captions | Inter Tight 78 px, 800, ink and accent from Look.md, 5 px outline, on the seam; 20–29 lines, 3–5 removed under big type or a full-frame face (before caption ranges) |
| sound effects | 4 each, volume 0.10–0.16, on reveals, a card, the keyword |
| cover | the hook's frame at 2.8–3.6 s (its whole title landed), held 0 → 0.2 s; titles at y 900–1300, inside the 3:4 crop |

## Numbers that shipped (the HTML Demo reel)

| what | value |
| --- | --- |
| length | 37.5 s, 1080 × 1920, 30 fps, −14 LUFS |
| sections | Hook 0–5.12 · Twist –8.53 · Proof –12.50 · Demo –18.72 · Benefit –25.24 · Offer –28.97 · Value stack –35.08 · CTA –37.50 |
| pace | about 2.6 words a second; scratch voice 37.8 s, real takes cut to 33.4 s |
| takes | two upright phone takes; pauses over 0.45 s trimmed; 15 ms fades; 0.8 s beat after "it's HTML" |
| stage | 540 × 960 CSS at 2×; safe area y 280–1640 of 1920 |
| titles | Instrument Serif 52 px, then Anton 100 px uppercase with a 0.17 em accent dot; masks padded 0.14 em / 0.2 em |
| bubble | 268 × 375 at x 721, y 1072, 30 px corners, a 2 px edge at 55% white; shrinks from full frame over 0.35 s |
| split | a hard edge at y 960; the camera's middle 1080 × 960, zooming 0.86 → 1 over 0.35 s; flips to the top half over 0.32 s, cubic in-out |
| captions | Inter Tight 78 px, weight 800, white, the spoken word in #efb36c, 5 px dark outline, middle, up to 3 words |
| sound effects | volume 0.1–0.2: soft whoosh on cuts, click on presses, pop on a card, typing under typing, impact on the CTA |
| anchors | 24 in the hook, monotone, 4 manual pairs |
| screen pieces | speeds 1.13–2.07 to land the scrub and the step jumps on their words |
| judges | two blind absolute judges (lower counts) + one paired judge; the hook went 6.5 → 6.0 → 7.3 → 7.0 and stopped flat |

## Verify

- [ ] The first frame is the cover: the whole title over the hook's best picture, inside the 3:4 crop, readable at 360 px wide, no caption on it.
- [ ] Every beat lands on its word in the export (scrub a few at 0.25× with the sound on).
- [ ] Frames every 0.5 s: no title outside y 280–1640 or within 16 px of the sides, no caption on a face or over what the video shows, no bubble over a window's controls, no cursor in a demo piece.
- [ ] Every name, number and handle on screen matches Source.md, and every other person's work is credited.
- [ ] A frame rendered twice at the same t is the same picture.
- [ ] Lip sync holds at the start, middle and end (a plosive: p, b, m).
- [ ] Integrated loudness −14 LUFS ± 1, true peak under −1 dBTP; the voice's high band sits below the raw take's (the clean voice is in).
- [ ] Captions match what was said, word for word, with names spelled right.
- [ ] Chapters name the beats (8 for a promo, 5–7 for a showcase or "found this").

## Files

- `scripts/read-source.mjs`: a tweet, page, YouTube video or file read into its words, media, frames, measured look, Source.md and Look.md.
- `scripts/reel-clock.js`, `scripts/reel-clock.css`: the scene engine: `HTMLReel.scene({ dur, draw, anchors, shape })`, the warp, the stage in four shapes, type as three roles in variables, `fit` for a line of unknown length, `cover` for the first frames, the controls.
- `scripts/frame-video.mjs`: a demo video framed in the reel's shape over a blurred copy, its pieces cut to words, a title layer over it, opening on its cover (`--cover`).
- `scripts/decursor.py`, `scripts/cursors/`: the macOS hand cursor found in a screen recording (templates of the grab and open hands, cut from recordings) and painted out, into `src-clean.mp4`.
- `scripts/render-frames.mjs`: a `__frame` page to MP4 (or a see-through title layer, `--alpha`), frame by frame, warped or not, with the safe-area check.
- `scripts/timemap.py`: scratch and real word times into anchors, the map W, and a scene's local anchors.
- `scripts/vo-words.py`: an ElevenLabs voiceover with word timestamps, its reply saved, its pace printed.
- `scripts/tighten-voice.py`: a voice's long pauses shortened, its words moved with them.
- `scripts/named-times.py`: every word named (T.zoom, T.skill2, T.htmlEnd) for scenes and pieces.
- `scripts/fil-words.py`: word times from Fil's captions list.
- `scripts/join-takes.py`: phone takes joined into one talking track, with its edit list.
- `scripts/record-window.mjs`, `scripts/choreo-example.mjs`, `scripts/flash-crop.mjs`: DreamCut recordings driven by playwright, cropped and trimmed by their flash.
- `scripts/bubble.mjs`, `scripts/split-flip.mjs`: the camera composited locally, as a rounded bubble or a flipping half.
- `scripts/preview-reel.mjs`: a local preview as Fil will lay it out: the picture, the camera layers at the editor's set values, cinematic captions, the voice and sound effects.
- `scripts/verify-export.mjs`: the export's size, loudness, sheet and clean-voice check.
- `references/source.md`: reading a source into Source.md (the words) and Look.md (the look).
- `references/structures.md`: structures (promo, showcase, found this, explainer, before and after) and the layout library, faceless and on camera.
- `references/formula.md`: the promo's 8 sections and 6 camera layouts, and how to study a reference reel.
- `references/fil-editor.md`: assembling in Fil's video editor over MCP, the phone takes, the export.
- `references/retime.md`: joining takes and retiming every part to the real words.
- `references/judging.md`: the rubric, the blind judges and when to stop.
- `demo/index.html`: a hook scene on the clock, played on the scratch voice or retimed to the real take.


----- carried file: demo/PROMPT.md (sha256 ae95f2c72f124347cfde6cc79105ee1ca1a77f2fe9b7091d9db6ccb052982e1d) -----
# HTML Reel prompts

## Minimal prompt

```text
Use $html-reel to make my reel's hook as an HTML scene drawn from t at 540 × 960: time it to a scratch voice's words, retime it to my real take by word anchors (t = W(τ)), and render it frame by frame.
```

## Recreate the demo

Use `$html-reel` to build **HTML Reel**, a page holding one small hook scene: the first lines of the HTML Demo reel, in a phone, played on two clocks. Treat `index.html` as the reference for visuals, timing, responsiveness and accessibility.

### Experience

- The first screen has a kicker naming the stack (**Vanilla JavaScript · HTML/CSS**), the title **HTML Reel**, one paragraph stating the mechanism (every frame is `draw(t)` on the scratch voice's seconds; the real take re-renders it at t = W(τ)) and what fails without it (a scene animated with CSS timelines or timers can't be retimed, and stretching the render judders), then the player, already playing.
- The scene says "This looks like a screen recording. Watch what happens when I zoom in. Still sharp. Because it's not a video, it's HTML." Each serif word (Instrument Serif) rises through its own mask on its word of the voice; the heavy word (Anton, capitals) lands and its orange dot pops; a phrase leaves up through its masks just before the next one starts.
- Above the titles, an app window (Mossa in a design editor: Pages and Layers, the canvas with a hero, the inspector). The camera pushes 4.4× into the inspector on "Watch what happens when I zoom in." and holds while the pointer's "0.12em" is typed ("Still sharp."). It pulls back on "Because", then on "it's HTML" the window turns and lifts into four outlined layers (frame, panels, canvas, hero) with orange tags: `figure.app`, `<h1> MOSSA`, `<aside> Layers`, `<a> Shop now`. A calm dark ground: warm gradients and seven drifting threads of light.
- A switch, **Timed to: Scratch voice | Your take** (8.6 s or 7.77 s), keeps the frame it's on. Under the phone are play/pause, a scrubber and the time. Beside it on wide screens (under it on phones) is a strip of both clocks' words: a line joins each anchored pair ("but" has none), dashes mark the end, and the playhead is one orange line from t to τ.
- Then "How it was made", in five steps.
- `?embed` shows only the switch, the phone and the controls, on a transparent background, fitting a 360 × 760 iframe. `?frame` shows only the stage; `?frame&take` puts the take's clock on `__frame`.
- Under reduced motion, it shows the complete end frame, paused; the scrubber moves it.

### Implementation contract

- Use `scripts/reel-clock.js` and `scripts/reel-clock.css`, unchanged. One `draw(t)` sets every part. `HTMLReel.scene({ dur: 8.6, draw, setup })` runs the voice and `scene({ …, anchors: TAKE })` the take. Keep each one's `__frame`, expose the one the URL asks for, and drive both through one facade passed to `HTMLReel.controls`.
- Store the word times as constants. `VOICE` comes from `vo/full-words.json`. `ANCHORS` comes from `cut/anchors.json` as `[scratch, real, word]`, converted to `[[τ, t]]` local to the scene (the hook opens the cut, so both offsets are 0), with the next word ("I") to place the end. `TAKE_WORDS` comes from `cut/master-words.txt`.
- Derive every beat from a word: the push runs from WATCH − 0.04 to IN + 0.24 (quartic), the pull-back from SHARP + 0.66 to SHARP + 1.41, the tilt from ITS2 − 0.06 to ITS2 + 0.49, the lift from ITS2 + 0.09 to ITS2 + 0.74, and the tags come at ITS2 + 0.14, HTML, HTML + 0.22 and HTML + 0.44.
- Titles use `.reel-serif`, `.reel-heavy`, `.reel-mask` and `.reel-dot`. Measure one heavy size so the widest line fits 470 px, and wrap a serif line over 470 px into two balanced lines. Phrases sit 214 px from the bottom and are marked `data-safe`. Words rise from 120 % over 0.3 s and leave to −120 % over 0.16 s.
- The window is 468 × 300 at (36, 140), built in four planes. The zoom is a 2D translate and scale whose pivot moves to the focus in the first third of the push. Turn on 3D (preserve-3d, perspective 1100 px, translateZ 0/46/92/140) only from the tilt, so the zoom stays a 2D raster and stays sharp. In close, mask the window from 380 to 560 px so nothing reaches the titles.
- The switch maps the frame across: t = W(τ) on the active clock, then τ′ = W⁻¹(t) on the other (the voice's W is the identity and has no inverse). After `pause()`, `seek(time)` so the frame shown is the frame paused on.
- Verify headless: shoot frames every 0.5 s on both clocks, keep `__bounds()` within 140–820, shoot each phrase change at 0.05 s steps, crop the zoom at 2×, check 390 and 340 px widths, and keep the console clean.

### Restrictions

- No video, canvas, WebGL, images or libraries. Load only the two script files and Google Fonts (Instrument Serif, Anton, Geist, Geist Mono).
- Nothing animates by itself: no CSS animations, transitions or timers. Every value comes from t.
- Never re-animate for a take: only the anchors change.

## Remix prompt

```text
Use $html-reel to make the [hook / tail] of my reel about [topic]. Write the lines, make a scratch ElevenLabs voice and take its word times, and animate the scene to them as draw(t) at 540 × 960, with the titles marked data-safe inside the 3:4 safe area. When I send my real takes, transcribe them, match their words to the scratch's, and pass the pairs as anchors so the scene plays at t = W(τ); render it with ?frame at 2×. Shoot it every 0.5 s on both clocks and fix masks, overlaps and safe-area misses before you call it done. Keep the mechanism (one clock, word anchors, a pure draw); change everything else: the words, the app, the palette.
```


[not carried, too large for guide cap: demo/index.html sha256 9c50e60264a53fbdd5b00db0f2839b234ac6b2e7e1414b132c4d4d019baa0167]

----- carried file: references/fil-editor.md (sha256 68d6372efd747e1ad13b1ad9f4560b458ce1c1fb3e9b13e30d2d2eb7c4b0fddd) -----
# Assembling in Fil's video editor over MCP

Fil's video editor (a Video edit node) cuts canvas videos, pictures, sounds, HTML scenes and words into one video. Over MCP: `make_video` makes one, `get_video` reads it, `edit_video` changes it with commands, `export_video` makes the MP4. All free but captions. Install Fil's MCP from fil.design/for-agents.

## The story and what plays over it

- **The story** is the run of scenes on the timeline: videos and pictures meeting end to start, magnetic. Trimming a scene's end moves the ones after it; removing one closes the gap; a scene dropped onto another goes in at the nearest cut.
- **Over the story** (an overlay): a video or picture added with `overlay: true` plays on top where it's put and stays there. Camera placeholders, the bubble, a split's half, cards and folders are all overlays. Trimming, replacing or removing an overlay never moves the scenes. `get_video` marks them `over: true`; `set: { over: true }` turns a scene into one, `false` back.
- Lanes stack in the order things were added: a higher lane draws over the ones under it. Fix the order with `{"op":"lane","lane":"…","above":"…"}`.

## The creator's placeholder in the camera layouts

The placeholder is a 9:16 backlit studio silhouette (in Fil: an image node, Nano Banana editing a photo of the creator or of any model, "a backlit studio silhouette photograph, lit only from behind against a softly glowing warm cream backdrop, the face in shadow with its features faint, head and shoulders looking straight into the lens, the nose at the frame's centre"). The ink drawing it replaced works the same way. Add it over the story with `overlay: true` once per layout, `motion: null`, then `set`:

| layout | set |
| --- | --- |
| full camera | `fit: "fill"`, `scale: 1`, `y: 0`: it covers the frame, the silhouette's nose at y 960, where the captions sit on the seam. Give its time a caption range under the chin instead of moving the face (Captions, below), so a take that replaces it (an upright phone take frames the same at `scale: 1`, `y: 0`) needs no reframing |
| bubble, bottom right (268 × 375) | `fit: "fit"`, `crop: [0.18, 0.12, 0.815, 0.62]`, `scale: 0.248`, `x: 315`, `y: 300`, `corner_radius: 30` |
| the bottom half (split) | `fit: "fit"`, `crop: [0, 0.15, 1, 0.65]`, `scale: 1`, `y: 480` |
| the top half (the ask) | the same, `y: -480` |

Use the one full picture in every layout, cropped by `set`, rather than pictures cut to each layout's shape: a cut bubble or half can't grow back to full frame for a shrink, and a take replaces the full drawing with the same crops. The drawing's face sits a little above the middle, so the halves' crop keeps the head and shoulders.

Before laying it in, preview the whole reel locally (`scripts/preview-reel.mjs`, its plan using these same layouts and set values): a wrong crop or a caption on a face shows in a minute there.

The shrink from full to the bubble: the bubble's settings with keyframes on `scale` (1.27 → 0.248), `x` (0 → 315) and `y` (0 → 300) over 0.35 s, eased; at 1.27 the cropped box covers the frame. The picture under a half is framed for it (frame-video's `"box": "top"`). When the takes come in, `{"op":"replace","clip":…,"node":<take>}` swaps each placeholder for the take and keeps its crop, place, length and keyframes; an upright 1080 × 1920 take frames the same as the drawing.

## The hook over its video

A hook whose big type sits over the demo is made locally: the demo as boxed or full pieces (`frame-video.mjs`) with the type as a see-through layer over them (`render-frames.mjs --alpha`, `--overlay`), one picture. A full-frame `insert` covers the video, so it's for a title card on its own ground, not type over moving footage.

## The cover

A reel's cover is its first frame: the grids, the feed before it plays and the video edit's node on Fil's canvas all show it (the node draws the edit's frame at 0 s until it's exported, then the export's). So the picture opens on its cover: `frame-video.mjs --cover 3.6` holds the hook's best moment (its whole title landed over its best picture) for the first 0.2 s, or `HTMLReel.scene({ cover })` in a full HTML hook. In the edit:

- nothing over it at 0 s but what the cover needs: the camera layouts start after the hook;
- no caption on it: `{"op":"caption","caption":<the first>,"start":0.2}` when the voice starts sooner;
- an existing picture made cover-first: put the new one in with `replace` (it keeps its place, mute and captions), then `remove_node` the old one;
- for the platforms' own cover upload, save the export's first frame (`ffmpeg -i reel.mp4 -frames:v 1 cover.jpg`).

## A faceless reel

The picture is made locally (`frame-video.mjs` with its title layer, plus any full HTML scenes), so the edit is simple:

1. Upload the picture (one MP4: frame-video's body with its titles, opening on its cover) and the voice (`upload_file`, then `add_file` to put them on the canvas), and the documents (`add_document`: Source.md, Look.md, the script).
2. `make_video` from the picture node, shape 9:16, then `add` the voice node at 0 on its own lane with `set: { sound: "voice" }`, and `set` the picture `mute: true`. With the creator in it, lay in the placeholder (above).
3. Sound effects at their absolute times, volume 0.1–0.2.
4. Captions under the framed video. Mute the picture clip first (a soundless video still counts as a sound to transcribe and doubles the price), then `generate` (price first with `max_credits: 0`), then a look from Look.md: `position: "middle"` with an `offset`, which moves the caption's centre down from the frame's middle (y 960 of 1920); one line is 1.28 × its size tall. Under frame-video's default box (its bottom at y 1295): `size: 66, max_lines: 1, offset: 400` puts the line at about y 1320–1400. Up to 3 words, the spoken word in the accent, a font from the source's family.
   - An uploaded voice is transcribed, not aligned to a script: names and numbers come out as heard ("Canberg", "Morludo"). Fix each with `{"op":"caption", …, "text"}`.
   - Splitting, rewording or removing a caption renumbers them: read `get_video` with `captions: "list"` again before the next caption command. A removal also stretches the line before it over the gap ("HTML file." ran on under the next card): set that line's `end` back.
   - Remove the lines under big type that says the same words (the hook, a credit, the ask) (`{"op":"caption","caption":…,"remove":true}`): the type already says them. A full-frame face keeps its lines, under the chin: a caption range for its time (Captions, below). A line on the split's seam may cover the top video's bottom edge; that's fine.
   - For a local preview with the same sounds, Fil's sound effects are at `https://fil.design/video-kit/3/sfx/<id>.mp3` (`click`, `pop-soft`, `toggle`, `ting`…).
5. Chapters for the beats, then export.
6. A re-rendered picture: upload it, `add_file`, `{"op":"replace","clip":…,"node":…}` (the clip keeps its place, its mute and the captions), then `remove_node` the old one.

## Building a draft with the camera

1. `make_video` from the scenes in order (the hook's render, the screen recordings, the tail's render), 9:16.
2. The scratch voice on its own lane (`add` the audio node at 0), `sound: "voice"`.
3. Camera placeholders as overlays: a drawing of the creator at full frame, in the bubble, in the bottom half, each added with `overlay: true` at its time and `dur`. When the takes land, `{"op":"replace","clip":…,"node":…}` swaps each for the real take, keeping its place, length and keyframes.
4. Pictures: `scale: 1` covers the frame. A card, a bubble or a half needs `fit: "fit"`, then scale from there (a 268 px bubble from a 536 × 750 PNG is scale 0.248).
5. A rounded camera bubble (268 × 375 at the bottom right of a 9:16 frame): add the take with `overlay: true`, then `{"op":"set","clip":…,"set":{"fit":"fit","crop":[0.2,0.25,0.8,0.72],"scale":0.248,"x":315,"y":300,"corner_radius":30}}`. The crop cuts the bubble's 5:7 shape around the face (for an upright 1080 × 1920 take; a 16:9 take is `[0.3,0,0.702,1]`); with `fit: "fit"` the cropped box fills the frame's width at scale 1, so 0.248 makes it 268 px wide; `x`/`y` are from the frame's middle in frame pixels. The box gets a soft shadow; a square crop with `corner_radius` half its width is a circle. Keyframes on `x`, `y` and `scale` animate the shrink from full frame.
6. Sound effects from Fil's inserts: `{"op":"add","insert":"whoosh-soft","at":2.09,"set":{"volume":0.14}}` (also `swish`, `ting`, `click`, `pop`, `pop-soft`, `swipe`, `typing`, `impact`). 0.1–0.2 volume, on real events. Add them last, at absolute times.
7. Words: `{"op":"add","text":"…","style":"…"}` over a clip with `over`. Text `position: "t"` plus `y` is offset from the top spot.
8. Chapters, one per section: `{"op":"chapters","chapters":[{"at":0,"name":"Hook"},{"at":4.74,"name":"Twist"},…]}`.

## Captions

- `{"op":"captions","generate":true}` with `max_credits` (0 first, for the price): made from what's said (a Fil voiceover is aligned to its own script; anything else is transcribed).
- For word times: generate with `look: { max_words: 1 }`, then `get_video` with `captions: "list"`: one line per word, `- id · start–end s · “word”`. `scripts/fil-words.py` turns that into a words file. Set `max_words` back to 3 afterwards.
- The cinematic look (the default): Inter Tight 78 px, weight 800, white, the spoken word in the accent (#efb36c in the shipped reel), a 5 px outline in #08080a, position `middle` (on the split's seam, offset 0), animation `words`, up to 3 words and 22 characters on one line. Take the font from the source when Fil's caption list has its heavy face (Geist, Space Grotesk, Archivo, Funnel Display…), never smaller than about 70 px.
- Fix the transcription's slips one by one with `{"op":"caption","caption":…,"text":…}` (names, the product, "fil dot design" → "fil.design").
- Under the chin on full camera: one range per full-frame beat, all in one command (each `ranges` replaces the ones before; `[]` takes them off): `{"op":"captions","ranges":[{"start":6.23,"end":7.33,"position":"bottom","offset":-380},{"start":25.65,"end":27.1,"position":"bottom","offset":-380}]}`. Each range runs from the cut that brings the full frame in to the one that takes it out (the shrink to the bubble's end, the split's flip); a caption showing across a cut moves with it. Bottom puts a 78 px line's centre at 1920 − 144 − 50 − 14 = y 1712, so −380 is y 1332, under the drawing's chin at scale 1. `get_video` lists the ranges after the caption look; they stay on their scenes when the edit is trimmed or cut. One caption alone: `{"op":"caption","caption":…,"position":"bottom","offset":-380}` (`"position":"default"` puts it back). `scripts/preview-reel.mjs` takes the same `ranges` in its plan's `captions`.

## The voice

- Every recording made in Fil is cleaned by default (background noise out, studio sound, even loudness), the original kept. A take recorded before that can be cleaned with `update_node` `clean_now: true` (price first with `max_credits: 0`).
- In the editor, Studio Sound on one clip: select it › Inspector › Studio Sound (⚡2). It's tied to the file, and the export carries it.
- The export is normalised to −14 LUFS by default (`{"op":"settings","loudness":…}`).

## Record on your phone

- The script is a canvas document. `#` headings and `[directions]` show on the phone but aren't read, so the word count it reports should equal the words spoken (99 for the shipped reel).
- No MCP tool makes a camera recording node: on the canvas, + › Record › On your phone. It drops at the view's centre (move it with `update_node`) and opens a dialog with a QR code and a fil.design/r/… link.
- The script, the prompter and Follow my voice live on the node (`update_node` `script_doc` or `script_text`), the same in every window and on the phone. Pick the document before you hand over the link.
- The link works on the first device that opens it, for 2 hours after the last take. A link pasted in chat opens in the agent's browser pane when clicked and is claimed there. Send the QR code as an image to scan; never open the link to test it. Reopen it from the node's Show the code.
- Follow my voice costs ⚡1 per 1.5 minutes: leave it to the creator.
- Each take lands as its own node (Take 2, Take 3…).

## Exporting

- `export_video` renders in whichever Fil window has the canvas open, and lands the MP4 on the node.
- A window opened before the uploads may claim the job and fail with "This file isn't available" (it doesn't have the new files). Close it, or open the edit in a fresh tab and use Export › Save to canvas, then read the link with `get_video`.
- Download the MP4 and check it (`scripts/verify-export.mjs`): frames every 0.5 s, loudness, lip sync.

## Traps that cost exports

- Pictures added as overlays used to get a slow push (`motion: "in"`): overlays now come in still; a picture in the story still gets one, so set `motion: null` on any picture that must hold still.
- Closing a gap (`remove` with the default `close_gap`) moves everything after the gap, sound effects too. Remove with `close_gap: false`, or move the effects to their absolute times afterwards.
- `replace` keeps a clip's length: a take shorter than its placeholder shortens it, and the scenes after it move up when it's in the story.
- Guessed positions from the docs were wrong twice. Read `get_video` after each command, and look at a downloaded frame before calling a layout done.


----- carried file: references/formula.md (sha256 2ac55d7cbe017bd56f928033ac5ee912cfc6748e71f19473860d2ae57deaa628) -----
# The promo: 8 sections, 6 camera layouts

One structure among those in `structures.md`: the promo, for selling something you made with you on camera, studied from one reference reel. A reel that sells is a short story with one arc: attention, interest, desire, action. The 8 sections below are that arc in the order a viewer needs it, and each picks the camera layout that suits its job. The numbers are from the reference reel (24.7 s) and from the reel this skill was extracted from (33.7 s).

## Study a reference reel first

Pick one reel in the format you want, from a creator whose reels perform (comments are the signal: the reference had more comments than likes, because its ask was a comment).

1. **Frames.** Every 0.1–0.5 s from the best stream you can get, at full size: `ffmpeg -i reel.mp4 -vf fps=4 f/%04d.jpg`, or playwright screenshots of the playing post. Tile them into one sheet (`-vf fps=2,scale=216:-1,tile=9x6`) to see the whole reel at once.
2. **Captions.** Read them off the frames (OCR, or by eye): their words, how many at a time, their look and where they sit on each layout.
3. **Layouts.** Write down each stretch with its layout, times and measurements on a 1080 × 1920 frame: the bubble's box and corners, the split's line, where captions sit. Note the transitions between layouts and when they happen.
4. **One doc per section**: what happens, what's on screen, the section's job, and a prompt that remakes it for any topic. Then one doc that says what the video is by the end (a lead magnet, a soft sell) and a master prompt for the whole format.

Never reuse the reference's footage, words or brand. It gives the structure, the timing and the layouts; everything in your reel is yours.

## The 8 sections

| # | section | job | layout | reference | shipped |
| --- | --- | --- | --- | --- | --- |
| 01 | Hook | stop the scroll with a visual surprise in the first second; ask the viewer to look, then pay it off inside 3 s | full visual | 0–4.9 s | 0–4.74 s |
| 02 | Twist | break the assumption the hook set up: "it's not X, it's Y" | full visual | 4.9–7.9 | 4.74–7.77 |
| 03 | Proof | show where it comes from, the face vouching for it | full camera for half a second, then the bubble | 7.9–12.0 | 7.77–11.70 |
| 04 | Demo | how it works, the product and the person equal | 50/50 split | 12.0–15.0 | 11.70–16.33 |
| 05 | Benefit | what it does for the viewer, in their words | split, the two halves tied together once | 15.0–17.8 | 16.33–22.04 |
| 06 | Offer | the thing itself, named | camera grows, a graphic floats over it | 17.8–20.3 | 22.04–25.65 |
| 07 | Value stack | what comes with it: a card of three numbers | camera + a card | 20.3–22.8 | 25.65–31.06 |
| 08 | CTA | one word to comment for the link | camera + big type | 22.8–24.7 | 31.06–33.70 |

Shares of the reference: attention (hook + twist) 32%, interest (proof + demo) 28%, desire (benefit) 11%, action (offer + stack + CTA) 28%. No outro: the loop restarts on the hook.

The rule underneath: **the face gets bigger as the ask gets bigger.** No face → bubble → half → full frame.

The CTA's comment-to-DM gate works because an automation answers it: in Fil, an Instagram automation replies to a comment with a DM carrying the link.

## The 6 layouts

On 1080 × 1920:

1. **Full visual.** No camera: the hook's scene full bleed. Captions in the lower third (about 74% down) on a full visual.
2. **Full camera.** The talking head fills the frame; captions at chest height. Shown once, briefly, before it shrinks.
3. **Screen + bubble.** A screen recording (and B-roll) behind, the camera in a rounded bubble on the right of the bottom half: 268 × 375 (about 5:7) at x 721–989, y 1141–1515 in the reference (y 1072 in the shipped reel, to clear its window), ~30 px corners, 91 px from the right edge.
4. **50/50 split.** A hard edge at y 960: the product on top, the camera's middle (cropped to 1080 × 960) below. Captions on the seam. The shipped reel flips it once (camera to the top, the card below) for the offer.
5. **Camera + card.** In the reference, the face full frame with a dark gradient over its top ~40% and a card on it (the product's name, its address, three numbers), or a small icon (a folder, a SKILL tag) floating in the top third. The shipped reel flips its split instead: the camera in the top half, the card drawn in HTML in the bottom half, captions on the seam.
6. **CTA type.** Big kinetic type in the top third ("comment DEMO"), the face below, the keyword landing heavy.

## Transitions that worked

- **Full camera → bubble:** the camera scales down into the bubble over 0.35 s as the screen comes in behind it (eased, cubic in-out, its corners growing 0 → 30 px).
- **Bubble → split:** the top changes first, then the camera grows to fill the bottom half.
- **Split → full camera:** the camera grows to full frame; the top graphic stays on top of it.
- **Split flip:** the bottom-half camera slides to the top half over 0.32 s on the line that starts the offer.

## The script

- 25–35 s, about 2.6 words a second. One line per beat; the hook's first line in the first second.
- In the creator's own voice: lift phrases from their posts, keep their rhythm, read it aloud once. A line that sounds like an advert ("revolutionary", "game-changer") is cut.
- Each line marked with its layout, what the screen shows during it, and the word an event lands on (the scrub on "scrubs", the shrink on "any size").
- The hook asks the viewer to do something ("watch what happens when I zoom in") and pays it off before 5 s. The twist is one sentence. The ask is one word.

The shipped script, 8 sections:

- Hook: "This looks like a screen recording. Watch what happens when I zoom in. Still sharp."
- Twist: "Because it's not a video, it's HTML."
- Proof: "I made a skill that turns your app into a demo like this."
- Demo: "Every frame comes from one clock, so it loops, scrubs, and jumps to any step."
- Benefit: "So the demo on your site stays sharp at any size. No MP4 to export."
- Offer: "I open-sourced it as a skill called HTML Demo."
- Value stack: "It runs the demos on fil.design. You still need real screenshots of your app, though."
- CTA: "Comment demo and I'll send you the link."

## A section doc

```markdown
# 01 · Hook — the reveal

**0:00–0:04.9 · HOOK (attention) · Layout 1: full visual, no camera**

## What happens
- …

## On screen
- …

## The job of this section
…

## Prompt
> Open on a full-screen [STRIKING VISUAL], 9:16 … **0–1 s:** … **1–3 s:** … **3–5 s:** …
```


----- carried file: references/judging.md (sha256 b06d43a80864453f4c5792efd55cd0abba6c4fff462c7a9ee4f365a15619f4e6) -----
# Scoring to 8/10 with blind judges

A reel is judged in a second, on a phone, with the sound off half the time. Judges see what a viewer sees: frames and a contact sheet, never the code or the plan.

## The bar

8 out of 10, set against reels the creator admires (for the shipped reel: "like the fil.design splash screen animations"). Say the bar before the first round and keep it.

## The rubric

Five criteria, each 0–2, for a section or the whole reel:

| criterion | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Background and atmosphere | flat or noisy | pleasant | a world, lit, that serves the subject |
| Camera, zoom and sharpness | soft, jumpy or empty frames | steady | moves with intent, crisp at every zoom |
| The reveal (the section's job) | missed | readable | lands on its word and surprises |
| Typography and titles | collides, cut by masks, outside the safe area | clean | cinematic: the serif sets up, the heavy word lands |
| Polish | visible glitches | minor nits | nothing to fix |

## A round

1. Render the section; take 12 frames at its key moments and a sheet every 0.25 s (`-vf fps=4,scale=216:-1,tile=…`).
2. Two absolute judges, blind (each a fresh agent given only the frames, the sheet, the bar and the rubric; no history, no names), each scoring 0–10 with a line per criterion and "what would make it a 9". **The lower score counts.**
3. A paired judge: two versions shown as X and Y in a random order (the key kept in a file the judge never sees), "which is better at each moment, and by how much". It catches a change that the absolute scores can't resolve.
4. Fix what both absolute judges name, structure before polish. Ignore what only a stills artefact causes (a word mid-mask in a still is fine in motion).

## When to stop

When the bar is met, or when the absolute scores come back flat for two rounds (within 0.5). Then say what's still short, as the judges named it, rather than polishing forever.

## The shipped scorecard (the hook, 0–8.6 s)

| round | judge A | judge B | kept | paired |
| --- | --- | --- | --- | --- |
| r1 | 7.0 | 6.5 | 6.5 | |
| r2 | 7.1 | 6.0 | 6.0 | |
| r3 | 7.5 | 7.3 | 7.3 | r3 beat r2 7–4–1 |
| r4 | 7.5 | 7.0 | 7.0 | r4 beat r3 7–3–2 |

Stopped after r4, flat at 7–7.5 for two rounds, short of 8. Still short, named by both judges: the zoom didn't fill the frame (a slab of background showed at one edge), the reveal's window was small with its tag chips about 11 px at phone width, and one serif line sat on the window's tab bar for a tenth of a second.


----- carried file: references/retime.md (sha256 dab127acee9aaa6cb13d458e34fb5483ae7daecdab2b53b22c66d08edfce406b) -----
# Retiming everything to the real takes

The draft is cut to the scratch voice. The creator's takes say the same words at their own pace: about 10% faster in the shipped reel (37.8 s of scratch voice became 33.4 s of takes). This is how every part follows them.

## 1. Join the takes into one talking track

`scripts/join-takes.py` joins segments of the takes on one clock, a video and a voice:

- Find the pauses worth trimming: `--gaps take1.words.json --longer 0.45` lists every gap over 0.45 s.
- Choose segments (take, in, out) so each line is said once, cleanly; trim the pauses; keep breaths shorter than 0.45 s, they sound natural.
- 15 ms fades on every cut's sound, so no join clicks.
- A held beat after the hook's reveal (`pad:0.8`): the camera is hidden under the hook there, so the beat costs nothing on screen and lets the reveal land.
- Put each join where the layout changes (the bubble's shrink, the split's flip): a cut in a full-frame face shows; a cut under a layout change doesn't.

It writes `edl.json`: each segment's place on the new clock.

## 2. Word times from Fil's captions

Upload the joined voice, add it to the edit, then:

1. `edit_video` `{"op":"captions","generate":true,"look":{"max_words":1}}` (about ⚡1 for 30 s), with `max_credits` (price first with 0).
2. `get_video` with `captions: "list"`, saved to a file.
3. `python3 scripts/fil-words.py captions.txt --out real.words.json`.

The scratch voice's words come from ElevenLabs' character alignment (`scripts/vo-words.py` writes them).

## 3. Anchors: the map W

```bash
python3 scripts/timemap.py --scratch scratch.words.json --real real.words.json \
  --alias open-sourced=open --pair happens:2.65=2.44 --pair jumps:17.67=15.02 --out anchors.json
```

- difflib's SequenceMatcher on normalised words (lowercase, letters and digits) pairs each word said in both; manual `--pair`s add words said differently (a reworded line, a name the transcription missed).
- The map keeps only pairs that move forward in both clocks, so it's monotone.
- `anchors.json` holds `[[real, scratch, word], …]`: τ first, t second, ready for `HTMLReel.scene({ anchors })`.
- `--scene 0:8.6` prints one scene's local anchors (both clocks from its own start) and how long it now lasts; `--at 2.3,4.5` prints where scratch moments land.
- Read its coverage line: the longest stretch without an anchor is where a beat can still drift.

## 4. Render the scenes again

- A scene on reel-clock.js: put its local anchors in `HTMLReel.scene({ anchors })`, render with `node scripts/render-frames.mjs hook.html --out hook.mp4`. It now lasts the real take's length (`__dur`).
- A scene with its own `__frame(t)` on scratch time: `--anchors hook.anchors.json` makes the renderer call `__frame(W(τ))` instead.
- Check the contact sheet against the takes: each title should rise on its word.

## 5. Screen clips: split and speed

A recording can't be re-rendered, so it's cut at its events and each piece is played at its own speed:

1. List the events in the recording (the scrub starts, the step jumps, the resize) and the words they land on.
2. For each piece between events: speed = source span / (W⁻¹ span on the real clock).
3. In Fil: `{"op":"split","clip":…,"at":…}` at each event, then `{"op":"set","clip":…,"set":{"speed":1.47}}` per piece. Speed changes the piece's length on the timeline, so split first, then speed, left to right.
4. Locally: `trim` + `setpts=(PTS-STARTPTS)/speed` per piece, then concat (see `scripts/split-flip.mjs`).

Keep speeds between 0.5 and 2.2 (the shipped pieces ran 1.13–2.07); outside that the motion reads as slow motion or fast-forward.

## 6. The camera layouts

In Fil's editor (since 0.424.0): the take as an overlay over the story (`overlay: true`), `crop` to the face's box, `corner_radius: 30` for the bubble, keyframes on `scale`, `x`, `y` for the shrink and the flip.

Locally, when a layout needs more than that (a zoom inside the half, a corner radius that grows during the shrink):

- `scripts/bubble.mjs`: the full-frame camera shrinks into the rounded bubble (268 × 375 at x 721, y 1072, 30 px corners, a 2 px edge at 55% white) over 0.35 s, eased cubic in-out, drawn per frame with OffscreenCanvas.
- `scripts/split-flip.mjs`: the camera's middle (1080 × 960) in the bottom half, zooming 0.86 → 1 over its first 0.35 s, then sliding to the top half over 0.32 s, cubic in-out, on the offer's first word.

Composite a section locally into one scene when it stacks several of these; keep the voice as its own clip in the edit so the captions and the loudness stay Fil's.

## 7. Finish

- Captions again from the real voice; fix the slips by hand.
- Chapters at the sections' new times (W⁻¹ of the scratch ones, then checked on the words).
- Sound effects moved to their events' new times.
- Export, then `node scripts/verify-export.mjs export.mp4 --raw voice.wav`: −14 LUFS ± 1, frames every 0.5 s, lip sync on a plosive at the start, middle and end, and the high band of the voice below the raw take's (the shipped export's hiss sat 10 dB under the raw voice).


----- carried file: references/source.md (sha256 75f2bd3ea1c5b27c989b7a813d3abd6244441c6e9f5ae405441a803e611e7227) -----
# Reading the source

A reel made from something says what that thing says and looks like it. The source is a tweet (an X post), a landing page, a YouTube video or a video file. `scripts/read-source.mjs` reads it into one folder; you finish two documents from it, `Source.md` (the words) and `Look.md` (the look), and the reel is made from those two and nothing else.

```bash
node scripts/read-source.mjs https://x.com/<handle>/status/<id> --out source --follow
node scripts/read-source.mjs https://example.com --out source
node scripts/read-source.mjs https://youtu.be/<id> --out source      # needs yt-dlp
node scripts/read-source.mjs demo.mp4 --out source
```

It writes `source.json`, `media/` (the post's videos and pictures, the authors' avatars, the YouTube video, the page's screenshots), `frames/` (contact sheets of each video, a frame every 2 s or every `--every` seconds, and up to 12 key frames at its scene changes) and drafts of `Source.md` and `Look.md` with what it measured. Each video's `cuts` lists every scene change's time: where it changes page, and where a glitch may hide. To choose pieces, read it again with `--every 0.5`, or pull frames at the moments you're deciding on (`ffmpeg -ss 12.3 -i video.mp4 -frames:v 1 f.jpg`).

## What each kind gives

| source | the words | the pictures | the look |
| --- | --- | --- | --- |
| tweet | its text, word for word; the quoted post's text; the linked pages' headings and copy (`--follow`) | its videos and pictures, the quoted post's | the video's frames (palette measured, fonts by eye); a linked landing page's styles |
| landing page | title, description, headings, copy, buttons | screenshots a screen at a time, desktop and phone | measured: fonts, sizes, weights, case and tracking of headlines, text, buttons and labels; colours; radii; `:root` CSS variables; palette by area |
| YouTube video | title, description, chapters, its captions as timed text | the video (720p) | the frames; the thumbnail's type |
| video file | none until it's transcribed (Fil's captions, or whisper) | itself | its frames |

Tweets are read through the public fxtwitter API (no sign-in). YouTube needs `yt-dlp` (`brew install yt-dlp`); without it, bring the video into Fil through Fil for Mac and read the file. Pages are read with playwright, signed out, as anyone sees them.

## Source.md: the words

- **Word for word.** Copy the source's own sentences. The script may shorten and reorder them, never change a claim.
- **Facts it may use.** List every number, name, price and claim the reel may say, each as the source says it ("$0.15 per 1M input tokens"). Nothing else gets said: no invented results, ratings or users.
- **The one idea.** What someone should leave believing, in the creator's words.
- **The hook.** The most surprising true thing in the source, sayable in the first second. Often it's in the post's first line or its video's best moment, not its headline.
- **Other people's work.** A quoted post, a linked repo, a tool someone else made: name them on screen and in the voice ("Ryan's Anatomy skill"), show their handle, never present it as the creator's own.
- **The ask.** Comment a word for the link, follow, the link in bio, or none.

## Look.md: the look

Fill each line from what was measured, then look at the frames and screens before you trust it.

- **Shape.** 9:16 for Reels, TikTok and Shorts; 4:5 or 1:1 for a feed; 16:9 for YouTube. The scenes take it as `HTMLReel.scene({ shape })`.
- **Mode, ground, ink, accent.** From the palette: the ground is the most common colour, the ink the most common far from it, the accent one vivid colour the source really uses for emphasis (a button, a highlight, a key). A measured accent can come out dull when the vivid parts are small: pick it from the frames by eye, then sample it exactly (`ffmpeg -ss 12.3 -i video.mp4 -frames:v 1 -vf crop=40:40:x:y,scale=1:1 -f rawvideo -pix_fmt rgb24 - | xxd -p`).
- **Frame.** The box's corners and backdrop for a framed demo: square and flat on the source's ground for a technical source, rounded over a blurred copy for an app. They go to frame-video as `--radius` and `--backdrop`.
- **Type, as three roles.**
  - Setup: the line that sets up. On a page, its headline or subhead face; in a video, the closest Google font to what it shows.
  - Payoff: the word that lands. Heavier, bigger, or the source's display face.
  - Labels: tags, figures, numbers, small words around a picture. Often the source's mono or small caps.
  Set them as `--reel-setup-font`, `--reel-setup-size`, `--reel-setup-weight`, `--reel-setup-case`, `--reel-setup-track`, the same for `payoff` and `label`, and `--reel-bg`, `--reel-ink`, `--reel-accent`, in the scene's own `:root` after `reel-clock.css`. A page's `font-family` that isn't on Google Fonts gets its closest one there.
- **Background.** What's behind the titles: the source's own ground, its texture or light, a blurred and dimmed frame of its video.
- **Motifs.** Shapes, frames, cards, cursors, rules, figure numbers the source uses: the scenes reuse them, so the reel feels like the source's own.
- **Motion.** How things arrive in the source: snappy and mechanical, soft and slow, springy. The scenes move the same way.

The defaults in `reel-clock.css` (a cinematic serif, a heavy condensed payoff, an orange dot) are one reel's look. Use them only when the source has no look of its own.

## A cursor in the video

A screen recording of a 3D scene, a map or a canvas shows the macOS hand cursor wherever it was dragged, and blind judges name it before anything else: in two reels made from posts of 3D scenes, all four did. Paint it out before framing the pieces. `scripts/decursor.py` needs OpenCV and numpy, which the Mac doesn't have, so make a venv once:

```bash
python3 -m venv ~/.venvs/decursor
~/.venvs/decursor/bin/pip install opencv-python-headless numpy
```

Then, with the pieces chosen (frame-video's `pieces.json`), scan only what the reel plays, look, and clean:

```bash
PY=~/.venvs/decursor/bin/python
$PY scripts/decursor.py scan src.mp4 track.json --pieces pieces.json   # or seconds: 1.5 3.1 13.4 14.8 …
$PY scripts/decursor.py sheet src.mp4 track.json --out decursor-sheet.jpg
$PY scripts/decursor.py clean src.mp4 track.json --out src-clean.mp4
```

and frame `src-clean.mp4` from then on (`frame-video.mjs --video src-clean.mp4`, or each piece's `"video"`).

- **How it finds it.** Templates of the grab hand and the open hand (`scripts/cursors/`, cut from real recordings), each at six sizes from 0.8 to 1.4, because recordings zoom. A place counts by how it looks: q = the smaller of the share of the hand's fill brighter than 190 and the share of its outline ring darker than 75, sure at 0.55 if the place also looks like the hand's picture (zero-mean correlation inside its mask, 0.5 or more; 1,679 of 1,680 real finds did). It searches near the last find at full size first, then the whole frame at a quarter size, at about 25 frames a second on a 1920 × 1440 recording.
- **Fast moves.** A cursor moving fast blurs and stops matching. Gaps of up to 16 frames (at 30 fps) between two sure finds less than 700 px apart are filled in between them and painted wider; frames between two spans that weren't scanned are never filled. Where a span starts or ends mid-move there's no sure find on the far side, so each run of sure finds is also followed out through the frames next to it found at 0.5 or more, each within 300 px of the last, painted wider too.
- **Things that look like a hand.** A paper lantern in the valley video, cream with a dark edge, passed as a sure find for a frame while the cursor changed from the grab to the open hand (q 0.57; its correlation was 0.43 with the open hand, but 0.61 with the grab hand at 1.4). A cursor doesn't jump 700 px and straight back, so a run of up to 5 sure finds that lands at least 300 px off the path between the sure finds either side of it is dropped, and that gap is filled along the path. A thing that looks like a hand and stays there with no cursor near isn't caught: that's what the sheet is for.
- **The paint.** OpenCV's Telea inpaint over the hand grown about 10 px past its outline, which takes its soft shadow too. It reads and writes through ffmpeg with exact rounding, so the colours come back as they went in, at the source's frame rate, with its sound.
- **Look at the sheet.** About 30 finds through the video and 12 of the filled or followed ones (marked `*`), each before and after: a wrong find shows as a smear where no hand was, a hand left half painted as an edge of its outline. A hand it missed shows in frame-video's contact sheet of the body.
- **Another size or cursor.** `--scale` sizes the search for a recording whose cursor is bigger or smaller than the templates' (the grab hand is about 60 px wide in them, outline and all): measure one hand in a frame and divide, and `test` a frame to check (a 1280-wide copy of the 1920-wide recordings they came from takes 0.667). A cursor it doesn't know, white with a dark outline (the pointing hand), gets a template cut from a frame of the same recording, a few px past its outline: `decursor.py template frame.png x y w h point`. Never ship Apple's own cursor files. The arrow (black with a white outline) isn't one it finds.

## The three posts this was tested on

- **MiniMax M3.1 Flash landing pages** (a 51 s 4:3 screen recording of six sites): six looks in one video, so the reel's look comes from the creator's favourite one (the exploded-keyboard pages), and each site gets its moment.
- **Reverse-engineer your home into a Mac app** (70 s, a warm tan isometric house with frosted-glass control cards, quoting @icanberk): warm ground, glass cards, a clean sans; the quoted creator credited.
- **Anatomy for visual explainers** (21 s, technical isometric wireframes with mono labels, quoting @wheresryan22): near-black ground, mono labels as figure captions ("Fig 1"), a thin-rule motif.


----- carried file: references/structures.md (sha256 a3098125f68b6ba5253e393805a43b05c8162c75bc0a7861c137cd668f8e0dc2) -----
# Structures and layouts

A reel's structure is chosen for its source and its ask; its layouts for what it has to show. Both are libraries: pick, combine, cut. The 8-section promo in `formula.md` is one structure among these, studied from one reference reel.

## Structures

Lengths are at about 2.6 words a second. Every one opens on its hook in the first second and has no outro: the loop restarts on the hook.

| structure | when | beats | length |
| --- | --- | --- | --- |
| **Promo** (formula.md) | selling something you made, with you on camera | hook · twist · proof · demo · benefit · offer · value stack · CTA | 25–35 s |
| **Showcase** | "I made these": several results from one process | hook (the best result) · what it is and the one number that surprises (a price, a time) · the results, each named, on its word (a line that lists three makes a montage of 1–1.5 s pieces) · how (the process in one line) · CTA | 20–35 s |
| **Found this** | someone else's tool, skill or post | hook (what it does, shown) · who made it (their name and handle on screen) · 2–3 things it does, shown · how to get it · CTA | 15–30 s |
| **Explainer** | how something works | the question · the familiar picture · what changes it · how it works, step by step · what it means for you | 30–60 s |
| **Before / after** | a change you can see | after first (the hook) · before · the one move between them · after again, longer | 15–25 s |

Write the beats in Source.md's words: the hook is its most surprising true thing, the middle is its facts, the ask is the one it makes. A beat with nothing true to say is cut, not padded.

- **Titles add, captions repeat.** The captions already say the line; the titles give what the ear can't: the names (Quayside, Singapore after dark, Tidelight), the numbers ($0.15 per 1M tokens), the handle being credited. A title that quotes the voice word for word doubles the captions.
- **A line that names nothing on screen** (a price, a feeling) shows what it's about: the price on the model picker, the feeling on the result's best moment. Footage the words never name stays out, however good.

## Layouts

On a 1080 × 1920 frame unless the shape says otherwise. Faceless layouts need no camera; camera layouts need the creator's takes (or placeholders until they're in).

### Faceless

1. **Framed demo.** The source's landscape or 4:3 video in a box (about 984 px wide, its top at y 560 of 1920) over a blurred, dimmed copy of itself or the source's flat ground, with the corners and backdrop Look.md gives (square and flat for a technical source, rounded and soft for an app); titles in the band above the box (y 280–540) at full size when they carry the beat (a 52 px setup line and a payoff fitted to the width, on the 540 stage), labels and figures smaller; captions under it. A band of small titles over a box reads as a slideshow: when the beat needs bigger type, give it a title card or a full-frame scene. `scripts/frame-video.mjs`, its pieces cut to words; every crop at the box's shape (on a 4:3 source, width share = height share; a 4:3 crop of a 16:9 video, width share = 0.75 × height share).
2. **Close on a detail.** The same box showing part of the video (`crop` in a piece), a zoom on the button, the number, the face of the thing. One per reel or two; it's the reel's camera.
3. **Full bleed.** A frame of the video, or a picture, filling the frame, slowly pushing in; titles over a dark gradient. For the hook's strongest picture.
4. **Page scroll.** A landing page's screenshots (read-source's `media/`) as one tall strip panning down in the box, or a page recorded with `scripts/record-window.mjs`.
5. **Post card.** The post itself drawn in HTML (avatar, name, handle, its words, its reach: read-source saves the avatars), for "found this" and for crediting a quote. Never a screenshot of someone else's UI pretending to be live. Rendered on its own, it goes into the body as a full-frame piece (frame-video's `insert`).
6. **Title card.** The ground of the look, one line set large in the payoff type. For the twist and the CTA.

### With the camera

7. **Full camera.** The talking head fills the frame as the take frames it (the silhouette at scale 1, y 0 in Fil), the captions under its chin for that beat: a caption range at the bottom, offset −380 (fil-editor.md, Captions), back on the seam when the split returns.
8. **Screen + bubble.** The screen in the top half (frame-video's `"box": "top"`), the camera in a rounded bubble (268 × 375, 30 px corners) at the bottom right, captions on the seam, and the space left of the bubble for a card, the post being credited or a label block. A centred box would sit under the captions.
9. **50/50 split.** The screen on top, the camera's middle below, a hard edge at y 960, captions on the seam; flipped for the ask. A half is 1080 × 960 (9:8): a crop at its shape is w = 0.844 × h of a 4:3 source and 0.633 × h of a 16:9 one, so a wide video loses its sides: choose each piece's crop for what it shows.
10. **Camera + card.** The camera in the top half, a card drawn in HTML below.
11. **CTA type.** The camera, the keyword in big type over its top third.

### Each structure's layouts, with the creator

| beat | promo | showcase | found this |
| --- | --- | --- | --- |
| hook | full visual, big type | full visual, big type | full visual, big type |
| what it is | full camera → bubble | bubble over the demo | full camera → bubble |
| the middle | 50/50 split | split, then framed demo for a montage | split; the maker's post card full frame |
| the ask | camera + card, CTA type | camera + CTA type | camera + CTA type |

The camera is the creator's placeholder, a backlit studio silhouette, until their takes are in.

### Choosing

- Every structure opens on its cover, the hook's best moment held for the first 0.2 s: its whole title over its best picture, inside the 3:4 crop the grids show (y 280–1640 of 1920). It's the first frame, so it's what the grid, the feed and Fil's canvas show.
- The face, when there is one, gets bigger as the ask gets bigger: none in the hook, a bubble for the proof, half for the demo, full for the ask. A default, not a law: a reel about a face starts on it.
- Faceless reels change layout or framing every 2–4 s: a new piece, a crop, a title card. A box that never changes reads as a screen recording with captions.
- Titles and captions never cover what the picture is showing: above and below the box, or over a gradient.
- When a post shows the creator's result and someone else's tool, lead with the result (it's the hook), credit the tool's maker right after, then show the tool.
- Glass cards in a see-through title layer can't blur the video under them: give them an opaque fill, or draw the card into a full-frame piece.


----- carried file: scripts/bubble.mjs (sha256 92dd5718c95461316d9c3c3769a9b2b73e684e0dba7d7391f36cd8398f6f6887) -----
#!/usr/bin/env node
// The camera shrinking into a bubble: the speaker full frame over a
// background clip, then, between the --shrink times, eased (cubic in-out)
// into a rounded box (--box) with a thin light edge, where it stays while
// the background plays. In the box the camera is cropped around --focus
// (its centre and width in the camera frame, by the end of the shrink), so
// the face stays framed as the box narrows.
//
// Usage:
//   bubble.mjs --bg bg.mp4 --cam cam.mp4 --out out.mp4 --shrink 8.30:8.65 [--cam-from S]
//              [--box 721,1072.5,268,375] [--radius 30] [--edge 0.55] [--focus 540,861.5,760]
//              [--dur S] [--fps 30] [--size 1080x1920] [--chrome PATH] [--keep]
//
// Times are seconds of the output, which starts at the background's first
// frame; --cam-from is where in the camera clip the output starts. The box
// is x,y,width,height in output pixels; --edge is the edge's opacity when
// the box is done. --dur defaults to the background's length. Frames are
// pulled with ffmpeg into a temporary folder (--keep keeps it), drawn on an
// OffscreenCanvas in headless Chrome, and encoded with libx264 -crf 16,
// yuv420p, +faststart, with no sound (the edit carries the voice), plus a
// contact sheet (<out>-sheet.jpg, six frames a second). Needs playwright
// (or playwright-core) and ffmpeg; Chrome from --chrome, CHROME_PATH, or
// playwright's own.
import { execFileSync } from 'node:child_process';
import { createRequire } from 'node:module';
import { parseArgs } from 'node:util';
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { pathToFileURL } from 'node:url';

// The header above, for --help.
const USAGE = (() => { const l = fs.readFileSync(new URL(import.meta.url), 'utf8').split('\n'); let i = 1, u = []; while (l[i].startsWith('//')) u.push(l[i++].slice(3)); return u.join('\n'); })();
const { values: o } = parseArgs({
  options: {
    bg: { type: 'string' }, cam: { type: 'string' }, out: { type: 'string' }, shrink: { type: 'string' }, 'cam-from': { type: 'string', default: '0' },
    box: { type: 'string', default: '721,1072.5,268,375' }, radius: { type: 'string', default: '30' }, edge: { type: 'string', default: '0.55' },
    focus: { type: 'string', default: '540,861.5,760' }, dur: { type: 'string' }, fps: { type: 'string', default: '30' },
    size: { type: 'string', default: '1080x1920' }, chrome: { type: 'string' }, keep: { type: 'boolean' }, help: { type: 'boolean', short: 'h' },
  },
});
if (o.help || !o.bg || !o.cam || !o.out || !o.shrink) { console.log(USAGE); process.exit(o.help ? 0 : 1); }
async function chromium() {
  for (const n of ['playwright', 'playwright-core']) try { const m = await import(n); return m.chromium || m.default.chromium; } catch {}
  const req = createRequire(path.join(process.cwd(), 'x.js'));
  for (const n of ['playwright', 'playwright-core']) try { const m = await import(pathToFileURL(req.resolve(n)).href); return m.chromium || m.default.chromium; } catch {}
  throw new Error('playwright not found: npm i playwright-core here or beside this script');
}

const [W, H] = o.size.toLowerCase().split('x').map(Number), fps = +o.fps;
const [S0, S1] = o.shrink.split(':').map(Number);
const box = o.box.split(',').map(Number), focus = o.focus.split(',').map(Number), radius = +o.radius, edge = +o.edge;
const dur = o.dur ? +o.dur : +execFileSync('ffprobe', ['-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', o.bg]).toString();
const N = Math.round(dur * fps);
const tmp = fs.mkdtempSync(path.join(os.tmpdir(), 'bubble-'));
for (const d of ['b', 'c', 'o']) fs.mkdirSync(path.join(tmp, d));
const fit = `fps=${fps},scale=${W}:${H}:force_original_aspect_ratio=increase,crop=${W}:${H},setsar=1`;
execFileSync('ffmpeg', ['-v', 'error', '-y', '-i', o.bg, '-vf', fit, '-frames:v', String(N), '-q:v', '2', path.join(tmp, 'b/%04d.jpg')]);
execFileSync('ffmpeg', ['-v', 'error', '-y', '-ss', o['cam-from'], '-i', o.cam, '-vf', fit, '-frames:v', String(N), '-q:v', '2', path.join(tmp, 'c/%04d.jpg')]);
const have = (d) => fs.readdirSync(path.join(tmp, d)).length;
console.log(`${N} frames: ${have('b')} from the background, ${have('c')} from the camera`);

const browser = await (await chromium()).launch({ executablePath: o.chrome || process.env.CHROME_PATH || undefined, headless: true });
try {
  const p = await browser.newPage();
  // Serve the frames from a made-up origin so fetch() works.
  await p.route('http://f/**', (r) => {
    const file = path.join(tmp, new URL(r.request().url()).pathname);
    return fs.existsSync(file) ? r.fulfill({ body: fs.readFileSync(file), contentType: 'image/jpeg' }) : r.fulfill({ status: 404 });
  });
  await p.goto('http://f/b/0001.jpg');
  const t0 = Date.now();
  for (let i = 0; i < N; i++) {
    const t = i / fps;
    const k0 = Math.min(1, Math.max(0, (t - S0) / (S1 - S0)));
    const k = k0 < 0.5 ? 4 * k0 ** 3 : 1 - (-2 * k0 + 2) ** 3 / 2;
    const n = String(Math.min(i + 1, have('b'))).padStart(4, '0'), m = String(Math.min(i + 1, have('c'))).padStart(4, '0');
    const data = await p.evaluate(async ({ n, m, k, W, H, box, focus, radius, edge }) => {
      const load = async (u) => createImageBitmap(await (await fetch(u)).blob());
      const [bg, cam] = await Promise.all([load('http://f/b/' + n + '.jpg'), load('http://f/c/' + m + '.jpg')]);
      const c = new OffscreenCanvas(W, H), g = c.getContext('2d');
      const L = (a, b) => a + (b - a) * k;
      g.drawImage(bg, 0, 0, W, H);
      const [bx, by, bw, bh] = box, [fx, fy, fw] = focus;
      const dw = L(W, bw), dh = L(H, bh), dx = L(0, bx), dy = L(0, by), r = L(0, radius);
      // The part of the camera shown: all of it at first, the focus crop at the end.
      const sw = L(W, fw), sh = sw / (dw / dh);
      const sx = Math.max(0, Math.min(W - sw, L(W / 2, fx) - sw / 2)), sy = Math.max(0, Math.min(H - sh, L(H / 2, fy) - sh / 2));
      g.save(); g.beginPath(); g.roundRect(dx, dy, dw, dh, r); g.clip();
      g.drawImage(cam, sx, sy, sw, sh, dx, dy, dw, dh); g.restore();
      if (k > 0) { g.lineWidth = 2; g.strokeStyle = `rgba(255,255,255,${edge * k})`; g.beginPath(); g.roundRect(dx + 1, dy + 1, dw - 2, dh - 2, Math.max(0, r - 1)); g.stroke(); }
      const buf = new Uint8Array(await (await c.convertToBlob({ type: 'image/jpeg', quality: 0.96 })).arrayBuffer());
      let s = '';
      for (let j = 0; j < buf.length; j += 0x8000) s += String.fromCharCode(...buf.subarray(j, j + 0x8000));
      return btoa(s);
    }, { n, m, k, W, H, box, focus, radius, edge });
    fs.writeFileSync(path.join(tmp, 'o', String(i + 1).padStart(4, '0') + '.jpg'), Buffer.from(data, 'base64'));
    if (i % (fps * 2) === 0) console.log(`frame ${i}/${N}`, ((Date.now() - t0) / 1000).toFixed(1) + 's');
  }
  await browser.close();
  const out = path.resolve(o.out), sheet = out.replace(/\.[a-z0-9]+$/i, '') + '-sheet.jpg';
  execFileSync('ffmpeg', ['-v', 'error', '-y', '-framerate', String(fps), '-i', path.join(tmp, 'o/%04d.jpg'), '-c:v', 'libx264', '-preset', 'slow', '-crf', '16', '-pix_fmt', 'yuv420p', '-movflags', '+faststart', out]);
  const n = Math.ceil(dur * 6), cols = Math.min(8, n);
  execFileSync('ffmpeg', ['-v', 'error', '-y', '-i', out, '-vf', `fps=6,scale=180:-1,tile=${cols}x${Math.ceil(n / cols)}:padding=3`, '-frames:v', '1', sheet]);
  console.log(execFileSync('ffprobe', ['-v', 'error', '-show_entries', 'stream=width,height,nb_frames:format=duration', '-of', 'compact=p=0', out]).toString().trim().replace(/\n/g, ' '));
  console.log('->', out, sheet);
} catch (e) {
  console.error(e.message);
  await browser.close().catch(() => {});
  process.exitCode = 1;
} finally {
  if (o.keep) console.log('frames kept in', tmp); else fs.rmSync(tmp, { recursive: true, force: true });
}


----- carried file: scripts/choreo-example.mjs (sha256 791760882494edf7a8bb6c84fb14164d43ce45fa1bf0ee52467fb2e69e44bef0) -----
// An example choreography for record-window.mjs: it scrolls the page to
// its first button, moves the drawn cursor onto it, and clicks it, each
// move ending on a set time after the flash. Copy it and change the
// selector and the times to the voice's beats.
//
// Usage: record-window.mjs --url page.html --dur 3 --choreo choreo-example.mjs --out raw.mov
//
// `await at(T)` waits until T s after the flash and `at.now()` says how far
// in it is. Every call to the browser is a round trip (tens of ms, more on
// a busy machine), so each move is placed by the clock and ends on its
// time (until(…)) rather than taking a fixed number of steps.

const SELECTOR = 'button, a[href], [role="button"]';
const io = (x) => (x < 0.5 ? 4 * x * x * x : 1 - Math.pow(-2 * x + 2, 3) / 2);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

/** Before recording: start at the top, the cursor parked low on the right. */
export async function setup(page) {
  await page.evaluate(() => window.scrollTo(0, 0));
  const { width, height } = await page.evaluate(() => ({ width: innerWidth, height: innerHeight }));
  await page.mouse.move(width * 0.7, height * 0.8);
}

export async function run(page, at) {
  // 0.2–1.2 s: an eased scroll that brings the button to the middle, run in
  // the page so it is smooth, and ending at 1.2 s whenever it starts.
  await at(0.2);
  await page.evaluate(async ({ sel, secs }) => {
    const el = document.querySelector(sel);
    if (!el) return;
    const y0 = scrollY, y1 = Math.max(0, y0 + el.getBoundingClientRect().top + el.offsetHeight / 2 - innerHeight / 2);
    const io = (x) => (x < 0.5 ? 4 * x * x * x : 1 - Math.pow(-2 * x + 2, 3) / 2);
    const t0 = performance.now();
    await new Promise((done) => {
      const tick = () => {
        const k = Math.min(1, (performance.now() - t0) / (secs * 1000));
        window.scrollTo(0, y0 + (y1 - y0) * io(k));
        if (k < 1) requestAnimationFrame(tick); else done();
      };
      requestAnimationFrame(tick);
    });
  }, { sel: SELECTOR, secs: Math.max(0.3, 1.2 - at.now()) });

  // 1.3–2.1 s: the cursor glides onto the button, eased.
  await at(1.3);
  const [from, to] = await page.evaluate((sel) => {
    const r = document.querySelector(sel)?.getBoundingClientRect();
    const m = /translate\(([-\d.]+)px, ([-\d.]+)px\)/.exec(document.getElementById('rec-cursor')?.style.transform || '');
    return [m ? [+m[1] + 2, +m[2] + 2] : [innerWidth * 0.7, innerHeight * 0.8], r ? [r.left + r.width / 2, r.top + r.height / 2] : null];
  }, SELECTOR);
  if (!to) return;
  const a = at.now(), b = Math.max(a + 0.3, 2.1);
  for (let x = 0; x < 1; ) {
    x = Math.min(1, (at.now() - a) / (b - a));
    const k = io(x);
    await page.mouse.move(from[0] + (to[0] - from[0]) * k, from[1] + (to[1] - from[1]) * k);
    await sleep(16);
  }

  // 2.2 s: the click, a press held long enough to see.
  await at(2.2);
  await page.mouse.down();
  await sleep(130);
  await page.mouse.up();
}


[not carried, too large for guide cap: scripts/decursor.py sha256 9e61366d50de84653b63cdae6a3436935579db53375587bb9cced0f5edacaff7]

----- carried file: scripts/fil-words.py (sha256 587176e2bad9ea62bcfa77ebe63c87ec22793f9a257cbe66bc69bdb9a61ebc85) -----
#!/usr/bin/env python3
"""The real take's words, [[word, start, end], ...] in seconds, from what a
transcript tool printed. It reads three formats, telling them apart itself:

- Fil's captions list, the text get_video returns with captions "list":
  lines like `- k3f9a.12 · 1.24–1.52 s · “screen”`. Captions made with
  look.max_words 1 give one word a line; a cue of several words is split
  evenly across its span, by letters. Other lines (clips, lanes) are skipped.
- "t word|t word|…" (a start time and a word, as cut/master-words.txt was
  saved). It has no ends, so a word ends where the next one starts, at most
  --max-word seconds (0.8) later.
- whisper.cpp's JSON (-ojf, one token a segment): tokens without a leading
  space join the word before them.

Usage:
  fil-words.py captions.txt [--out words.json] [--offset 0] [--max-word 0.8]
  fil-words.py - < captions.txt        (read from stdin)

--offset S adds S seconds to every time (a scene's start, say). Prints the
word count, the span and the longest pause. Python 3 standard library only."""
import argparse, json, re, sys

CUE = re.compile(r'^\s*-\s+(\S+)\s+·\s+(-?[\d.]+)\s*[–-]\s*(-?[\d.]+)\s*s\s+·\s+[“"](.*)[”"]\s*$')


def from_captions(text):
    words = []
    for line in text.splitlines():
        m = CUE.match(line)
        if not m:
            continue
        s, e, cue = float(m.group(2)), float(m.group(3)), m.group(4).split()
        if not cue:
            continue
        total = sum(len(w) for w in cue) or 1
        t = s
        for w in cue:
            d = (e - s) * len(w) / total
            words.append([w, round(t, 3), round(t + d, 3)])
            t += d
    return words


def from_pipes(text, max_word):
    pairs = []
    for item in text.strip().split('|'):
        item = item.strip()
        if item:
            t, w = item.split(None, 1)
            pairs.append((float(t), w.strip()))
    return [[w, round(t, 3), round(min(pairs[i + 1][0], t + max_word) if i + 1 < len(pairs) else t + max_word, 3)]
            for i, (t, w) in enumerate(pairs)]


def from_whisper(d):
    words = []
    for seg in d.get('transcription', []):
        tx = seg.get('text', '')
        if not tx.strip():
            continue
        s, e = seg['offsets']['from'] / 1000, seg['offsets']['to'] / 1000
        if words and not tx.startswith(' '):
            words[-1][0] += tx.strip()
            words[-1][2] = round(e, 3)
        else:
            words.append([tx.strip(), round(s, 3), round(e, 3)])
    return words


def parse(text, max_word=0.8):
    st = text.lstrip()
    if st.startswith('{'):
        return from_whisper(json.loads(text))
    if st.startswith('['):
        return [[w[0], float(w[1]), float(w[2] if len(w) > 2 else w[1])] for w in json.loads(text)]
    if CUE.search(text) or any(CUE.match(l) for l in text.splitlines()):
        return from_captions(text)
    if re.match(r'^\s*-?[\d.]+\s+\S', st) and '|' in st:
        return from_pipes(text, max_word)
    raise SystemExit('not a captions list, a "t word|…" line or whisper.cpp JSON')


def main():
    p = argparse.ArgumentParser(description=__doc__.split('\n\n')[0], formatter_class=argparse.RawDescriptionHelpFormatter, epilog=__doc__.split('\n\n', 1)[1])
    p.add_argument('src', help='the text get_video printed, a "t word|…" file or whisper.cpp JSON (- for stdin)')
    p.add_argument('--out', default='words.json')
    p.add_argument('--offset', type=float, default=0.0, help='seconds added to every time')
    p.add_argument('--max-word', type=float, default=0.8, help='longest word when the format has no ends (s)')
    o = p.parse_args()
    text = sys.stdin.read() if o.src == '-' else open(o.src).read()
    words = [[w, round(s + o.offset, 3), round(e + o.offset, 3)] for w, s, e in parse(text, o.max_word)]
    if not words:
        raise SystemExit('no words found')
    with open(o.out, 'w') as f:
        json.dump(words, f)
    gaps = [(words[i + 1][1] - words[i][2], words[i][0], words[i + 1][0]) for i in range(len(words) - 1)]
    g = max(gaps) if gaps else (0, '', '')
    print(f'{len(words)} words, {words[0][1]:.2f}–{words[-1][2]:.2f} s; longest pause {g[0]:.2f} s ({g[1]} … {g[2]}) -> {o.out}')


if __name__ == '__main__':
    main()


----- carried file: scripts/flash-crop.mjs (sha256 24fc2833326279bbbfa74ce14ad7a99ba41339c51ef66709e093f6d173f217e8) -----
#!/usr/bin/env node
// Trim and crop a DreamCut window recording to the page: record-window.mjs
// shows a full-viewport magenta flash (#ff00ff, 160 ms) just before the
// choreography starts, so the flash marks both where the page is in the
// window (its box) and when the take begins (just after it). This finds
// the flash in the first --search seconds, crops every frame to its box,
// cuts from two 60 fps frames after it for --dur seconds, scales to
// --width (the height follows the box) and encodes at --fps.
//
// Usage:
//   flash-crop.mjs raw.mov out.mp4 --dur S [--width 1080] [--fps 30] [--search 6] [--crf 15]
//
// A flash frame is one where at least half as many pixels are magenta
// (red and blue over 200, green under 80) as in the most magenta frame,
// on a 96 px wide copy at 60 fps. Prints the flash's frames, the start,
// the crop and the output's size. Sound is dropped. Needs ffmpeg and
// ffprobe on PATH.
import { execFileSync } from 'node:child_process';
import { parseArgs } from 'node:util';
import fs from 'node:fs';

// The header above, for --help.
const USAGE = (() => { const l = fs.readFileSync(new URL(import.meta.url), 'utf8').split('\n'); let i = 1, u = []; while (l[i].startsWith('//')) u.push(l[i++].slice(3)); return u.join('\n'); })();
const { values: o, positionals } = parseArgs({
  allowPositionals: true,
  options: { dur: { type: 'string' }, width: { type: 'string', default: '1080' }, fps: { type: 'string', default: '30' },
    search: { type: 'string', default: '6' }, crf: { type: 'string', default: '15' }, help: { type: 'boolean', short: 'h' } },
});
if (o.help || positionals.length !== 2 || !o.dur) { console.log(USAGE); process.exit(o.help ? 0 : 1); }
const [raw, out] = positionals, dur = +o.dur, width = +o.width;
const magenta = (r, g, b) => r > 200 && g < 80 && b > 200;

const probe = JSON.parse(execFileSync('ffprobe', ['-v', 'error', '-select_streams', 'v:0', '-show_entries', 'stream=width,height', '-of', 'json', raw]).toString()).streams[0];
const W = probe.width, H = probe.height, sw = 96, sh = Math.max(2, Math.round((H * sw) / W));
const small = execFileSync('ffmpeg', ['-v', 'error', '-t', o.search, '-i', raw, '-vf', `fps=60,scale=${sw}:${sh}:flags=area`, '-f', 'rawvideo', '-pix_fmt', 'rgb24', '-'], { maxBuffer: 1 << 30 });
const fsz = sw * sh * 3, n = Math.floor(small.length / fsz), count = [];
for (let f = 0; f < n; f++) {
  let c = 0;
  for (let i = f * fsz; i < (f + 1) * fsz; i += 3) if (magenta(small[i], small[i + 1], small[i + 2])) c++;
  count.push(c);
}
const most = Math.max(0, ...count);
if (most < sw * sh * 0.05) { console.error(`no magenta flash in the first ${o.search} s of ${raw}`); process.exit(1); }
const first = count.findIndex((c) => c >= most / 2), last = count.findLastIndex((c) => c >= most / 2);
const big = execFileSync('ffmpeg', ['-v', 'error', '-ss', String((first + last) / 2 / 60), '-i', raw, '-frames:v', '1', '-f', 'rawvideo', '-pix_fmt', 'rgb24', '-'], { maxBuffer: 1 << 30 });
let x0 = W, y0 = H, x1 = -1, y1 = -1;
for (let y = 0; y < H; y++) for (let x = 0; x < W; x++) {
  const i = (y * W + x) * 3;
  if (magenta(big[i], big[i + 1], big[i + 2])) { if (x < x0) x0 = x; if (x > x1) x1 = x; if (y < y0) y0 = y; if (y > y1) y1 = y; }
}
if (x1 < 0) { console.error('the flash frame has no magenta at full size'); process.exit(1); }
const cw = x1 - x0 + 1, ch = y1 - y0 + 1, start = (last + 2) / 60, outH = Math.round((width * ch) / cw / 2) * 2;
console.log(JSON.stringify({ flash: [first, last], start: +start.toFixed(3), crop: [cw, ch, x0, y0], out: [width, outH] }));
execFileSync('ffmpeg', ['-v', 'error', '-y', '-ss', String(start), '-i', raw, '-t', String(dur), '-vf', `crop=${cw}:${ch}:${x0}:${y0},scale=${width}:${outH}:flags=lanczos,fps=${o.fps}`,
  '-an', '-c:v', 'libx264', '-preset', 'slow', '-crf', o.crf, '-pix_fmt', 'yuv420p', '-movflags', '+faststart', out]);
console.log(execFileSync('ffprobe', ['-v', 'error', '-show_entries', 'stream=width,height,nb_frames:format=duration', '-of', 'compact=p=0', out]).toString().trim().replace(/\n/g, ' '));


[not carried, too large for guide cap: scripts/frame-video.mjs sha256 9770ba584035bc9ce9264fd212826ce6be19efb46f4a0b8d37b3ae18e1c10c57]

[not carried, too large for guide cap: scripts/join-takes.py sha256 3ef3b8efcc31d75f5cf58db0b28d30309005c1770521a4fe7604b1ff39c08911]

----- carried file: scripts/named-times.py (sha256 72dfe596c89478904c076939d78b209aaca943dab723dcb41616ae679fc5a3ad) -----
#!/usr/bin/env python3
"""Name every word of a voiceover by itself, so scenes and pieces are timed
to words, not to seconds: T.zoom, T.htmlEnd, "until": "comment". A word's
name is its letters and digits in lower case ("open-sourced" → opensourced,
"5.0" → 50); a word said again gets a number (skill, skill2, skill3); each
also has its end (skillEnd). `end` is the voice's last word's end.

Writes T.json, and with --js a script for the scenes (window.T = {…}).
frame-video.mjs takes T.json with --times, so a piece can say where it
ends by a word ("until": "comment") instead of its seconds.

Usage:
  named-times.py words.json --out T.json [--js scenes/words.js] [--offset 0]
--offset adds seconds to every time (the voice starts that late on the reel).
"""
import argparse, json, re

ap = argparse.ArgumentParser(description=__doc__.split('\n\n')[0], formatter_class=argparse.RawDescriptionHelpFormatter, epilog=__doc__)
ap.add_argument('words')
ap.add_argument('--out', required=True)
ap.add_argument('--js')
ap.add_argument('--offset', type=float, default=0)
a = ap.parse_args()

words = json.load(open(a.words))
T, seen = {}, {}
for w in words:
    base = re.sub(r'[^a-z0-9]', '', str(w[0]).lower()) or 'w'
    if base[0].isdigit():
        base = 'n' + base
    seen[base] = seen.get(base, 0) + 1
    name = base if seen[base] == 1 else f'{base}{seen[base]}'
    T[name] = round(w[1] + a.offset, 3)
    if len(w) > 2:
        T[name + 'End'] = round(w[2] + a.offset, 3)
T['end'] = round((words[-1][2] if len(words[-1]) > 2 else words[-1][1]) + a.offset, 3)
json.dump(T, open(a.out, 'w'), indent=0)
if a.js:
    open(a.js, 'w').write("/* The voice's words, named: seconds on the reel's clock (named-times.py). */\nwindow.T = " + json.dumps(T) + ';\n')
print(' '.join(f'{k}:{v}' for k, v in T.items() if not k.endswith('End')))


[not carried, too large for guide cap: scripts/preview-reel.mjs sha256 1d20a598a27a2686f3abb9656cb17943b60adbbfb86eda7c63df5f9adbc769c3]

[not carried, too large for guide cap: scripts/read-source.mjs sha256 0094b1157bb12a67c6532691b9fda09db90ea617c089404774d3dbec15277fd5]

[not carried, too large for guide cap: scripts/record-window.mjs sha256 2aa85970ed32a9eb651af8bfa924c156aae9795a6eb84ecf233dc5cd6f917970]

[not carried, too large for guide cap: scripts/reel-clock.js sha256 c2cb2f3ff47bbd549b62cd12422bada125ee15eb7e39baa68d66c18eff976608]

[not carried, too large for guide cap: scripts/render-frames.mjs sha256 0535afc7f943a21da29e16e623fedf2f3861efb9baf07123da5fd2eb7316308a]

----- carried file: scripts/split-flip.mjs (sha256 3ab37eb98eaa8350810dbe9c53be4a37d1859ebcb1132de2762ba79b74c213a3) -----
#!/usr/bin/env node
// The 50/50 split: the camera's middle band in the bottom half over a base
// clip (the scenes, drawn for the top half), zooming in from --zoom to full
// size and fading in over --zoom-dur seconds, then, with --flip F0:F1,
// sliding up to the top half between F0 and F1 on an eased (cubic in-out)
// move, so the scenes below can take the bottom half.
//
// Usage:
//   split-flip.mjs --base base.mp4 --cam cam.mp4 --out out.mp4 [--cam-from S] [--flip F0:F1]
//                  [--crop-y Y] [--zoom 0.86] [--zoom-dur 0.35] [--dur S] [--fps 30]
//                  [--size 1080x1920] [--crf 16]
//
// Times are seconds of the output, which starts at the base's first frame;
// --cam-from is where in the camera clip it starts (the camera's time on
// the joined take). The camera is scaled to the output's width and a band
// half the output's height is cut from it at --crop-y (default its middle;
// the run used 380 of 1920, a little higher, for the face). --dur defaults
// to the base's length. The output is video only (the edit carries the
// voice), libx264 -preset slow, yuv420p, +faststart, plus a contact sheet
// (<out>-sheet.jpg, two frames a second). Needs ffmpeg and ffprobe.
import { execFileSync } from 'node:child_process';
import { parseArgs } from 'node:util';
import fs from 'node:fs';
import path from 'node:path';

// The header above, for --help.
const USAGE = (() => { const l = fs.readFileSync(new URL(import.meta.url), 'utf8').split('\n'); let i = 1, u = []; while (l[i].startsWith('//')) u.push(l[i++].slice(3)); return u.join('\n'); })();
const { values: o } = parseArgs({
  options: {
    base: { type: 'string' }, cam: { type: 'string' }, out: { type: 'string' }, 'cam-from': { type: 'string', default: '0' }, flip: { type: 'string' },
    'crop-y': { type: 'string' }, zoom: { type: 'string', default: '0.86' }, 'zoom-dur': { type: 'string', default: '0.35' }, dur: { type: 'string' },
    fps: { type: 'string', default: '30' }, size: { type: 'string', default: '1080x1920' }, crf: { type: 'string', default: '16' }, help: { type: 'boolean', short: 'h' },
  },
});
if (o.help || !o.base || !o.cam || !o.out) { console.log(USAGE); process.exit(o.help ? 0 : 1); }

const probe = (f, e) => execFileSync('ffprobe', ['-v', 'error', '-select_streams', 'v:0', '-show_entries', e, '-of', 'csv=p=0', f]).toString().trim();
const [W, H] = o.size.toLowerCase().split('x').map(Number), half = H / 2, fps = +o.fps;
const dur = o.dur ? +o.dur : +probe(o.base, 'format=duration');
const N = Math.round(dur * fps), cf = +o['cam-from'], z = +o.zoom, zd = +o['zoom-dur'];
const [cw, ch] = probe(o.cam, 'stream=width,height').split(',').map(Number);
const camH = Math.round((ch * W) / cw / 2) * 2;
const cropY = o['crop-y'] != null ? +o['crop-y'] : Math.round((camH - half) / 2);
// Scale from z to 1 over zd seconds (even sizes), centred in its half.
const grow = `(${z}+${1 - z}*min(t/${zd}\\,1))`;
let y = `${half}+(${half}-h)/2`;
if (o.flip) {
  const [F0, F1] = o.flip.split(':').map(Number);
  const k = `((t-${F0})/(${F1 - F0}))`;
  const ease = `if(lt(${k}\\,0.5)\\,4*pow(${k}\\,3)\\,1-pow(-2*${k}+2\\,3)/2)`;
  y = `if(lt(t\\,${F0})\\,${y}\\,if(lt(t\\,${F1})\\,${half}*(1-${ease})\\,0))`;
}
const graph = [
  `[0:v]setpts=PTS-STARTPTS,fps=${fps},scale=${W}:${H}:force_original_aspect_ratio=increase,crop=${W}:${H},format=yuv420p,trim=end_frame=${N}[base]`,
  `[1:v]trim=start=${cf}:end=${cf + dur},setpts=PTS-STARTPTS,fps=${fps},scale=${W}:-2,crop=${W}:${half}:0:${cropY},format=rgba,` +
    `scale=w='trunc(${W}*${grow}/2)*2':h='trunc(${half}*${grow}/2)*2':eval=frame,fade=t=in:st=0:d=${zd}:alpha=1[cam]`,
  `[base][cam]overlay=x='(W-w)/2':y='${y}':eval=frame:eof_action=pass,format=yuv420p[v]`,
].join(';');
const out = path.resolve(o.out), sheet = out.replace(/\.[a-z0-9]+$/i, '') + '-sheet.jpg';
execFileSync('ffmpeg', ['-v', 'error', '-y', '-i', o.base, '-i', o.cam, '-filter_complex', graph, '-map', '[v]', '-frames:v', String(N),
  '-c:v', 'libx264', '-preset', 'slow', '-crf', o.crf, '-pix_fmt', 'yuv420p', '-r', String(fps), '-movflags', '+faststart', out]);
const n = Math.ceil(dur * 2), cols = Math.min(11, n);
execFileSync('ffmpeg', ['-v', 'error', '-y', '-i', out, '-vf', `fps=2,scale=180:-1,tile=${cols}x${Math.ceil(n / cols)}:padding=3`, '-frames:v', '1', sheet]);
console.log(`camera band y ${cropY}–${cropY + half} of ${camH}` + (o.flip ? `, flip ${o.flip}` : ''));
console.log(execFileSync('ffprobe', ['-v', 'error', '-show_entries', 'stream=width,height,nb_frames:format=duration', '-of', 'compact=p=0', out]).toString().trim().replace(/\n/g, ' '));
console.log('->', out, sheet);


[not carried, too large for guide cap: scripts/tighten-voice.py sha256 f76129e9dbaaeb6e0bfd3f830396bcab4d37b12c2a41409849dec9d65aaae697]

[not carried, too large for guide cap: scripts/timemap.py sha256 9eca85dacaa67ce35bc8b0f0599d243cb06e4a862f6baecb24d580c273631010]

[not carried, too large for guide cap: scripts/verify-export.mjs sha256 3a506e3ee5772ebd0b3cacb25735942192623dc8eba77705c93ccf922e8965ba]

[not carried, too large for guide cap: scripts/vo-words.py sha256 e448c9b1af17f11acc0194a55bb66d8597c119f73e9fa0e6777c07c60861e32f]

