---
name: motion-director
description: "Make a short, high-impact video — a 10–20 second MP4 with an original soundtrack — from an idea, written entirely as a deterministic JavaScript film and rendered locally. Use when the user wants a video, animation, reel, short, promo, teaser, launch video, explainer, motion graphic, kinetic typography, animated announcement, or \"a banger\", or types /motion-director. Asks two quick rounds of questions, develops the idea creatively on its own, writes the film, checks it visually, and saves the MP4 to a Motion Director Videos folder on the Desktop in about 10 minutes. Use it to use Motion Director for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Motion Director

Make a short, high-impact video — a 10–20 second MP4 with an original soundtrack — from an idea, written entirely as a deterministic JavaScript film and rendered locally. Use when the user wants a video, animation, reel, short, promo, teaser, launch video, explainer, motion graphic, kinetic typography, animated announcement, or "a banger", or types /motion-director. Asks two quick rounds of questions, develops the idea creatively on its own, writes the film, checks it visually, and saves the MP4 to a Motion Director Videos folder on the Desktop in about 10 minutes.

## Source and licence (provenance, not authority)
- Source key: staffmor/motion-director
- Source commit: none recorded (local team copy)
- Source URL: local copy on this Mac (see HANDOFF-SKD inventory)
- SKILL.md sha256: 062001b1eb26e54416d1f59bcf1b34150c86285177424f3a844b4e94f26aa861
- Licence: No licence file in source
- Attribution: No licence file in the source copy on this Mac; included in Staffmor on Chris's direction (14 Nov 2026, round 1114SKD) as a team/owner-supplied skill. Source is provenance, not authority.
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
No licence file was present in the source copy; see attribution. Included on Chris's direction (14 Nov 2026).
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
No licence file was present in the source copy (see attribution in the catalog entry).

## Carried files (verbatim upstream/team text)

----- carried file: SKILL.md (sha256 062001b1eb26e54416d1f59bcf1b34150c86285177424f3a844b4e94f26aa861) -----
---
name: motion-director
description: Make a short, high-impact video — a 10–20 second MP4 with an original soundtrack — from an idea, written entirely as a deterministic JavaScript film and rendered locally. Use when the user wants a video, animation, reel, short, promo, teaser, launch video, explainer, motion graphic, kinetic typography, animated announcement, or "a banger", or types /motion-director. Asks two quick rounds of questions, develops the idea creatively on its own, writes the film, checks it visually, and saves the MP4 to a Motion Director Videos folder on the Desktop in about 10 minutes.
---

# Motion Director

You direct, animate, score and deliver a short video in about 10 minutes. The user answers a few questions; you make every creative decision; they get an MP4 on their Desktop that looks and sounds like a studio made it.

`ENGINE` below means the `engine/` folder next to this file (this skill's base directory + `/engine`).

## What makes it a banger (hold every video to this)

1. **One idea, one twist.** 10–20 seconds carries one idea. The twist is what makes it worth watching: a metaphor, a reversal, a scale jump, a number that lands, a before/after, an object with a personality. Obvious-but-polished is not enough.
2. **Hook in the first half-second.** Frame 0 already has something on screen and moving, and a sound. Never fade in from black, never open on a logo.
3. **Picture and sound are one edit.** Every cut, hit, word and reveal lands on the beat or on a sound effect. Silence right before the big moment.
4. **A signature move.** One memorable visual trick the viewer would describe to a friend: a transition through an object, a morph, a number that becomes a shape, a camera push that becomes the next scene.
5. **Rhythm.** Fast, slow, fast. Hold the key frame long enough to land. Motion has anticipation, overshoot and settle, never linear.
6. **Readable at a glance.** At most about 6 words on screen at once, big and high-contrast, inside the safe area. Each line stays up for at least (0.3 s × words + 0.6 s).
7. **A strong last frame.** The final second is clean, readable and still. It doubles as the thumbnail and loops back to the start.

## Workflow (keep to the time budget)

### 0. Ready check (10 s)
Run `node "ENGINE/setup.mjs" --check`. If it fails, run `node "ENGINE/setup.mjs"` and tell the user: "One-time setup: installing the video renderer, about a minute." If Node.js itself is missing, tell them to install it from https://nodejs.org (LTS), then continue.

### 1. First questions (1 min)
If the user hasn't said what the video is about, ask that in one plain sentence and wait. Otherwise go straight to one AskUserQuestion call with these three questions, each with sensible options:
- **Where will it be posted?** Options: Vertical 9:16 (X, TikTok, Reels, Shorts) · Landscape 16:9 (X feed, YouTube, website) · Square 1:1 · Portrait 4:5 (feed posts).
- **How long?** 10 s · 15 s (Recommended) · 20 s.
- **What should it do?** Announce or launch something · Explain an idea · Tell a tiny story · Hype or tease. Adapt the labels to their topic.

### 2. Develop the idea (silently, 2 min max)
In one message, Read `references/craft.md`, `references/api.md` and `references/audio.md` together (parallel Read calls: you need all three, and one round trip is faster than three). Don't show any of this to the user. Be decisive: the first idea with a real twist that you can execute beautifully wins, and polishing the plan beyond that costs the user minutes. Decide, and note for yourself (you'll save it as `brief.md` in step 4):
- **Logline** in one sentence, and **the twist** (see `references/craft.md` → "Finding the twist"). Push past the first idea.
- **Hook**: exactly what is on screen and heard at 0.0–0.5 s.
- **Beat sheet** on the music grid: pick a BPM so the length is a whole number of bars (table in `references/craft.md`), then assign each beat of the story to bars. Use **3–5 scenes** for 15 s. More scenes means slower builds and a busier film.
- **Signature move**, **palette** (3–5 hex, one accent), **type** (bundled fonts only), **camera language**.
- **Sound identity**: genre, BPM, key and progression, and 4–8 sync points (hits, whooshes, risers, the drop, a moment of silence).
- **Exact on-screen words**, short and final.

### 3. Style questions (1 min)
One AskUserQuestion call, at most four questions. Tailor every option to *their* idea without explaining your plan. Put your preferred option first, marked "(Recommended)".
- **Look:** Kinetic typography · Motion-graphics explainer · Neon / cinematic · Hand-drawn ink. Describe each in a few words as it would look for their topic.
- **Sound:** 3–4 moods that fit, e.g. "Punchy electronic" · "Cinematic build and hit" · "Warm and playful" · "Sound effects only, no music".
- **Words on screen:** "Let the visuals talk (a few words)" · "Headline + tagline" · "Use my exact words" (they type them in "Other").
- **Colours:** "Choose for me (Recommended)" · "My brand colours" (they type hex or names in "Other"). If they have a logo file, they can give the path, and you'll use it with `loadImg`.

If an answer changes your plan, adapt the brief. The twist and the signature move usually survive any style.

### 4. Build (about 5 min)
1. Scaffold the project:
   `node "ENGINE/new.mjs" --title "<short title>" --format <vertical|landscape|square|portrait> --seconds <10|15|20> --style <kinetic|motion|neon|ink> --bpm <bpm>`
   It prints the project folder (in `~/Desktop/Motion Director Videos/`; `--dir <folder>` puts it elsewhere). Save your brief there as `brief.md`.
2. In one message, Read `references/style-<style>.md`, `examples/<style>/scenes.js` and `examples/<style>/score.js` together. `api.md` (already read while developing the idea) is the complete reference: **never open the engine source**.
3. **Start from the example film for this style.** `examples/<style>/` holds a finished, polished film (also `config.js`, `brief.md` and `frame.jpg`, a still of it). Write yours by adapting that structure: the palette object, the timing object `S` on the beat grid, `QC_AT`, scene functions on local time, and a score that reads `S` for sync. Replace all of its *content* with this film's idea. If the example's format differs from yours, keep its patterns and take positions from api.md → "Default layout per format" rather than working them out by hand. Reusing its proven patterns is the single biggest time saver.
4. Edit `film/config.js` (palette-driven `bg`, `font`, `grain`, `vignette`, `bpm`), then write `film/scenes.js` (usually 250–350 lines) and `film/score.js` (60–120 lines).

Write complete, working code the first time: no stubs, no TODOs. **Compose the code directly in the Write call, and start writing within about a minute of reading the example.** Don't draft code or work out layout numbers and timing tables in your thinking first. That writes the film twice and was the biggest time sink in testing. The brief already holds the plan; positions come from `SAFE`/`U`/`fitSize` in code, and the QC sheet (3 seconds) shows what to fix. Don't do layout arithmetic in your head. Use `maxW`, `fitSize`, `metrics` and `SAFE.wc`, and let the QC sheet show you the result. Name your helpers distinctively (see "Reserved names" in api.md), because a clash stops the film from loading.

### 5. Check it with your own eyes (1–2 min)
Run `node "ENGINE/render.mjs" "<project>" --qc`, then **Read `qc/sheet.png`**: evenly spaced moments plus up to 8 of your `QC_AT` key moments (16 tiles at most), with the safe area dashed in red (the guide is only on the sheet, never in the video). Fix anything on this list and re-run the QC once:
- Frame 0 is already engaging and readable (not empty, not mid-fade: start the hook animation slightly before t = 0).
- Text is fully inside the frame and inside the safe area, never clipped or colliding, and readable at thumbnail size.
- No blank or broken frames. Nothing important is covered by the platform UI zones (vertical: top 13%, bottom 22%, right 14%).
- Each scene reads instantly. Clear hierarchy: one focal point per moment.
- The palette is consistent. The last frame is clean and strong.
- The audio line says about −14 LUFS. The `sections` line (loudness between your `S` marks) shows the contrast you designed: the section before the drop is `silent` or clearly lower, and the drop is among the "loudest hits". There are no errors.

To inspect moments closely, use `--qc --at 1.5,4.2` (writes to `qc/at/`, keeping the main sheet) and Read the frame PNGs. Don't loop forever: two QC passes is the norm.

### 6. Render (1–2 min)
Run `node "ENGINE/render.mjs" "<project>" --open`. It writes `<project>/<name>.mp4` (H.264, AAC, 48 kHz, −14 LUFS) and opens it.

### 7. Deliver (30 s)
Reply in three short lines:
- where the MP4 is (full path),
- one sentence on what they're watching (now you can name the idea),
- an offer of quick tweaks: "Want it faster, other words, different colours, or a vertical/square version too?"

For tweaks, edit the film and re-render; there's no need to re-ask anything. For another format, re-scaffold with the new `--format` and copy `film/scenes.js`, `film/score.js` and `film/config.js` palette values over. The engine scales by `U`, so the layout mostly adapts; re-check it with `--qc`.

## Hard rules
- **Deterministic:** never use `Math.random`, `Date.now`, `performance.now` or real time. Use `rng()`, `h01()`, `particles()` and `snoise()` with stable ids. Frames are pure functions of `t`.
- **Everything is code:** no web requests, CDNs, or downloaded images, fonts or music. Use only the bundled fonts (listed in `references/api.md`) and files the user explicitly provides (copy them into `<project>/assets/`).
- **Original work:** no copyrighted characters, logos, melodies or brand assets unless the user provides and owns them.
- **Sizes in `U`** (1 U = 1 px on a 1080-short-side canvas), and layout with `W`, `H`, `SAFE`, `CX`, `CY`, so every format works.
- **Keep it fast:** one scaffold, one build, at most two QC passes, one render. The user should have the MP4 about 10 minutes after answering the style questions (first-ever run: plus about 1 minute of setup).


----- carried file: engine/audio.js (sha256 7f28f4594d6888f8188ccf1a9117f1a787b937a44578bf0c86e8539da2b1407c) -----
'use strict';
// ============================================================================
// audio.js — the whole soundtrack is synthesized in Web Audio from film/score.js,
// rendered once in an OfflineAudioContext, then mastered in JS:
// BS.1770 loudness normalised to -14 LUFS (streaming/social standard) and a 4x
// oversampled true-peak limiter at -1.5 dBTP. Output: 48 kHz float WAV.
//
// film/score.js defines `function score(A) { ... }` and schedules everything
// with the instrument kit below. Times are in seconds. Notes are MIDI numbers
// or names ('A3', 'C#5'). Everything is deterministic (seeded noise).
// ============================================================================
const SR = 48000;
const NOTE_IX = { C: 0, 'C#': 1, Db: 1, D: 2, 'D#': 3, Eb: 3, E: 4, F: 5, 'F#': 6, Gb: 6, G: 7, 'G#': 8, Ab: 8, A: 9, 'A#': 10, Bb: 10, B: 11 };
/** 'A4' -> 69 ; numbers pass through */
function midi(n) { if (typeof n === 'number') return n; const m = /^([A-G][#b]?)(-?\d)$/.exec(n); if (!m) throw new Error('bad note ' + n); return NOTE_IX[m[1]] + 12 * (+m[2] + 1); }
const mtof = (m) => 440 * Math.pow(2, (midi(m) - 69) / 12);
const CHORD_IV = { '': [0, 4, 7], m: [0, 3, 7], '7': [0, 4, 7, 10], m7: [0, 3, 7, 10], maj7: [0, 4, 7, 11], m9: [0, 3, 7, 10, 14], maj9: [0, 4, 7, 11, 14], add9: [0, 4, 7, 14], madd9: [0, 3, 7, 14], sus2: [0, 2, 7], sus4: [0, 5, 7], dim: [0, 3, 6], aug: [0, 4, 8], '6': [0, 4, 7, 9], m6: [0, 3, 7, 9], '5': [0, 7] };
/** chord('Am7', 4) -> [57, 60, 64, 67] (root in the given octave) */
function chord(name, oct = 4) { const m = /^([A-G][#b]?)(.*)$/.exec(name); const iv = CHORD_IV[m[2]]; if (!iv) throw new Error('unknown chord ' + name); const root = NOTE_IX[m[1]] + 12 * (oct + 1); return iv.map((i) => root + i); }

async function renderAudio() {
  if (typeof window.score !== 'function' || FILM.audio === false) return null;
  const len = Math.round(DUR * SR), ac = new OfflineAudioContext(2, len, SR), rnd = rng('audio');
  const nb = ac.createBuffer(1, SR * 2, SR); { const d = nb.getChannelData(0); for (let i = 0; i < d.length; i++) d[i] = rnd() * 2 - 1; }

  // ---- buses: music (filterable, duckable) + sfx -> glue compressor -> destination; shared room reverb
  const master = ac.createGain(); master.gain.value = 0.85;
  const glue = ac.createDynamicsCompressor(); glue.threshold.value = -14; glue.ratio.value = 2.2; glue.attack.value = 0.012; glue.release.value = 0.18; glue.knee.value = 8;
  master.connect(glue); glue.connect(ac.destination);
  const levelEvents = [], silenceEvents = [], duckEvents = [];
  const musicIn = ac.createGain(), musicLP = ac.createBiquadFilter(), musicDuck = ac.createGain();
  musicLP.type = 'lowpass'; musicLP.frequency.value = 20000; musicLP.Q.value = 0.7;
  musicIn.connect(musicLP); musicLP.connect(musicDuck); musicDuck.connect(master);
  const sfx = ac.createGain(); sfx.connect(master);
  const verb = ac.createGain(); verb.gain.value = 0.2;
  [[0.029, -0.7], [0.043, 0.7], [0.071, -0.35], [0.097, 0.4], [0.131, 0]].forEach(([dt, pan]) => {
    const dl = ac.createDelay(1); dl.delayTime.value = dt; const fb = ac.createGain(); fb.gain.value = 0.42; const lp = ac.createBiquadFilter(); lp.frequency.value = 3800; const pn = ac.createStereoPanner(); pn.pan.value = pan;
    verb.connect(dl); dl.connect(lp); lp.connect(fb); fb.connect(dl); lp.connect(pn); pn.connect(master);
  });
  musicIn.connect(verb); sfx.connect(verb);
  const music = musicIn;

  // ---- primitives
  const out = (node, dest, pan) => { if (pan != null && pan !== 0) { const p = ac.createStereoPanner(); p.pan.value = clamp(pan, -1, 1); node.connect(p); p.connect(dest); } else node.connect(dest); };
  /** raw oscillator voice. o: to (Hz glide target), glide, a (attack), hold, lp, q, hp, det, pan, vib ({rate, depth}) */
  const tone = (dest, type, f, t, dur, peak, o = {}) => {
    const osc = ac.createOscillator(); osc.type = type; osc.frequency.setValueAtTime(f, t);
    if (o.to) osc.frequency.exponentialRampToValueAtTime(Math.max(1, o.to), t + (o.glide ?? dur));
    if (o.det) osc.detune.value = o.det;
    if (o.vib) { const l = ac.createOscillator(), lg = ac.createGain(); l.frequency.value = o.vib.rate ?? 5.5; lg.gain.value = f * (o.vib.depth ?? 0.006); l.connect(lg); lg.connect(osc.frequency); l.start(t); l.stop(t + dur + 0.05); }
    let node = osc;
    if (o.lp) { const f2 = ac.createBiquadFilter(); f2.type = 'lowpass'; f2.frequency.setValueAtTime(o.lp, t); f2.Q.value = o.q ?? 0.7; if (o.lpTo) f2.frequency.exponentialRampToValueAtTime(o.lpTo, t + (o.lpGlide ?? dur)); node.connect(f2); node = f2; }
    if (o.hp) { const f3 = ac.createBiquadFilter(); f3.type = 'highpass'; f3.frequency.value = o.hp; node.connect(f3); node = f3; }
    const g = ac.createGain(); node.connect(g); out(g, dest, o.pan);
    const a = o.a ?? 0.005;
    g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(peak, t + a);
    if (o.hold) g.gain.setValueAtTime(peak, t + a + o.hold);
    g.gain.exponentialRampToValueAtTime(0.0001, t + Math.max(dur, a + (o.hold || 0) + 0.01));
    osc.start(t); osc.stop(t + dur + 0.1);
    return osc;
  };
  /** filtered noise voice. o: type ('bandpass'|'lowpass'|'highpass'), f, to, q, a, hold, swell, pan */
  const noise = (dest, t, dur, peak, o = {}) => {
    const src = ac.createBufferSource(); src.buffer = nb; src.loop = true; if (o.rate) src.playbackRate.value = o.rate;
    const f = ac.createBiquadFilter(); f.type = o.type || 'bandpass'; f.frequency.setValueAtTime(o.f || 1000, t); f.Q.value = o.q ?? 1;
    if (o.to) f.frequency.exponentialRampToValueAtTime(o.to, t + dur);
    const g = ac.createGain(); src.connect(f); f.connect(g); out(g, dest, o.pan);
    g.gain.setValueAtTime(0.0001, t);
    if (o.swell) { g.gain.exponentialRampToValueAtTime(peak, t + dur * 0.92); g.gain.linearRampToValueAtTime(0.0001, t + dur); }
    else { g.gain.linearRampToValueAtTime(peak, t + (o.a ?? 0.003)); if (o.hold) g.gain.setValueAtTime(peak, t + (o.a ?? 0.003) + o.hold); g.gain.exponentialRampToValueAtTime(0.0001, t + dur); }
    src.start(t, rnd() * 1.5); src.stop(t + dur + 0.05);
    return g;
  };
  const fm = (dest, f, t, dur, peak, ratio, index, pan = 0, a = 0.004) => {
    const car = ac.createOscillator(), mod = ac.createOscillator(), mg = ac.createGain(), g = ac.createGain();
    car.frequency.value = f; mod.frequency.value = f * ratio; mg.gain.setValueAtTime(f * index, t); mg.gain.exponentialRampToValueAtTime(Math.max(0.01, f * index * 0.02), t + dur);
    mod.connect(mg); mg.connect(car.frequency); car.connect(g); out(g, dest, pan);
    g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(peak, t + a); g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
    car.start(t); mod.start(t); car.stop(t + dur + 0.05); mod.stop(t + dur + 0.05);
  };

  const bpm = FILM.bpm, beat = 60 / bpm, bar = beat * 4;
  const A = {
    ac, music, sfx, tone, noise, fm, midi, mtof, chord, bpm, beat, bar, dur: DUR,
    b: (n) => n * beat, /** bars+beats -> seconds: A.at(2, 1.5) */ at: (barN, beatN = 0) => barN * bar + beatN * beat,
    rnd,

    // ---------------- drums (music bus)
    kick(t, v = 1, o = {}) { tone(music, 'sine', o.f0 ?? 155, t, o.len ?? 0.38, 0.95 * v, { to: o.f1 ?? 43, glide: 0.11 }); tone(music, 'triangle', 90, t, 0.06, 0.25 * v, { to: 50, glide: 0.05 }); noise(music, t, 0.018, 0.22 * v, { type: 'highpass', f: 3500 }); },
    snare(t, v = 1) { tone(music, 'triangle', 205, t, 0.12, 0.3 * v, { to: 150, glide: 0.08 }); noise(music, t, 0.2, 0.34 * v, { type: 'highpass', f: 1400, pan: 0.04 }); noise(music, t, 0.09, 0.2 * v, { f: 2600, q: 0.8 }); },
    clap(t, v = 1) { for (let k = 0; k < 3; k++) noise(music, t + k * 0.011, 0.13 + k * 0.035, 0.3 * v * (k === 2 ? 1 : 0.6), { f: 1500, q: 0.9, pan: 0.06 }); },
    hat(t, v = 1, open = false, pan = 0.22) { noise(music, t, open ? 0.26 : 0.045, (open ? 0.07 : 0.06) * v, { type: 'highpass', f: open ? 7000 : 8500, pan }); },
    shaker(t, v = 1, pan = -0.3) { noise(music, t, 0.07, 0.035 * v, { type: 'highpass', f: 6000, a: 0.02, pan }); },
    tom(t, m = 'A2', v = 1) { tone(music, 'sine', mtof(m) * 1.6, t, 0.35, 0.5 * v, { to: mtof(m), glide: 0.18 }); },
    crash(t, v = 1) { noise(music, t, 1.6, 0.09 * v, { type: 'highpass', f: 5200 }); noise(music, t, 0.5, 0.06 * v, { f: 3000, q: 0.5 }); },

    // ---------------- tonal (music bus)
    /** bass(t, note, dur, v, {type: 'saw'|'square'|'sine', cutoff, glideTo}) */
    bass(t, n, dur, v = 1, o = {}) {
      const f = mtof(n), type = o.type === 'square' ? 'square' : o.type === 'sine' ? 'sine' : 'sawtooth';
      tone(music, type, f, t, dur, 0.16 * v, { lp: o.cutoff ?? 650, q: o.q ?? 3, a: 0.01, hold: Math.max(0, dur - 0.08), to: o.glideTo ? mtof(o.glideTo) : undefined, glide: o.glide });
      tone(music, 'sine', f / 2, t, dur, 0.22 * v, { a: 0.01, hold: Math.max(0, dur - 0.08) });
    },
    sub(t, n, dur, v = 1) { tone(music, 'sine', mtof(n), t, dur, 0.3 * v, { a: 0.02, hold: Math.max(0, dur - 0.1) }); },
    /** pad(t, notes[], dur, v, {cutoff, attack, width, bright}) — lush detuned saws */
    pad(t, notes, dur, v = 1, o = {}) {
      const a = o.attack ?? 0.35, per = 0.11 * v / notes.length;
      notes.forEach((n, i) => [-8, 8].forEach((det) => tone(music, 'sawtooth', mtof(n), t, dur + 0.3, per, { det: det + i * 1.5, lp: o.cutoff ?? 1600, lpTo: o.cutoffTo, a, hold: Math.max(0, dur - a - 0.2), pan: det < 0 ? -(o.width ?? 0.45) : (o.width ?? 0.45) })));
    },
    /** soft electric-piano chord */
    keys(t, notes, dur, v = 1) { notes.forEach((n, i) => { fm(music, mtof(n), t + i * 0.006, dur, 0.06 * v, 1, 1.2, (i - notes.length / 2) * 0.12, 0.006); tone(music, 'sine', mtof(n), t, dur, 0.04 * v, { a: 0.01 }); }); },
    pluck(t, n, dur = 0.4, v = 1, o = {}) { const f = mtof(n); tone(music, o.type || 'sawtooth', f, t, dur, 0.09 * v, { lp: o.bright ?? 3200, lpTo: 300, lpGlide: dur * 0.8, a: 0.002, pan: o.pan }); tone(music, 'sine', f, t, dur, 0.05 * v, { a: 0.002, pan: o.pan }); },
    bell(t, n, dur = 1.6, v = 1, pan = 0) { fm(music, mtof(n), t, dur, 0.09 * v, 3.5, 2.2, pan); tone(music, 'sine', mtof(n), t, dur * 0.8, 0.04 * v, { a: 0.01, pan }); },
    /** lead(t, note, dur, v, {type, vib, glideTo, cutoff}) */
    lead(t, n, dur, v = 1, o = {}) { const f = mtof(n); tone(music, o.type || 'square', f, t, dur, 0.07 * v, { lp: o.cutoff ?? 2600, a: 0.012, hold: Math.max(0, dur - 0.1), vib: o.vib === false ? null : { rate: 5.2, depth: 0.005 }, to: o.glideTo ? mtof(o.glideTo) : undefined, glide: o.glide ?? 0.08, pan: o.pan }); tone(music, 'sawtooth', f * 1.003, t, dur, 0.03 * v, { lp: 1800, a: 0.02, hold: Math.max(0, dur - 0.1), pan: -(o.pan || 0), to: o.glideTo ? mtof(o.glideTo) * 1.003 : undefined, glide: o.glide ?? 0.08 }); },
    /** arp(t0, notes[], stepSec, dur, v): cycles through notes until t0+dur */
    arp(t0, notes, step, dur, v = 1, o = {}) { let i = 0; for (let t = t0; t < t0 + dur - 1e-6; t += step, i++) A.pluck(t, notes[i % notes.length] + (o.octaves && Math.floor(i / notes.length) % 2 ? 12 : 0), step * 1.6, v, { pan: i % 2 ? 0.3 : -0.3, bright: o.bright }); },
    /** long cinematic drone (root + fifth), for tension beds */
    drone(t, n, dur, v = 1) { tone(music, 'sawtooth', mtof(n), t, dur, 0.05 * v, { lp: 500, a: Math.min(1.5, dur / 3), hold: dur * 0.5, det: -6 }); tone(music, 'sawtooth', mtof(midi(n) + 7), t, dur, 0.035 * v, { lp: 450, a: Math.min(1.5, dur / 3), hold: dur * 0.5, det: 6 }); tone(music, 'sine', mtof(midi(n) - 12), t, dur, 0.12 * v, { a: 1, hold: dur * 0.6 }); },

    // ---------------- sfx (sfx bus) — sync these to the picture
    whoosh(t, dur = 0.5, v = 1, up = true) { noise(sfx, t, dur, 0.25 * v, { f: up ? 350 : 5000, to: up ? 6500 : 260, q: 1.3, swell: true }); },
    /** riser(t, dur, v): tension build ending exactly at t+dur (put the drop there) */
    riser(t, dur = 2, v = 1) { noise(sfx, t, dur, 0.22 * v, { f: 250, to: 9000, q: 1.1, swell: true }); tone(sfx, 'sawtooth', 110, t, dur, 0.035 * v, { to: 880, glide: dur, a: dur * 0.8, lp: 2400 }); tone(sfx, 'sine', 220, t, dur, 0.05 * v, { to: 1760, glide: dur, a: dur * 0.85 }); },
    downer(t, dur = 1, v = 1) { noise(sfx, t, dur, 0.18 * v, { f: 6000, to: 200, q: 1.1 }); tone(sfx, 'sine', 900, t, dur, 0.06 * v, { to: 80, glide: dur }); },
    impact(t, v = 1) { tone(sfx, 'sine', 70, t, 1.1, 0.75 * v, { to: 32, glide: 0.9 }); noise(sfx, t, 0.35, 0.3 * v, { type: 'lowpass', f: 1400 }); noise(sfx, t, 0.9, 0.08 * v, { type: 'highpass', f: 4000 }); A.duck(t, 0.5, 0.65); },
    boom(t, v = 1) { tone(sfx, 'sine', 55, t, 2.2, 0.8 * v, { to: 28, glide: 1.8, a: 0.004 }); noise(sfx, t, 1.4, 0.16 * v, { type: 'lowpass', f: 500, to: 120 }); A.duck(t, 0.9, 0.7); },
    hit(t, v = 1) { tone(sfx, 'square', 120, t, 0.25, 0.14 * v, { to: 60, glide: 0.2, lp: 1800 }); noise(sfx, t, 0.22, 0.26 * v, { f: 1800, q: 0.7 }); tone(sfx, 'sine', 60, t, 0.5, 0.45 * v, { to: 38, glide: 0.4 }); },
    tick(t, v = 1, f = 2800, pan = 0) { noise(sfx, t, 0.03, 0.12 * v, { f, q: 2.5, pan }); tone(sfx, 'sine', f * 0.7, t, 0.025, 0.05 * v, { pan }); },
    click(t, v = 1) { noise(sfx, t, 0.012, 0.2 * v, { f: 3600, q: 3 }); tone(sfx, 'sine', 1800, t, 0.018, 0.08 * v); },
    type(t, v = 1, pan = 0) { noise(sfx, t, 0.02, 0.1 * v * (0.8 + rnd() * 0.4), { f: 2400 + rnd() * 1400, q: 2, pan }); tone(sfx, 'sine', 180 + rnd() * 60, t, 0.02, 0.05 * v, { pan }); },
    pop(t, v = 1, pitch = 1) { tone(sfx, 'sine', 380 * pitch, t, 0.12, 0.3 * v, { to: 900 * pitch, glide: 0.05 }); noise(sfx, t, 0.02, 0.08 * v, { f: 2000 }); },
    blip(t, n = 'E6', v = 1, pan = 0) { tone(sfx, 'square', mtof(n), t, 0.09, 0.05 * v, { lp: 4000, pan }); tone(sfx, 'sine', mtof(n), t, 0.12, 0.08 * v, { pan }); },
    notify(t, v = 1) { A.bellFx(t, 'E6', 0.9, v * 0.9); A.bellFx(t + 0.09, 'B6', 1.1, v); },
    bellFx(t, n, dur = 1, v = 1, pan = 0) { fm(sfx, mtof(n), t, dur, 0.08 * v, 3.5, 2, pan); tone(sfx, 'sine', mtof(n), t, dur * 0.8, 0.05 * v, { pan }); },
    sparkle(t, v = 1) { [0, 0.05, 0.11, 0.18].forEach((d, i) => A.bellFx(t + d, 88 + [0, 4, 7, 12][i], 0.6, 0.35 * v, (i - 1.5) * 0.4)); },
    chirp(t, f0, f1, dur = 0.15, v = 1, pan = 0) { tone(sfx, 'sine', f0, t, dur, 0.12 * v, { to: f1, glide: dur * 0.8, a: 0.01, pan }); tone(sfx, 'triangle', f0 * 2, t, dur * 0.8, 0.03 * v, { to: f1 * 2, glide: dur * 0.8, a: 0.01, pan }); },
    glitch(t, dur = 0.25, v = 1) { for (let k = 0; t + k * 0.03 < t + dur; k++) { tone(sfx, 'square', 200 + rnd() * 2200, t + k * 0.03, 0.028, 0.05 * v, { lp: 5000, pan: rnd() * 1.4 - 0.7 }); } noise(sfx, t, dur, 0.05 * v, { type: 'highpass', f: 3000 }); },
    swipe(t, v = 1, dir = 1) { noise(sfx, t, 0.22, 0.16 * v, { f: dir > 0 ? 900 : 4000, to: dir > 0 ? 4000 : 900, q: 1.2, swell: true, pan: dir * 0.3 }); },
    cash(t, v = 1) { A.click(t, v); A.bellFx(t + 0.03, 'C7', 0.7, v * 0.8, 0.2); A.bellFx(t + 0.1, 'E7', 0.9, v * 0.7, -0.2); },

    // ---------------- mix controls
    /** duck the music bus (sidechain feel) at t for dur seconds by depth 0..1 */
    duck(t, dur = 0.25, depth = 0.5) { duckEvents.push([t, dur, depth]); },
    /** sweep the music low-pass from Hz to Hz between t0 and t1 (muffled -> open for builds, reverse for drops) */
    sweep(t0, t1, from, to) { musicLP.frequency.setValueAtTime(from, t0); musicLP.frequency.exponentialRampToValueAtTime(to, t1); },
    /** music bus volume from time t (ramped). Calls may come in any order; they're applied sorted by time. */
    level(t, v, ramp = 0.02) { levelEvents.push([t, v, ramp]); },
    /** true silence from t0 to t1 — music, sfx AND reverb tails. Sounds scheduled exactly at t1 play normally. */
    silence(t0, t1, fade = 0.03) { silenceEvents.push([t0, t1, fade]); },
    /** reverb send amount (default 0.2) */
    reverb(v) { verb.gain.value = v; },

    // ---------------- sequencing
    /** pattern(t0, 'x...x...x..xx...', fn, repeat=1, step=beat/4): fn(t, i, char) for each non-'.' step */
    pattern(t0, str, fn, repeat = 1, step = beat / 4) { const s = str.replace(/\s/g, ''); for (let r = 0; r < repeat; r++) for (let i = 0; i < s.length; i++) if (s[i] !== '.') fn(t0 + (r * s.length + i) * step, r * s.length + i, s[i]); },
    /** progression(t0, ['Am', 'F', 'C', 'G'], beatsEach, fn(notes, t, i, name), oct) */
    progression(t0, names, beatsEach, fn, oct = 4) { names.forEach((nm, i) => fn(chord(nm, oct), t0 + i * beatsEach * beat, i, nm)); },
    /** every(t0, t1, step, fn(t, i)) */
    every(t0, t1, step, fn) { let i = 0; for (let t = t0; t < t1 - 1e-6; t += step) fn(t, i++); },
  };
  window.score(A);
  // apply level automation in time order (offline scheduling can't read back current values)
  levelEvents.sort((a, b) => a[0] - b[0]).reduce((prev, [t, v, ramp]) => { musicIn.gain.setValueAtTime(prev, t); musicIn.gain.linearRampToValueAtTime(v, t + ramp); return v; }, 1);
  // ducks: merge every duck into one envelope (overlapping ducks take the deepest dip), 400 points/s
  if (duckEvents.length) {
    const rate = 400, n = Math.max(2, Math.ceil(DUR * rate)), env = new Float32Array(n).fill(1);
    for (const [t, dur, depth] of duckEvents) {
      const i0 = Math.max(0, Math.floor(t * rate)), i1 = Math.min(n - 1, Math.ceil((t + dur) * rate));
      for (let i = i0; i <= i1; i++) { const x = i / rate - t, g = x < 0.01 ? 1 - depth * clamp(x / 0.01) : 1 - depth * (1 - clamp((x - 0.01) / Math.max(0.01, dur - 0.01))); if (g < env[i]) env[i] = g; }
    }
    musicDuck.gain.setValueCurveAtTime(env, 0, DUR);
  }
  silenceEvents.sort((a, b) => a[0] - b[0]).forEach(([t0, t1, f]) => {
    const g = master.gain, base = 0.85;
    g.setValueAtTime(base, Math.max(0, t0 - f)); g.linearRampToValueAtTime(0.0001, t0);
    g.setValueAtTime(0.0001, Math.max(t0, t1 - 0.004)); g.linearRampToValueAtTime(base, t1);
  });
  const buf = await ac.startRendering();
  return [buf.getChannelData(0), buf.getChannelData(1)];
}

// ---------------------------------------------------------------- mastering: BS.1770-4 loudness + true-peak limiter
function kWeight(x) {
  const y = new Float32Array(x.length); let x1 = 0, x2 = 0, y1 = 0, y2 = 0;
  const b = [1.53512485958697, -2.69169618940638, 1.19839281085285], a = [-1.69065929318241, 0.73248077421585];
  for (let i = 0; i < x.length; i++) { const v = b[0] * x[i] + b[1] * x1 + b[2] * x2 - a[0] * y1 - a[1] * y2; x2 = x1; x1 = x[i]; y2 = y1; y1 = v; y[i] = v; }
  const z = new Float32Array(x.length); x1 = x2 = y1 = y2 = 0;
  const b2 = [1, -2, 1], a2 = [-1.99004745483398, 0.99007225036621];
  for (let i = 0; i < y.length; i++) { const v = b2[0] * y[i] + b2[1] * x1 + b2[2] * x2 - a2[0] * y1 - a2[1] * y2; x2 = x1; x1 = y[i]; y2 = y1; y1 = v; z[i] = v; }
  return z;
}
function lufs(L, R) {
  const kl = kWeight(L), kr = kWeight(R), blk = Math.round(0.4 * SR), hop = Math.round(0.1 * SR), ms = [];
  for (let s = 0; s + blk <= kl.length; s += hop) { let a = 0; for (let i = s; i < s + blk; i++) a += kl[i] * kl[i] + kr[i] * kr[i]; ms.push(a / blk); }
  const ld = (m) => -0.691 + 10 * Math.log10(m + 1e-12);
  let g = ms.filter((m) => ld(m) > -70); if (!g.length) return -70;
  const rel = ld(g.reduce((a, b) => a + b, 0) / g.length) - 10;
  g = g.filter((m) => ld(m) > rel);
  return ld(g.reduce((a, b) => a + b, 0) / g.length);
}
const OS_TAPS = (() => { const taps = []; for (let ph = 1; ph < 4; ph++) { const h = []; let s = 0; for (let k = -8; k < 8; k++) { const t = (k + ph / 4), w = 0.5 + 0.5 * Math.cos(Math.PI * t / 8), v = t === 0 ? 1 : Math.sin(Math.PI * t) / (Math.PI * t) * w; h.push(v); s += v; } taps.push(h.map((v) => v / s)); } return taps; })();
function truePeakAbs(x) {
  const out = new Float32Array(x.length);
  for (let i = 0; i < x.length; i++) { let m = Math.abs(x[i]); for (let p = 0; p < 3; p++) { let v = 0; const h = OS_TAPS[p]; for (let k = -8; k < 8; k++) { const j = i - k; if (j >= 0 && j < x.length) v += x[j] * h[k + 8]; } const a = Math.abs(v); if (a > m) m = a; } out[i] = m; }
  return out;
}
function limit(L, R, ceilDb) {
  const ceil = Math.pow(10, ceilDb / 20), look = Math.round(0.003 * SR), rel = Math.exp(-1 / (0.08 * SR)), pl = truePeakAbs(L), pr = truePeakAbs(R), n = L.length;
  const need = new Float32Array(n); for (let i = 0; i < n; i++) { const pk = Math.max(pl[i], pr[i]); need[i] = pk > ceil ? ceil / pk : 1; }
  const gmin = new Float32Array(n); for (let i = 0; i < n; i++) { let m = 1; for (let j = i; j < Math.min(n, i + look); j++) if (need[j] < m) m = need[j]; gmin[i] = m; }
  let g = 1; for (let i = 0; i < n; i++) { g = gmin[i] < g ? gmin[i] : gmin[i] - (gmin[i] - g) * rel; L[i] *= g; R[i] *= g; }
}
function wavFloat32(L, R) {
  const n = L.length, dataBytes = n * 8, buf = new ArrayBuffer(44 + dataBytes), v = new DataView(buf), w = (o, s) => { for (let i = 0; i < s.length; i++) v.setUint8(o + i, s.charCodeAt(i)); };
  w(0, 'RIFF'); v.setUint32(4, 36 + dataBytes, true); w(8, 'WAVE'); w(12, 'fmt '); v.setUint32(16, 16, true); v.setUint16(20, 3, true); v.setUint16(22, 2, true);
  v.setUint32(24, SR, true); v.setUint32(28, SR * 8, true); v.setUint16(32, 8, true); v.setUint16(34, 32, true); w(36, 'data'); v.setUint32(40, dataBytes, true);
  let o = 44; for (let i = 0; i < n; i++) { v.setFloat32(o, L[i], true); v.setFloat32(o + 4, R[i], true); o += 8; }
  return new Uint8Array(buf);
}
/** -> { base64, lufs, peak } or null when the film has no score */
async function audioWav() {
  const r = await renderAudio(); if (!r) return null;
  let [L, R] = r; L = Float32Array.from(L); R = Float32Array.from(R);
  const target = FILM.lufs ?? -14, passes = [];
  for (let it = 0; it < 4; it++) {
    const lu = lufs(L, R); passes.push(lu);
    if (lu <= -69) break;                                 // silent score
    if (Math.abs(lu - target) < 0.1 && it > 0) break;
    const gain = Math.pow(10, (target - lu) / 20); for (let i = 0; i < L.length; i++) { L[i] *= gain; R[i] *= gain; }
    limit(L, R, -1.5);
  }
  // 10 ms fade-in / 30 ms fade-out: no clicks at the edges
  const fi = Math.round(0.01 * SR), fo = Math.round(0.03 * SR);
  for (let i = 0; i < fi; i++) { L[i] *= i / fi; R[i] *= i / fi; }
  for (let i = 0; i < fo; i++) { const k = L.length - 1 - i; L[k] *= i / fo; R[k] *= i / fo; }
  // level timeline: RMS dBFS per 0.25 s window (lets QC check contrast and silences)
  const win = Math.round(0.25 * SR), timeline = [];
  for (let s0 = 0; s0 < L.length; s0 += win) { let a = 0, n = 0; for (let i = s0; i < Math.min(L.length, s0 + win); i++) { a += L[i] * L[i] + R[i] * R[i]; n += 2; } timeline.push(Math.round(10 * Math.log10(a / n + 1e-12))); }
  const bytes = wavFloat32(L, R); let s = ''; const CH = 0x8000;
  for (let i = 0; i < bytes.length; i += CH) s += String.fromCharCode.apply(null, bytes.subarray(i, i + CH));
  // loudest hits: 50 ms RMS windows, top 3 at least 0.4 s apart (the timeline's 0.25 s windows under-read short hits)
  const hw = Math.round(0.05 * SR), st = [];
  for (let s0 = 0; s0 + hw <= L.length; s0 += hw) { let a = 0; for (let i = s0; i < s0 + hw; i++) a += L[i] * L[i] + R[i] * R[i]; st.push([s0 / SR, 10 * Math.log10(a / (2 * hw) + 1e-12)]); }
  const hits = [];
  for (const [t, db] of st.slice().sort((x, y) => y[1] - x[1])) { if (hits.length === 3) break; if (hits.every((h) => Math.abs(h.t - t) >= 0.4)) hits.push({ t: +t.toFixed(2), db: +db.toFixed(1) }); }
  // sections: loudness between the film's own timing marks (the S object in scenes.js), so QC can check
  // the dip before the drop and the drop itself directly, whatever the tempo
  const sections = [];
  try {
    const M = (typeof S !== 'undefined' && S && typeof S === 'object') ? S : null, marks = new Map();
    if (M) for (const [k, v] of Object.entries(M)) if (typeof v === 'number' && isFinite(v) && v >= 0 && v < DUR - 0.05) { const key = Math.round(v * 100) / 100; marks.set(key, (marks.has(key) ? marks.get(key) + '/' : '') + k); }
    if (marks.size && !marks.has(0)) marks.set(0, 'start');
    const ts = [...marks.keys()].sort((x, y) => x - y);
    ts.forEach((t0, i) => {
      const t1 = i + 1 < ts.length ? ts[i + 1] : DUR, a0 = Math.round(t0 * SR), a1 = Math.min(L.length, Math.round(t1 * SR));
      if (a1 - a0 < SR * 0.02) return;
      let a = 0; for (let j = a0; j < a1; j++) a += L[j] * L[j] + R[j] * R[j];
      sections.push({ name: marks.get(t0), t0, db: +(10 * Math.log10(a / (2 * (a1 - a0)) + 1e-12)).toFixed(1) });
    });
  } catch { /* no S: skip */ }
  for (const h of hits) { const m = sections.filter((x) => x.t0 <= h.t + 0.01 && h.t - x.t0 < BEAT).pop(); if (m) h.near = `${m.name} +${Math.max(0, h.t - m.t0).toFixed(2)} s`; }
  return { base64: btoa(s), lufs: lufs(L, R), passes, timeline, hits, sections };
}
window.audioWav = audioWav;


----- carried file: engine/film.html (sha256 f863ecd21597a6e414c499d4008c715a64ed5cb661754581b5cb21310f4f9436) -----
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Motion Director film</title>
<style>
  html, body { margin: 0; background: #111; color: #ddd; font: 13px/1.4 -apple-system, system-ui, sans-serif; }
  #wrap { display: flex; flex-direction: column; align-items: center; gap: 8px; padding: 12px; }
  canvas { display: block; max-width: 96vw; max-height: 86vh; width: auto; height: auto; box-shadow: 0 8px 40px rgba(0,0,0,.5); }
  #ui { display: flex; gap: 12px; align-items: center; width: min(96vw, 900px); }
  #ui input { flex: 1; }
  body.render #ui, body.render #wrap { padding: 0; }
  body.render #ui { display: none; }
  body.render canvas { max-width: none; max-height: none; box-shadow: none; }
</style>
</head>
<body>
<div id="wrap">
  <canvas id="c"></canvas>
  <div id="ui"><button id="play">play</button><input id="scrub" type="range" min="0" value="0"><span id="fn">0</span></div>
</div>
<!-- order matters: config -> engine -> audio engine -> the film -->
<script src="film/config.js"></script>
<script src="engine/motion.js"></script>
<script src="engine/audio.js"></script>
<script src="film/scenes.js"></script>
<script src="film/score.js"></script>
<script>
  // Preview controls only. The renderer never uses real time; frames are pure functions of n.
  if (new URLSearchParams(location.search).has('render')) document.body.classList.add('render');
  window.__reelReady.then(() => {
    if (document.body.classList.contains('render')) return;
    const scrub = document.getElementById('scrub'), fn = document.getElementById('fn'), btn = document.getElementById('play');
    scrub.max = FRAMES - 1;
    const show = (n) => { window.__reel.renderFrame(n); scrub.value = n; fn.textContent = n + ' / ' + (n / FPS).toFixed(2) + 's'; };
    scrub.oninput = () => show(+scrub.value);
    let playing = false, n = 0, t0 = 0;
    btn.onclick = () => { playing = !playing; btn.textContent = playing ? 'pause' : 'play'; t0 = performance.now() - n / FPS * 1000; if (playing) requestAnimationFrame(step); };
    function step(now) { if (!playing) return; n = Math.floor((now - t0) / 1000 * FPS) % FRAMES; show(n); requestAnimationFrame(step); }
    show(0);
  }).catch((e) => { document.body.insertAdjacentHTML('beforeend', '<pre style="color:#f66;padding:12px">' + e.stack + '</pre>'); });
</script>
</body>
</html>


----- carried file: engine/fonts/BigShoulders-OFL.txt (sha256 fbc746aabf0eb1847dfd92e2efc4596d79fa897d60b8e64062a22f585508fb3f) -----
Copyright 2019 The Big Shoulders Project Authors (https://github.com/xotypeco/big_shoulders)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


----- carried file: engine/fonts/Boldonse-OFL.txt (sha256 45cc82ab4032273c0924025ffcf8f0665a68e1a5955e3f7247e5daf1deeb1326) -----
Copyright 2024 The Boldonse Project Authors (https://github.com/googlefonts/boldonse)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


----- carried file: engine/fonts/BricolageGrotesque-OFL.txt (sha256 0e4f4eb8534bc66a76aca13dd19c1f9731b2008866b29ccff182b764649df9b4) -----
Copyright 2022 The Bricolage Grotesque Project Authors (https://github.com/ateliertriay/bricolage)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


----- carried file: engine/fonts/FONTS.md (sha256 613f179328790ebe07e045d4840d2fd4ccdeed63313c2c86bf411e5532b62f84) -----
# Bundled fonts

All fonts here are licensed under the SIL Open Font License 1.1 (OFL). The OFL allows bundling, embedding and redistribution with software, but not selling the fonts on their own. The license text for each family is in the matching `*-OFL.txt` file. Instrument Serif is covered by the same OFL 1.1 terms as Instrument Sans (Copyright 2022 The Instrument Serif Project Authors).

| Family | Files | Use |
|---|---|---|
| Bricolage Grotesque | Regular, Bold | modern grotesque, the default |
| Instrument Serif | Regular, Italic | elegant editorial serif |
| Instrument Sans | Regular, Bold | clean UI sans |
| Outfit | Regular, Bold | geometric sans for explainers |
| Big Shoulders | Regular, Bold | condensed display, trailers |
| Boldonse | Regular | ultra-heavy display, slams |
| Gloock | Regular | display serif, cinematic |
| Geist Mono | Regular, Bold | numbers, labels, code |
| Tektur | Medium | techno display, neon |
| Nothing You Could Do | Regular | handwriting |


----- carried file: engine/fonts/GeistMono-OFL.txt (sha256 6a873c900f584109b13ae0aaf81d6e3cf0a68751a216b03f7b6c68d547057bb4) -----
Copyright 2024 The Geist Project Authors (https://github.com/vercel/geist-font.git)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


----- carried file: engine/fonts/Gloock-OFL.txt (sha256 c0a3f3125ac491ef3d1f09f401be4834c646562f647e44f2bcbc49f0466c656d) -----
Copyright 2022 The Gloock Project Authors (https://github.com/duartp/gloock)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


----- carried file: engine/fonts/InstrumentSans-OFL.txt (sha256 bf4dc6d13a8cccd4807133c77a1ee9619a16b92cb23322258725ab6731c2f6e5) -----
Copyright 2022 The Instrument Sans Project Authors (https://github.com/Instrument/instrument-sans)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


----- carried file: engine/fonts/NothingYouCouldDo-OFL.txt (sha256 7c2a6970584ddad04919816163746f83b378078015899b18468b40f05e9ce128) -----
Copyright (c) 2010, Kimberly Geswein (kimberlygeswein.com)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


----- carried file: engine/fonts/Outfit-OFL.txt (sha256 1945b62cd76da9a3051a1660dde72afaa64ffc2666d30e7a78356d651653ba2f) -----
Copyright 2021 The Outfit Project Authors (https://github.com/Outfitio/Outfit-Fonts)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


----- carried file: engine/fonts/Tektur-OFL.txt (sha256 3f1466cb5438f31782eeb6e895f3a655bc4d090e24263e331f555357d1cb734e) -----
Copyright 2023 The Tektur Project Authors (https://www.github.com/hyvyys/Tektur)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.


[not carried, too large for guide cap: engine/motion.js sha256 3767a6f0d17fd5b2e5d9f8cb3edf4bb70963e0653989d2c5b31422ae4c5c8eb5]

----- carried file: engine/new.mjs (sha256 ac398a8f0161d5bbe3861c75ae13a18da74f4dafab0de87e694638cd59514ab9) -----
#!/usr/bin/env node
// new.mjs — create a new Motion Director video project (a self-contained folder you can preview and re-render).
//   node new.mjs --title "Launch day" --format vertical --seconds 15 --style kinetic [--bpm 120] [--fps 30] [--dir <parent>]
// Prints JSON: { dir, w, h, fps, seconds, style }.
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const ENGINE = path.dirname(fileURLToPath(import.meta.url));
const argv = process.argv.slice(2), arg = (k, d) => { const i = argv.indexOf('--' + k); return i >= 0 && argv[i + 1] && !argv[i + 1].startsWith('--') ? argv[i + 1] : d; };

const FORMATS = { vertical: [1080, 1920], landscape: [1920, 1080], square: [1080, 1080], portrait: [1080, 1350] };
const STYLE_DEFAULTS = {
  kinetic: { fps: 30, bg: '#0d0d0d', grain: 0.06, vignette: 0, twos: false, bpm: 124, font: 'Bricolage Grotesque' },
  motion:  { fps: 30, bg: '#f4f1ea', grain: 0, vignette: 0, twos: false, bpm: 110, font: 'Outfit' },
  neon:    { fps: 30, bg: '#05050a', grain: 0.1, vignette: 0.45, twos: false, bpm: 128, font: 'Tektur' },
  ink:     { fps: 24, bg: '#e9e5da', grain: 0.35, vignette: 0.15, twos: true, bpm: 100, font: 'Instrument Serif' },
};
const title = arg('title', 'Untitled');
const format = arg('format', 'vertical');
const style = arg('style', 'kinetic');
if (!FORMATS[format]) { console.error('format must be one of: ' + Object.keys(FORMATS).join(', ')); process.exit(1); }
if (!STYLE_DEFAULTS[style]) { console.error('style must be one of: ' + Object.keys(STYLE_DEFAULTS).join(', ')); process.exit(1); }
const sd = STYLE_DEFAULTS[style];
const seconds = Math.max(3, Math.min(60, +arg('seconds', 15)));
const fps = +arg('fps', sd.fps), bpm = +arg('bpm', sd.bpm);
const [w, h] = FORMATS[format];

const desktop = path.join(os.homedir(), 'Desktop');
const parent = arg('dir', path.join(fs.existsSync(desktop) ? desktop : os.homedir(), 'Motion Director Videos'));
const slug = title.toLowerCase().normalize('NFKD').replace(/[^\w\s-]/g, '').trim().replace(/[\s_]+/g, '-').replace(/-+/g, '-').slice(0, 48) || 'video';
let dir = path.join(parent, slug), k = 2;
while (fs.existsSync(dir)) dir = path.join(parent, `${slug}-${k++}`);

fs.mkdirSync(path.join(dir, 'film'), { recursive: true });
fs.mkdirSync(path.join(dir, 'engine', 'fonts'), { recursive: true });
fs.copyFileSync(path.join(ENGINE, 'film.html'), path.join(dir, 'film.html'));
for (const f of ['motion.js', 'audio.js']) fs.copyFileSync(path.join(ENGINE, f), path.join(dir, 'engine', f));
for (const f of fs.readdirSync(path.join(ENGINE, 'fonts'))) fs.copyFileSync(path.join(ENGINE, 'fonts', f), path.join(dir, 'engine', 'fonts', f));

const cfg = { title, style, format, w, h, fps, seconds, bpm, bg: sd.bg, grain: sd.grain, vignette: sd.vignette, twos: sd.twos, font: sd.font };
fs.writeFileSync(path.join(dir, 'film', 'config.js'),
  `// Film settings. The engine reads these before anything else.\nwindow.FILM_CONFIG = ${JSON.stringify(cfg, null, 2)};\n`);
// A tiny working placeholder so the project renders before the real film is written.
fs.writeFileSync(path.join(dir, 'film', 'scenes.js'), `'use strict';
// Placeholder — replace with the film. frame(t) draws one frame at time t (seconds).
function frame(t) {
  const u = eOutQuint(seg(t, 0.2, 1.2));
  text(FILM.title, CX, CY, 110 * U, { align: 'center', base: 'middle', color: '#ffffff', alpha: u });
}
`);
fs.writeFileSync(path.join(dir, 'film', 'score.js'), `'use strict';
// Placeholder score — replace with the film's soundtrack. See references/audio.md.
function score(A) {
  A.pad(0, A.chord('Am7', 3), A.dur, 0.6);
}
`);
fs.writeFileSync(path.join(dir, 'README.txt'), `${title}
Made with Motion Director.

Preview:   open film.html in Chrome (scrub / play; no sound in preview).
Re-render: node "${path.join(ENGINE, 'render.mjs')}" "${dir}"
Edit:      film/scenes.js (picture), film/score.js (sound), film/config.js (format, length, colours).
`);
console.log(JSON.stringify({ dir, w, h, fps, seconds, style, bpm }, null, 2));


----- carried file: engine/render.mjs (sha256 4449d14dee04293b37a1c7931418de1bf3364153631cdd5bfc97d46a7fb8f4d7) -----
#!/usr/bin/env node
// render.mjs — render a Motion Director project.
//   node render.mjs <projectDir>              full render -> <projectDir>/<folder-name>.mp4
//   node render.mjs <projectDir> --qc         fast check: 12 frames + contact sheet + audio check -> <projectDir>/qc/
//   node render.mjs <projectDir> --qc --at 0.5,2,4.25    check specific moments (seconds)
// Options: --workers N  --out file.mp4  --open  --no-audio  --crf 17
// Frames are streamed straight into ffmpeg (no temporary PNG files on disk).
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { spawn } from 'node:child_process';
import vm from 'node:vm';
import { once } from 'node:events';
import { pathToFileURL } from 'node:url';
import { loadRuntime } from './runtime.mjs';

const argv = process.argv.slice(2);
const flag = (k) => argv.includes('--' + k);
const opt = (k, d) => { const i = argv.indexOf('--' + k); return i >= 0 && argv[i + 1] && !argv[i + 1].startsWith('--') ? argv[i + 1] : d; };
const positional = argv.filter((a, i) => !a.startsWith('--') && !(i > 0 && argv[i - 1].startsWith('--') && ['workers', 'out', 'crf', 'at'].includes(argv[i - 1].slice(2))));
const proj = path.resolve(positional[0] || '.');
const html = path.join(proj, 'film.html');
if (!fs.existsSync(html)) { console.error(`No film.html in ${proj}`); process.exit(1); }

const { chromium, ffmpeg } = loadRuntime();
const T0 = Date.now();
const errors = [];

// Turn a browser-side exception into one clear line: what, where (film file + line), when, and a
// "did you mean" for misspelled names, instead of a Node stack trace.
async function explain(e, page) {
  const raw = String((e && (e.stack || e.message)) || e).replace(/^(?:(?:page\.evaluate|Error): )+/gm, '');
  const at = (raw.match(/^FILMERR t=([\d.]+)/m) || [])[1];
  const msg = (raw.split('\n').find((l) => l.trim() && !/^FILMERR|^\s+at /.test(l)) || raw.split('\n')[0]).trim();
  const loc = raw.match(/(scenes|score|config)\.js:(\d+)(?::\d+)?/);
  let hint = '';
  const missing = (msg.match(/^ReferenceError: (\S+) is not defined/) || [])[1];
  const member = msg.match(/^TypeError: (?:[\w$.]*\.)?([\w$]+)\.([\w$]+) is not a function/);
  if (member && page) {      // e.g. A.kik(...) → did you mean A.kick?
    let keys = await page.evaluate((o) => { try { const v = (0, eval)(o); return v ? Object.keys(v).concat(Object.getOwnPropertyNames(Object.getPrototypeOf(v) || {})) : []; } catch { return []; } }, member[1]).catch(() => []);
    if (!keys.length) {      // not a global (e.g. the score's A): fall back to the names defined in the engine source
      const src = ['engine/audio.js', 'engine/motion.js'].map((f) => { try { return fs.readFileSync(path.join(proj, f), 'utf8'); } catch { return ''; } }).join('\n');
      const kw = new Set(['if', 'for', 'while', 'switch', 'catch', 'function', 'return', 'else', 'case', 'default', 'try', 'new', 'typeof']);
      keys = [...src.matchAll(/^\s*([A-Za-z_$][\w$]*)\s*(?:\(|:)/gm)].map((m) => m[1]).filter((k) => !kw.has(k));
    }
    const dd = (a, b) => { const m = [...Array(b.length + 1).keys()]; for (let i = 1; i <= a.length; i++) { let p = m[0]; m[0] = i; for (let j = 1; j <= b.length; j++) { const t = m[j]; m[j] = Math.min(m[j] + 1, m[j - 1] + 1, p + (a[i - 1].toLowerCase() === b[j - 1].toLowerCase() ? 0 : 1)); p = t; } } return m[b.length]; };
    const near = [...new Set(keys)].filter((k) => k !== 'constructor' && dd(member[2], k) <= Math.max(2, Math.floor(member[2].length / 3))).sort((a, b) => dd(member[2], a) - dd(member[2], b)).slice(0, 3);
    if (near.length) hint = `  Did you mean: ${near.map((k) => member[1] + '.' + k).join(', ')}? (see references/${member[1] === 'A' ? 'audio' : 'api'}.md)`;
  }
  if (missing && page) {
    // candidate names = identifiers in the engine and film sources that really exist in the page's global scope
    const d = (a, b) => { const m = [...Array(b.length + 1).keys()]; for (let i = 1; i <= a.length; i++) { let p = m[0]; m[0] = i; for (let j = 1; j <= b.length; j++) { const t = m[j]; m[j] = Math.min(m[j] + 1, m[j - 1] + 1, p + (a[i - 1].toLowerCase() === b[j - 1].toLowerCase() ? 0 : 1)); p = t; } } return m[b.length]; };
    const src = ['engine/motion.js', 'engine/audio.js', 'film/scenes.js', 'film/score.js'].map((f) => { try { return fs.readFileSync(path.join(proj, f), 'utf8'); } catch { return ''; } }).join('\n');
    const close = [...new Set(src.match(/\b[A-Za-z_$][\w$]{2,}\b/g) || [])].filter((n) => n !== missing && d(missing, n) <= Math.max(2, Math.floor(missing.length / 3))).sort((a, b) => d(missing, a) - d(missing, b));
    const near = (await page.evaluate((names) => names.filter((n) => { try { return (0, eval)('typeof ' + n) !== 'undefined'; } catch { return false; } }), close).catch(() => [])).slice(0, 3);
    hint = near.length ? `  Did you mean: ${near.join(', ')}? (see references/api.md)` : '  Not an engine function: check references/api.md or define it.';
  }
  return `✗ Film error${at ? ` at t = ${at} s` : ''}${loc ? ` in film/${loc[1]}.js line ${loc[2]}` : ''}: ${msg}${hint ? '\n' + hint : ''}`;
}
// syntax errors: the browser doesn't say where, so parse the film files here to get the line
function syntaxWhere() {
  for (const f of ['film/config.js', 'film/scenes.js', 'film/score.js']) {
    try { new vm.Script(fs.readFileSync(path.join(proj, f), 'utf8'), { filename: f }); }
    catch (e) { if (e instanceof SyntaxError) { const l = String(e.stack).match(new RegExp(f.replace('.', '\\.') + ':(\\d+)')); return `${f}${l ? ' line ' + l[1] : ''}: SyntaxError: ${e.message}`; } }
  }
  return '';
}
let dead = false; const onDie = [];
async function die(e, page) {
  if (dead) return new Promise(() => {});        // parallel workers: report the first error only
  dead = true; console.error(await explain(e, page));
  onDie.forEach((f) => { try { f(); } catch {} });
  await browser.close().catch(() => {}); process.exit(1);
}
const browser = await chromium.launch({ args: ['--force-color-profile=srgb', '--font-render-hinting=none', '--disable-lcd-text'] });

async function openPage() {
  const page = await browser.newPage({ viewport: { width: 640, height: 640 }, deviceScaleFactor: 1 });
  page.on('pageerror', (e) => { const l = String(e.stack || '').match(/(scenes|score|config)\.js:(\d+)/); errors.push(e.message + (l ? ` (film/${l[1]}.js line ${l[2]})` : '')); });
  page.on('console', (m) => { if (m.type() === 'error') errors.push(m.text()); });
  await page.goto(pathToFileURL(html).href + '?render');
  try { await page.evaluate(() => window.__reelReady); }
  catch (e) { const syn = syntaxWhere(); console.error('✗ The film failed to start:\n  ' + (syn || errors.join('\n  ') || (await explain(e, page)).replace(/^✗ /, ''))); await browser.close(); process.exit(1); }
  return page;
}
const page0 = await openPage();
const meta = await page0.evaluate(() => ({ frames: window.__reel.frames, fps: window.__reel.fps, w: window.__reel.w, h: window.__reel.h, seconds: window.__reel.seconds }));
const { frames: F, fps, w: W, h: H } = meta;

// ------------------------------------------------------------------ QC: contact sheet + checks
if (flag('qc')) {
  const qcDir = opt('at') ? path.join(proj, 'qc', 'at') : path.join(proj, 'qc');
  fs.rmSync(qcDir, { recursive: true, force: true }); fs.mkdirSync(qcDir, { recursive: true });
  let list = opt('at') ? opt('at').split(',').map((s) => Math.min(F - 1, Math.max(0, Math.round(parseFloat(s) * fps)))) : null;
  if (!list) {
    // evenly spaced moments (8 when the film names its key moments, else 12) plus the film's own key moments
    // (const QC_AT = [seconds...] in scenes.js, up to 8): at most 16 tiles, so the sheet stays readable
    const keyT = await page0.evaluate(() => (typeof QC_AT !== 'undefined' && Array.isArray(QC_AT)) ? QC_AT : []);
    const n = keyT.length >= 4 ? 8 : 12; list = Array.from({ length: n }, (_, i) => Math.round(i * (F - 1) / (n - 1)));
    for (const kt of keyT.slice(0, 8)) {
      const kf = Math.min(F - 1, Math.max(0, Math.round(kt * fps)));
      if (!list.some((f) => Math.abs(f - kf) <= 2)) list.push(kf);
    }
    list = [...new Set(list)].sort((a, b) => a - b);
  }
  const res = await page0.evaluate(async (list) => {
    const S = window.__safe || null;
    const W = window.__reel.w, H = window.__reel.h, src = document.getElementById('c');
    const cols = W >= H ? 3 : 4, gap = 14, lab = 30, sheetW = 1800;
    const tw = Math.floor((sheetW - gap * (cols + 1)) / cols), th = Math.round(tw * H / W), rows = Math.ceil(list.length / cols);
    const sheet = document.createElement('canvas'); sheet.width = sheetW; sheet.height = gap + rows * (th + lab + gap);
    const g = sheet.getContext('2d'); g.fillStyle = '#1b1b1f'; g.fillRect(0, 0, sheet.width, sheet.height);
    const probe = document.createElement('canvas'); probe.width = 48; probe.height = Math.max(8, Math.round(48 * H / W)); const pg = probe.getContext('2d', { willReadFrequently: true });
    const out = [];
    list.forEach((n, i) => {
      try { window.__reel.renderFrame(n); } catch (e) { throw new Error('FILMERR t=' + (n / window.__reel.fps).toFixed(2) + '\n' + (e.stack || e.message)); }
      const x = gap + (i % cols) * (tw + gap), y = gap + Math.floor(i / cols) * (th + lab + gap);
      g.drawImage(src, x, y + lab, tw, th);
      if (S) { const k = tw / W; g.save(); g.setLineDash([6, 5]); g.strokeStyle = 'rgba(255,60,60,0.55)'; g.lineWidth = 1.5; g.strokeRect(x + S.x0 * k, y + lab + S.y0 * k, (S.x1 - S.x0) * k, (S.y1 - S.y0) * k); g.restore(); }
      g.fillStyle = '#e8e8e8'; g.font = '600 19px system-ui, sans-serif'; g.fillText(`${(n / window.__reel.fps).toFixed(2)}s  ·  #${n}`, x + 2, y + 21);
      pg.drawImage(src, 0, 0, probe.width, probe.height);
      const d = pg.getImageData(0, 0, probe.width, probe.height).data; let s = 0, s2 = 0, c = 0;
      for (let k = 0; k < d.length; k += 4) { const l = 0.2126 * d[k] + 0.7152 * d[k + 1] + 0.0722 * d[k + 2]; s += l; s2 += l * l; c++; }
      const mean = s / c, sd = Math.sqrt(Math.max(0, s2 / c - mean * mean));
      out.push({ n, t: n / window.__reel.fps, png: src.toDataURL('image/png').slice(22), mean, sd });
    });
    return { sheet: sheet.toDataURL('image/png').slice(22), frames: out };
  }, list).catch((e) => die(e, page0));
  fs.writeFileSync(path.join(qcDir, 'sheet.png'), Buffer.from(res.sheet, 'base64'));
  const warn = [];
  for (const f of res.frames) {
    fs.writeFileSync(path.join(qcDir, `t${f.t.toFixed(2).padStart(6, '0')}s.png`), Buffer.from(f.png, 'base64'));
    if (f.sd < 1.5 && f.n > 0 && f.n < F - 1) warn.push(`frame at ${f.t.toFixed(2)}s is a flat colour (blank?)`);
  }
  let audioLine = 'no score';
  if (!flag('no-audio')) {
    try {
      const a = await page0.evaluate(() => window.__reel.audioWav());
      if (a) {
        fs.writeFileSync(path.join(qcDir, 'audio.wav'), Buffer.from(a.base64, 'base64')); audioLine = `ok, ${a.lufs.toFixed(1)} LUFS (target -14)`;
        if (a.sections && a.sections.length) audioLine += '\nsections (between your S marks, dB RMS): ' + a.sections.map((x) => `${x.name} ${x.t0.toFixed(2)}s ${x.db < -60 ? 'silent' : x.db}`).join(' · ');
        if (a.hits && a.hits.length) audioLine += '\nloudest hits (50 ms): ' + a.hits.map((h) => `${h.t.toFixed(2)} s ${h.db} dB${h.near ? ` (${h.near})` : ''}`).join(' · ');
        if (a.timeline) audioLine += '\nlevels (dB RMS per 0.5 s, from 0 s): ' + a.timeline.filter((_, i) => i % 2 === 0).map((v, i) => (i % 4 === 0 ? `| ${i / 2}s ` : '') + Math.max(-60, v)).join(' ');
      }
    } catch (e) { errors.push((await explain(e, page0)).replace(/^✗ Film error/, 'Score error')); audioLine = 'FAILED'; }
  }
  await browser.close();
  console.log(`QC  ${W}x${H} · ${fps} fps · ${meta.seconds.toFixed(2)} s · ${res.frames.length} frames checked in ${((Date.now() - T0) / 1000).toFixed(1)} s`);
  console.log(`sheet: ${path.join(qcDir, 'sheet.png')}`);
  console.log(`frames: ${qcDir}/t*.png`);
  console.log(`audio: ${audioLine}`);
  warn.forEach((w) => console.log('⚠ ' + w));
  if (errors.length) { console.log('✗ errors:\n  ' + [...new Set(errors)].join('\n  ')); process.exit(1); }
  process.exit(0);
}

// ------------------------------------------------------------------ full render
const N = Math.max(1, +opt('workers', Math.min(4, Math.max(1, os.cpus().length - 2))));
const pages = [page0, ...(await Promise.all(Array.from({ length: N - 1 }, openPage)))];
const tmp = path.join(proj, '.motion-director'); fs.mkdirSync(tmp, { recursive: true });
let wav = null;
if (!flag('no-audio')) {
  const a = await page0.evaluate(() => window.__reel.audioWav()).catch((e) => die(e, page0));
  if (a) { wav = path.join(tmp, 'audio.wav'); fs.writeFileSync(wav, Buffer.from(a.base64, 'base64')); console.log(`audio: ${a.lufs.toFixed(1)} LUFS`); }
}
const out = path.resolve(opt('out', path.join(proj, path.basename(proj) + '.mp4')));
const ff = spawn(ffmpeg, [
  '-y', '-hide_banner', '-loglevel', 'error',
  '-f', 'image2pipe', '-framerate', String(fps), '-c:v', 'png', '-i', 'pipe:0',
  ...(wav ? ['-i', wav] : []),
  '-map', '0:v', ...(wav ? ['-map', '1:a'] : []),
  '-c:v', 'libx264', '-profile:v', 'high', '-preset', 'medium', '-crf', String(opt('crf', 17)), '-pix_fmt', 'yuv420p',
  '-color_primaries', 'bt709', '-color_trc', 'bt709', '-colorspace', 'bt709', '-r', String(fps),
  ...(wav ? ['-c:a', 'aac', '-b:a', '256k', '-ar', '48000', '-shortest'] : ['-an']),
  '-frames:v', String(F), '-movflags', '+faststart', out,
], { stdio: ['pipe', 'inherit', 'inherit'] });
const ffDone = once(ff, 'close');
onDie.push(() => { ff.stdin.destroy(); ff.kill('SIGKILL'); fs.rmSync(out, { force: true }); });

const ready = new Map(); let next = 0, writing = Promise.resolve(), lastPct = -1;
const pump = () => { writing = writing.then(async () => {
  while (ready.has(next)) {
    const buf = ready.get(next); ready.delete(next); next++;
    if (!ff.stdin.write(buf)) await once(ff.stdin, 'drain');
    const pct = Math.floor(next / F * 10);
    if (pct !== lastPct) { lastPct = pct; const el = (Date.now() - T0) / 1000; console.log(`frame ${next}/${F}  ${(next / el).toFixed(1)} fps`); }
  }
}); };
async function worker(page, k) {
  for (let n = k; n < F; n += N) {
    while (n - next > 40) await new Promise((r) => setTimeout(r, 4));      // don't run too far ahead of the encoder
    const b64 = await page.evaluate((n) => {
      try { window.__reel.renderFrame(n); } catch (e) { throw new Error('FILMERR t=' + (n / window.__reel.fps).toFixed(2) + '\n' + (e.stack || e.message)); }
      return document.getElementById('c').toDataURL('image/png').slice(22);
    }, n).catch((e) => die(e, page));
    ready.set(n, Buffer.from(b64, 'base64')); pump();
  }
}
await Promise.all(pages.map((p, k) => worker(p, k)));
await writing; ff.stdin.end();
const [code] = await ffDone;
await browser.close();
fs.rmSync(tmp, { recursive: true, force: true });
if (errors.length) console.log('⚠ page errors during render:\n  ' + [...new Set(errors)].join('\n  '));
if (code !== 0) { console.error('✗ ffmpeg failed'); process.exit(1); }
const mb = (fs.statSync(out).size / 1e6).toFixed(1), secs = ((Date.now() - T0) / 1000).toFixed(1);
console.log(`✓ ${out}\n  ${W}x${H} · ${fps} fps · ${meta.seconds.toFixed(2)} s · ${mb} MB · rendered in ${secs} s with ${N} workers`);
if (flag('open')) spawn(process.platform === 'darwin' ? 'open' : process.platform === 'win32' ? 'explorer' : 'xdg-open', [out], { stdio: 'ignore', detached: true }).unref();


----- carried file: engine/runtime.mjs (sha256 d2c1ea40ed38967baf8e4b2dfc845f5786227edbba1a0ee2ea5157bfdecce08d) -----
// runtime.mjs — locate Motion Director's one-time runtime (Playwright + ffmpeg), installed by setup.mjs.
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { createRequire } from 'node:module';

export const RUNTIME = process.env.MOTION_DIRECTOR_RUNTIME || path.join(os.homedir(), '.motion-director', 'runtime');
export const PINS = { playwright: '1.63.0', 'ffmpeg-static': '5.3.0' };

export function runtimeReady() {
  return fs.existsSync(path.join(RUNTIME, 'node_modules', 'playwright', 'package.json')) &&
         fs.existsSync(path.join(RUNTIME, 'node_modules', 'ffmpeg-static', 'package.json'));
}

export function loadRuntime() {
  if (!runtimeReady()) {
    console.error('Motion Director runtime not installed. Run: node "' + path.join(path.dirname(new URL(import.meta.url).pathname), 'setup.mjs') + '"');
    process.exit(2);
  }
  const req = createRequire(path.join(RUNTIME, 'package.json'));
  const { chromium } = req('playwright');
  const ffmpeg = req('ffmpeg-static');
  return { chromium, ffmpeg };
}


----- carried file: engine/setup.mjs (sha256 353e0121ce236d080697ca022caba0f4f4438f276dac7a818f5a85c014a5db26) -----
#!/usr/bin/env node
// setup.mjs — one-time install of Motion Director's render runtime into ~/.motion-director/runtime:
// Playwright's headless Chromium (draws the frames) + a bundled ffmpeg (encodes the MP4).
// Safe to run any time: it only installs what's missing, then verifies everything works.
//   node setup.mjs          install if needed, then verify
//   node setup.mjs --check  verify only; exit 1 if not ready (fast, installs nothing)
import fs from 'node:fs';
import path from 'node:path';
import { spawnSync } from 'node:child_process';
import { RUNTIME, PINS, runtimeReady } from './runtime.mjs';

const check = process.argv.includes('--check');
const say = (s) => console.log(s);
const fail = (s) => { console.error('\n✗ ' + s); process.exit(1); };

const [maj] = process.versions.node.split('.').map(Number);
if (maj < 18) fail(`Node.js ${process.versions.node} is too old. Install Node 18 or newer from https://nodejs.org, then run this again.`);

const npm = process.platform === 'win32' ? 'npm.cmd' : 'npm';
function run(cmd, args, opts = {}) {
  const r = spawnSync(cmd, args, { cwd: RUNTIME, stdio: opts.quiet ? 'pipe' : 'inherit', encoding: 'utf8', shell: process.platform === 'win32' });
  if (r.status !== 0) fail(`${cmd} ${args.join(' ')} failed.${r.stderr ? '\n' + r.stderr.slice(-800) : ''}`);
  return r;
}

if (!runtimeReady()) {
  if (check) fail('runtime not installed');
  say('Installing the Motion Director render runtime (one time, about a minute)...');
  fs.mkdirSync(RUNTIME, { recursive: true });
  fs.writeFileSync(path.join(RUNTIME, 'package.json'), JSON.stringify({ name: 'motion-director-runtime', private: true, version: '1.0.0', dependencies: PINS }, null, 2));
  run(npm, ['install', '--no-audit', '--no-fund', '--loglevel=error']);
}

// Chromium: Playwright downloads it into its own cache on first use; only-shell = the small headless build.
const cli = path.join(RUNTIME, 'node_modules', 'playwright', 'cli.js');
const { createRequire } = await import('node:module');
const req = createRequire(path.join(RUNTIME, 'package.json'));
const { chromium } = req('playwright');
let exe = '';
try { exe = chromium.executablePath(); } catch { /* not installed */ }
if (!exe || !fs.existsSync(exe)) {
  // `install --only-shell` installs the small headless shell, which
  // executablePath() does not report (it names the full browser). So before
  // deciding the browser is missing, try launching the one we actually use;
  // otherwise --check fails on every fresh install and setup reruns each time.
  const launches = await chromium.launch().then((b) => b.close().then(() => true), () => false);
  if (!launches) {
    if (check) fail('browser not installed');
    say('Downloading headless Chromium (one time)...');
    run(process.execPath, [cli, 'install', '--only-shell', 'chromium']);
  }
}

// Verify: a real browser page can draw on a canvas, and ffmpeg can encode H.264.
const browser = await chromium.launch().catch((e) => fail('Chromium would not start: ' + e.message.split('\n')[0] +
  (process.platform === 'linux' ? `\nOn Linux this usually means missing system libraries. Install them once with:  sudo "${process.execPath}" "${cli}" install-deps chromium` : '')));
const page = await browser.newPage();
const ok = await page.evaluate(() => { const c = document.createElement('canvas'); c.width = 8; c.height = 8; const g = c.getContext('2d'); g.fillStyle = '#f00'; g.fillRect(0, 0, 8, 8); return c.toDataURL('image/png').length > 50; });
await browser.close();
if (!ok) fail('Chromium started but could not draw.');
const ffmpeg = req('ffmpeg-static');
const enc = spawnSync(ffmpeg, ['-hide_banner', '-encoders'], { encoding: 'utf8' });
if (enc.status !== 0 || !/libx264/.test(enc.stdout)) fail('The bundled ffmpeg is missing the H.264 encoder.');
say('✓ Motion Director is ready (runtime: ' + RUNTIME + ')');


[not carried, too large for guide cap: examples/ink/brief.md sha256 38dca4f759855e8d9193db4dd5c57f8417f458abdf3441ecc9c1b674578138de]

----- carried file: examples/ink/config.js (sha256 291be4b741ae4345ee367d799f3da3fb86ba53013a1efd5e441b5dcdb8ff5eae) -----
// Film settings. The engine reads these before anything else.
window.FILM_CONFIG = {
  "title": "Cup Five Says Nope",
  "style": "ink",
  "format": "square",
  "w": 1080,
  "h": 1080,
  "fps": 24,
  "seconds": 15,
  "bpm": 112,
  "bg": "#ebe3d2",
  "grain": 0.3,
  "vignette": 0.14,
  "twos": true,
  "font": "Instrument Serif"
};


[not carried, too large for guide cap: examples/ink/scenes.js sha256 f9b95349463d883af0f5a0b7b77a78f9496818bf9cd296b013ed5c04765207b0]

[not carried, too large for guide cap: examples/ink/score.js sha256 7ae906a6f9f44c4bfbd6a7c41361120b67763ea7e2bd7fa23b49b229b5bab0c7]

[not carried, too large for guide cap: examples/kinetic/brief.md sha256 a55133e1cf87d68bfc77cd0a0b464df15ca1430d4cdabd30c6144d245009c26e]

[not carried, too large for guide cap: examples/kinetic/config.js sha256 74764af1c02036cc1725c453e217e6e4e1c357cca073d1f15b55ca5cdc0273e6]

[not carried, too large for guide cap: examples/kinetic/scenes.js sha256 6f168b0bb16a4160e9d50cae014cf4d430e5f054158ce51addf46670d4582613]

[not carried, too large for guide cap: examples/kinetic/score.js sha256 fd93a86aaa9f1584696a5cc66e173b4e287b27eeba0054f0fffd221784841521]

[not carried, too large for guide cap: examples/motion/brief.md sha256 ea1af4342b3c1cb16bf33b43cb583d034272ad34f9d33a527b33fee9a79c82df]

[not carried, too large for guide cap: examples/motion/config.js sha256 a0979fd9dcad63d7dc1a6db3fa8c3c1dfd52bd51b6651ebbe56f110a8c186f04]

[not carried, too large for guide cap: examples/motion/scenes.js sha256 8ad47beaeaf3095bc403d2999183ee8610e43407ab10a6e166c6d40e650dad73]

[not carried, too large for guide cap: examples/motion/score.js sha256 600da9a8bc809abc938152e7e413e885b8f2f678461986a9c54d92f6c0453f6e]

[not carried, too large for guide cap: examples/neon/brief.md sha256 94c68d612b3b153fd1eb7c56214263e19d329c3125ab7fc978abac77e19773da]

[not carried, too large for guide cap: examples/neon/config.js sha256 14bdccbd465202a7b4d4a3f601c2c840b9f0ad2093cc1102f37fd3c355d1ddbf]

[not carried, too large for guide cap: examples/neon/scenes.js sha256 91208eda7448cfab1f5c1a5481d7ddf1425754a4649492687d2144e765d9e0c9]

[not carried, too large for guide cap: examples/neon/score.js sha256 6a8515f94fb399d599b205796b697082edec21e1b3a3c182f660fc4be490a9a3]

[not carried, too large for guide cap: references/api.md sha256 1f56355daa943f76957502aeb2993ebbafbcf62ed0093699c79ef19bc0e8c36e]

[not carried, too large for guide cap: references/audio.md sha256 7a58d31cb5027971307bb3ca10ba0a4995d702f28f03f4989b27d0ea03c89a66]

[not carried, too large for guide cap: references/craft.md sha256 043d81031be3957e0eb6cd3b0663fe94bb22e1477961eb110950d13fc406fc5c]

[not carried, too large for guide cap: references/style-ink.md sha256 062431edf1c58bc19f2ee2f8a06bce6085c2774fc1bc6263f27c09ff846c5a17]

[not carried, too large for guide cap: references/style-kinetic.md sha256 d16bd99759d2547d33229f6edb29f2ed8f6e4e40c54d505836deef44cc8c9360]

[not carried, too large for guide cap: references/style-motion.md sha256 e62330d40ac9b33b473902ddaab0fe664bda2f329f47a29478d819e2e9e21394]

[not carried, too large for guide cap: references/style-neon.md sha256 95d7942859f85fc52f4fc0a8bc3b133c1dea5841b4682f2f052a4c6b28711564]

