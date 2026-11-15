---
name: blender-video-editing
description: "Video in Blender 5.3 - Video Sequencer edits from Python (clips, image sequences, crossfades, titles, music fades, proxies, color management, H.264/AAC output) and motion tracking (feature detection, camera solve, scene orientation, tripod and plane tracking, stabilization) for VFX shots. Use to cut renders/footage together or match-move a camera. Use it to use Blender Video Editing for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Video Editing

Video in Blender 5.3 - Video Sequencer edits from Python (clips, image sequences, crossfades, titles, music fades, proxies, color management, H.264/AAC output) and motion tracking (feature detection, camera solve, scene orientation, tripod and plane tracking, stabilization) for VFX shots. Use to cut renders/footage together or match-move a camera.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-video-editing
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-video-editing/SKILL.md
- SKILL.md sha256: aa8c6d53e47b17666383f91497ba1564b5b2537dbca71880619c9ff81e0b82b4
- Licence: MIT
- Attribution: Copyright (c) 2026 EL4CTEO; curated adaptation for Staffmor (round 1114SKD)
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
Needs Blender 5.2 or newer (verified upstream on 5.3). No Blender is installed on this mini yet; the agent must use a Blender 5.2+ install on the user's machine. Scripts and references are carried in full inside this guide (see Carried files) and also fetched from the pinned upstream commit. Run scripts only inside Blender (bpy) or via blender-core/scripts/run_in_blender.py headless; never as plain python.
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

----- carried file: SKILL.md (sha256 aa8c6d53e47b17666383f91497ba1564b5b2537dbca71880619c9ff81e0b82b4) -----
---
name: blender-video-editing
description: Video in Blender 5.3 - Video Sequencer edits from Python (clips, image sequences, crossfades, titles, music fades, proxies, color management, H.264/AAC output) and motion tracking (feature detection, camera solve, scene orientation, tripod and plane tracking, stabilization) for VFX shots. Use to cut renders/footage together or match-move a camera.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Video editing and tracking

The execution model is in `blender-core`. Rendering the 3D shots and the compositor (5.0 API) are in `blender-rendering`.

## One call each
```
scripts/vse_edit.py -- --clips //renders/sh010/ //renders/sh020/ //logo.png --crossfade 12 --title "Project" --audio //music.wav --out //edit.mp4 --render
scripts/vse_edit.py -- --clips a.mp4 b.mp4 c.mp4 --crossfade 0 --fps 24 --out //review/f_#### --render   # hard cuts to PNG
```
```python
import track_camera; print(track_camera.run(clip="C:/shots/sh010.mp4", focal=35, sensor=36))  # live/MCP only
```

## vse_edit.py
- Builds into its own `Edit` scene (`--scene`), so 3D scenes stay untouched. Clips go on alternating channels 1/2, crossfades (`CROSS`) on 3, the title on 4, clip audio on 6/7 (movies get their sound strip), and music on 8 (trimmed to the edit with a `--audio-fade` volume fade-out).
- A clip may be a movie, a still (`--still-seconds`), a folder of frames, or a `####` pattern. Each crossfade overlaps the previous clip by `--crossfade` frames, so the edit gets shorter by that much per cut. Re-running replaces the previous edit.
- Sets **view transform Standard**: footage must pass through untouched (measured: AgX turned pure red into 0.86/0.23/0.13). Grade on purpose with strip modifiers instead.
- Output: `.mp4/.mov/.mkv` = H.264 (CRF high, preset good) + AAC 192k stereo. Any other path = PNG frames. 5.0+ needs `image_settings.media_type = "VIDEO"` **before** `file_format = "FFMPEG"`. It reports the file size, and the test decodes it back (frame count, size).

## Editing rules pros follow
- **Match the frame rate first** (`--fps` = the footage/render rate). Mixed rates drift audio. Re-render or retime (`SPEED` effect) instead.
- Heavy footage: build proxies (`strip.use_proxy = True`, 25/50%, `sequencer.rebuild_proxy`). 5.2 builds only proxies (no `.blen_tc` timecode files anymore).
- Per-strip color: `strip.colorspace_settings.name` (sRGB for 8-bit video, Linear Rec.709 for EXR renders). A dedicated edit scene keeps 3D color settings out of the edit.
- 5.2 API: `strips.new_movie(..., stream=N)` / `new_sound(stream=N)` pick a stream from multi-track files. `strip.connections` lists connected strips. New effect type `COMPOSITOR` (a node-tree effect). Text strips have Subtitles / Main Title / Corner Title presets in the UI. Timing uses `left_handle`/`right_handle`/`duration` (5.1 names). Strip keyframes live on the **scene's** action.
- 5.3: overlap mode `EXPAND` → `RIPPLE` (`tool_settings.sequencer_tool_settings.overlap_mode`). Strips are no longer clamped to their content by default (`preferences.edit.clamp_strips_by_default`). Scene strips follow their scene's frame range. OpenTimelineIO: `wm.otio_import` / `wm.otio_export`.

## Motion tracking (track_camera.py, live session)
- The Clip Editor operators need a window, so this borrows the largest area, runs, and restores it. In `-b` it raises. It detects features at the first and last frame, tracks both ways, deletes tracks shorter than `min_frames`, solves (auto keyframes, refines focal only if unknown), deletes tracks above `max_error` px and re-solves, then runs `setup_tracking_scene` (camera + Camera Solver constraint, background footage, frame range).
- Measured on a synthetic 40-frame dolly at 960×540: 56 tracks, **0.19 px** solve error, 35 mm focal kept exactly. Quality bar: < 0.3 px great, < 0.5 good, > 1 px slides.
- Give `focal`/`sensor` whenever known. The solver is far more stable than when refining the focal. Set the sensor before the focal (focal is stored in px).
- Nodal pans (camera only rotates): `tripod=True`. A normal solve fails without parallax.
- Orient the scene after solving (UI, Clip Editor context): select 3 floor tracks → `clip.set_plane(plane="FLOOR")`, 1 track → `clip.set_origin()`, 2 tracks a known distance apart → `clip.set_scale(distance=…)`. Otherwise scale and up are arbitrary.
- Other jobs: screen/sign replacement → `clip.create_plane_track()` on 4+ tracks of a planar surface. Shaky footage → 2D stabilization (`tracking.stabilization.use_2d_stabilization`, add tracks). Points for modeling → `clip.bundles_to_mesh()`.

## Shooting/footage tips that make solves work
Fast shutter (little motion blur), real parallax (move the camera, don't just pan), textured static surfaces at several depths, no rolling-shutter whip pans, and a lens grid shot to calibrate distortion when using wide lenses.

## Gotchas
- `bpy.ops.render.render(animation=True)` renders the sequencer only when `scene.render.use_sequencer` is on and the strips are in the **scene being rendered**. The script renders its own edit scene.
- Removing a clip also removes its effect strips. Collect names before deleting in loops.
- Image sequences must be contiguous. Missing frames show as black.


----- carried file: scripts/_bpyx.py (sha256 90f44d70198b199cd922e4e57f7e55c56a3041d3a498ef7d444b019f9795d2ff) -----
"""_bpyx - tiny shared helpers for blender-agent-skills scripts (Blender 5.2 LTS+, verified on 5.3).

Source of truth: shared/_bpyx.py. Copies in skills/*/scripts/ are synced by
tools/sync_shared.py - never edit a copy.

Every skill script follows one contract:
  run(**kwargs) -> dict          # call from MCP / Python (import the module)
  blender -b f.blend -P x.py -- --arg v   # CLI: prints one line "@@JSON@@{...}"
"""
import argparse
import json
import sys

import bpy

MARK = "@@JSON@@"


def argv():
    """Arguments after '--' (Blender ignores them)."""
    return sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []


def _default(o):
    if hasattr(o, "__len__") and not isinstance(o, str):
        try:
            return [round(v, 5) if isinstance(v, float) else v for v in o]
        except TypeError:
            pass
    if isinstance(o, (set, frozenset)):
        return sorted(o)
    return str(o)


def emit(data):
    """Print compact JSON on one marked line (parsed by run_in_blender.py)."""
    print(MARK + json.dumps(data, separators=(",", ":"), default=_default), flush=True)
    return data


def parser(doc):
    """ArgumentParser whose help is the script docstring's first line."""
    return argparse.ArgumentParser(description=(doc or "").strip().splitlines()[0])


def cli(run, p):
    """CLI entry: parse args after '--', run, emit JSON. Exit 1 on failure."""
    args = p.parse_args(argv())
    try:
        result = run(**vars(args))
        save = getattr(args, "save", None)
        if save:
            bpy.ops.wm.save_as_mainfile(filepath=bpy.path.abspath(save))
            result["saved"] = save
        emit(result)
    except Exception as e:  # report, don't dump a traceback into agent context
        emit({"ok": False, "error": f"{type(e).__name__}: {e}"})
        if bpy.app.background:
            sys.exit(1)


def add_common(p, save=True):
    """--objects / --save flags shared by most scripts."""
    p.add_argument("--objects", nargs="*", default=None,
                   help="object names (default: selected, else all meshes)")
    if save:
        p.add_argument("--save", default=None, help="save .blend to this path after run")
    return p


def objects(names=None, types=("MESH",)):
    """Resolve names -> objects. No names: selected of `types`, else all visible of `types`."""
    if names:
        missing = [n for n in names if n not in bpy.data.objects]
        if missing:
            raise KeyError(f"objects not found: {missing}")
        return [bpy.data.objects[n] for n in names]
    pool = [o for o in bpy.context.scene.objects if not types or o.type in types]
    sel = [o for o in pool if o.select_get()]
    return sel or [o for o in pool if o.visible_get()]


def object_mode():
    """Leave edit/sculpt/pose modes; most data API work needs OBJECT mode."""
    ob = bpy.context.view_layer.objects.active
    if ob and ob.mode != "OBJECT":
        bpy.ops.object.mode_set(mode="OBJECT")


def select_only(objs, active=None):
    """Select exactly `objs` and make `active` (default first) active."""
    for o in bpy.context.view_layer.objects:
        o.select_set(False)
    for o in objs:
        o.select_set(True)
    bpy.context.view_layer.objects.active = active or (objs[0] if objs else None)


def node(tree, type_):
    """First node of `type_` (e.g. 'BSDF_PRINCIPLED'). Names are localized - never look up by name."""
    return next((n for n in tree.nodes if n.type == type_), None)


def enum_ids(owner, prop):
    """Valid identifiers of an enum property (works on types or instances)."""
    return [i.identifier for i in owner.bl_rna.properties[prop].enum_items]


def set_enum(owner, prop, value):
    """Assign an enum; on failure raise listing valid values (dynamic enums under-report)."""
    try:
        setattr(owner, prop, value)
    except TypeError as e:
        raise ValueError(f"{prop}={value!r} invalid: {e}") from None


def mesh_tris(ob, evaluated=True):
    """Triangle count (evaluated = with modifiers)."""
    if evaluated:
        eo = ob.evaluated_get(bpy.context.evaluated_depsgraph_get())
        me = eo.to_mesh()
        try:
            me.calc_loop_triangles()
            return len(me.loop_triangles)
        finally:
            eo.to_mesh_clear()
    me = ob.data
    me.calc_loop_triangles()
    return len(me.loop_triangles)


def r(v, n=4):
    """Round a float or a vector for compact JSON."""
    if isinstance(v, float):
        return round(v, n)
    return [round(x, n) for x in v]


----- carried file: scripts/track_camera.py (sha256 0643bf9d1a258596bcb8f209c23526d5bb71c59b0c38bfffdd7dba7e05447b83) -----
"""Automatic camera solve from footage: detect features at the start and end of the shot, track them
both ways, drop short tracks, solve (keyframes auto-picked), drop high-error tracks, re-solve, and set
up the 3D scene (camera with Camera Solver, footage as background, frame range).

Motion-tracking operators need a Clip Editor, so this runs in a live session with a window (blender-mcp
or the UI); it borrows the largest area as a Clip Editor and restores it. Background mode (-b) returns
an error. Give the real focal length and sensor width when known: the solve is far more stable.
Usage (live/MCP only):
  import track_camera; print(track_camera.run(clip="C:/shots/sh010.mp4", focal=35, sensor=36))
  track_camera.run(clip=..., tripod=True)               # nodal pans: rotation-only solve
  run(clip, focal=None, sensor=None, threshold=0.3, min_distance=60, min_frames=10, max_error=2.0,
      tripod=False, setup_scene=True) -> {"solve_error_px", "tracks", "bundles", ...}
"""
import os
import sys

import bpy

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402


def _clip_area():
    win = bpy.context.window or (bpy.context.window_manager.windows[0] if bpy.context.window_manager.windows else None)
    if win is None:
        raise RuntimeError("motion tracking needs a window: run in a live session (blender-mcp/UI), not -b")
    area = max(win.screen.areas, key=lambda a: a.width * a.height)
    return win, area


def _solve(ctx, clip):
    with bpy.context.temp_override(**ctx):
        bpy.ops.clip.solve_camera()
    rec = clip.tracking.objects.active.reconstruction
    return rec.is_valid, rec.average_error


def run(clip=None, focal=None, sensor=None, threshold=0.3, min_distance=60, min_frames=10, max_error=2.0,
        tripod=False, setup_scene=True, **_):
    if bpy.app.background:
        raise RuntimeError("motion tracking operators need a Clip Editor: run in a live session (blender-mcp)")
    if not clip:
        raise ValueError("clip is required")
    mc = bpy.data.movieclips.load(bpy.path.abspath(clip), check_existing=True)
    sc = bpy.context.scene
    sc.active_clip = mc
    tr = mc.tracking
    if sensor:  # sensor first: focal is stored in pixels, so a later sensor change rescales the mm value
        tr.camera.sensor_width = sensor
    if focal:
        tr.camera.focal_length = focal
    st = tr.settings
    st.default_pattern_size, st.default_search_size = 21, 71
    st.default_motion_model, st.use_default_brute, st.use_default_normalization = "Loc", True, True
    st.default_correlation_min = 0.75
    st.use_keyframe_selection, st.use_tripod_solver = not tripod, tripod
    st.refine_intrinsics_focal_length = focal is None
    first, last = mc.frame_start, mc.frame_start + mc.frame_duration - 1
    win, area = _clip_area()
    old = area.ui_type
    area.ui_type = "CLIP_EDITOR"
    try:
        space = area.spaces.active
        space.clip, space.mode = mc, "TRACKING"
        region = next(r for r in area.regions if r.type == "WINDOW")
        ctx = dict(window=win, screen=win.screen, area=area, region=region, space_data=space, edit_movieclip=mc)
        with bpy.context.temp_override(**ctx):
            for frame, backwards in ((first, False), (last, True)):  # features entering late get tracked too
                sc.frame_set(frame)
                bpy.ops.clip.select_all(action="DESELECT")
                bpy.ops.clip.detect_features(threshold=threshold, min_distance=min_distance, margin=16)
                bpy.ops.clip.track_markers(backwards=backwards, sequence=True)
            bpy.ops.clip.select_all(action="SELECT")
            bpy.ops.clip.clean_tracks(frames=min_frames, error=0.0, action="DELETE_TRACK")
        ok, err = _solve(ctx, mc)
        removed = 0
        if ok and err > max_error * 0.5:  # second pass without the worst tracks
            n0 = len(tr.objects.active.tracks)
            with bpy.context.temp_override(**ctx):
                bpy.ops.clip.select_all(action="SELECT")
                bpy.ops.clip.clean_tracks(frames=0, error=max_error, action="DELETE_TRACK")
            removed = n0 - len(tr.objects.active.tracks)
            ok, err = _solve(ctx, mc)
        res = {"ok": True, "clip": mc.name, "frames": [first, last], "solved": ok, "solve_error_px": round(err, 4),
               "tracks": len(tr.objects.active.tracks), "removed_high_error": removed,
               "bundles": sum(1 for t in tr.objects.active.tracks if t.has_bundle),
               "focal_mm": round(tr.camera.focal_length, 3), "tripod": tripod}
        if ok and setup_scene:
            sc.frame_start, sc.frame_end = first, last
            with bpy.context.temp_override(**ctx):
                bpy.ops.clip.setup_tracking_scene()
            res["camera"] = sc.camera.name if sc.camera else None
        if not ok:
            res["warning"] = "solve failed: give --focal/--sensor, track more frames, or use tripod=True for pans"
        elif err > 1.0:
            res["warning"] = f"solve error {err:.2f} px: > 0.5 px will slide; refine tracks around the keyframes"
        return res
    finally:
        area.ui_type = old


if __name__ == "__main__":
    bx.emit({"ok": False, "error": "track_camera needs a live session with a window (import it via blender-mcp)"})


----- carried file: scripts/vse_edit.py (sha256 ec7897c62a48568ab18e266b9223a87e4463bafe0b5b92efba9fe6370fdd133d) -----
"""Assemble a video edit in the Video Sequencer headless: movies (with their audio), image
sequences and stills in order, crossfades, a title card, a music bed with fade-out, then render
H.264/AAC MP4 or PNG frames.

Builds into its own scene (--scene, default "Edit") so the user's 3D scenes stay untouched. Channels:
1-2 clips (alternating), 3 crossfades, 4 title, 6-7 clip audio, 8 music. Clips
alternate channels 1/2 so each crossfade (channel 3) overlaps the previous clip by --crossfade frames.
A clip may be a movie file, a single image (held --still-seconds), a folder of frames, or a
frame pattern with # (render_####.png).
Usage:
  blender -b -P vse_edit.py -- --clips intro.mp4 //shots/sh010/ //logo.png [--fps 30]
      [--resolution 1920 1080] [--crossfade 12] [--still-seconds 3] [--title "My Film"]
      [--title-seconds 3] [--audio music.wav] [--audio-fade 1.0] [--out //edit.mp4] [--render]
      [--scene Edit] [--save out.blend]
  MCP: import vse_edit; print(vse_edit.run(clips=["a.mp4", "b.mp4"], crossfade=12, out="//edit.mp4", render=True))
"""
import glob
import os
import re
import sys

import bpy

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

MOVIE = (".mp4", ".mov", ".mkv", ".avi", ".webm", ".m4v", ".mxf")
IMAGE = (".png", ".jpg", ".jpeg", ".exr", ".tif", ".tiff", ".webp", ".bmp", ".tga")


def _frames(path):
    """Sorted frame files for a folder or a # pattern, else None."""
    p = bpy.path.abspath(path)
    if os.path.isdir(p):
        files = sorted(f for f in glob.glob(os.path.join(p, "*")) if f.lower().endswith(IMAGE))
        return files or None
    if "#" in p:
        files = sorted(glob.glob(re.sub(r"#+", "*", p)))
        return files or None
    return None


def _add_clip(sed, path, channel, start, fps, still_seconds):
    p = bpy.path.abspath(path)
    name = os.path.splitext(os.path.basename(p.rstrip("/\\")))[0] or "clip"
    frames = _frames(path)
    sound = None
    if frames:
        st = sed.strips.new_image(name, frames[0], channel, start, fit_method="FIT")
        for f in frames[1:]:
            st.elements.append(os.path.basename(f))
    elif p.lower().endswith(MOVIE):
        st = sed.strips.new_movie(name, p, channel, start, fit_method="FIT")
        try:  # a movie's audio is a separate strip; files without audio raise
            sound = sed.strips.new_sound(name + "_audio", p, channel + 5, start)  # 6/7
        except RuntimeError:
            sound = None
    elif p.lower().endswith(IMAGE):
        st = sed.strips.new_image(name, p, channel, start, fit_method="FIT")
        st.right_handle = start + max(1, round(still_seconds * fps))
    else:
        raise ValueError(f"unsupported clip: {path}")
    if not os.path.exists(frames[0] if frames else p):
        raise FileNotFoundError(path)
    return st, sound


def _output(sc, out):
    path = bpy.path.abspath(out)
    st = sc.render.image_settings
    if path.lower().endswith((".mp4", ".mov", ".mkv")):
        st.media_type = "VIDEO"  # 5.0+: set the media type before the file format
        st.file_format = "FFMPEG"
        ff = sc.render.ffmpeg
        ff.format = "MPEG4" if path.lower().endswith(".mp4") else ("QUICKTIME" if path.lower().endswith(".mov") else "MKV")
        ff.codec, ff.constant_rate_factor, ff.ffmpeg_preset = "H264", "HIGH", "GOOD"
        ff.audio_codec, ff.audio_bitrate, ff.audio_channels = "AAC", 192, "STEREO"
    else:
        st.media_type, st.file_format = "IMAGE", "PNG"
    sc.render.filepath = path
    return path


def run(clips=None, fps=30, resolution=(1920, 1080), crossfade=12, still_seconds=3.0, title=None,
        title_seconds=3.0, audio=None, audio_fade=1.0, out=None, render=False, scene="Edit", **_):
    if not clips:
        raise ValueError("--clips is required")
    sc = bpy.data.scenes.get(scene) or bpy.data.scenes.new(scene)
    sc.render.fps, sc.render.fps_base = int(fps), 1.0
    sc.render.resolution_x, sc.render.resolution_y = resolution
    sc.render.resolution_percentage = 100
    sc.render.use_sequencer = True
    sc.view_settings.view_transform = "Standard"  # editorial: footage passes through (AgX would grade it)
    sc.view_settings.look = "None"
    sed = sc.sequence_editor_create()
    for nm in [s.name for s in sed.strips]:  # removing a clip also removes its crossfade
        if nm in sed.strips:
            sed.strips.remove(sed.strips[nm])
    placed, start, prev = [], 1, None
    for i, c in enumerate(clips):
        ch = 1 + i % 2
        st, snd = _add_clip(sed, c, ch, start, fps, still_seconds)
        info = {"name": st.name, "start": st.left_handle, "end": st.right_handle}
        if prev is not None and crossfade > 0:
            xf = min(crossfade, prev.right_handle - prev.left_handle - 1, st.right_handle - st.left_handle - 1)
            if xf > 0:  # slide the new clip back to overlap, then fade across the overlap
                shift = prev.right_handle - xf - st.left_handle
                st.frame_start += shift
                if snd:
                    snd.frame_start += shift
                sed.strips.new_effect(f"XF_{i}", "CROSS", 3, st.left_handle, length=xf, input1=prev, input2=st)
                info.update(start=st.left_handle, end=st.right_handle, crossfade=xf)
        placed.append(info)
        prev, start = st, st.right_handle
    end = max(s.right_handle for s in sed.strips) - 1
    sc.frame_start, sc.frame_end = 1, end
    if title:
        t = sed.strips.new_effect("Title", "TEXT", 4, 1, length=max(1, round(title_seconds * fps)))
        t.text, t.font_size = title, max(24, resolution[1] * 0.07)
        t.location, t.alignment_x, t.anchor_x = (0.5, 0.15), "CENTER", "CENTER"  # lower third
        t.use_shadow = True
        t.blend_type = "ALPHA_OVER"
    if audio:
        a = sed.strips.new_sound("Music", bpy.path.abspath(audio), 8, 1)
        if a.right_handle > end + 1:
            a.right_handle = end + 1
        fade = max(1, round(audio_fade * fps))
        a.volume = 1.0
        a.keyframe_insert("volume", frame=max(1, end - fade))
        a.volume = 0.0
        a.keyframe_insert("volume", frame=end)
        a.volume = 1.0
    res = {"ok": True, "scene": sc.name, "clips": placed, "frame_end": end, "fps": int(fps),
           "duration_s": round(end / fps, 3), "strips": len(sed.strips)}
    ws = getattr(bpy.context, "workspace", None)
    if ws is not None and hasattr(ws, "sequencer_scene"):
        ws.sequencer_scene = sc  # 5.0+: the VSE shows the workspace's sequencer scene
    if out:
        path = _output(sc, out)
        res["out"] = path
        if render:
            with bpy.context.temp_override(scene=sc):
                bpy.ops.render.render(animation=True, scene=sc.name)
            if sc.render.image_settings.media_type == "VIDEO":
                res["bytes"] = os.path.getsize(path) if os.path.exists(path) else 0
    return res


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--clips", nargs="+", required=True)
    p.add_argument("--fps", type=int, default=30)
    p.add_argument("--resolution", type=int, nargs=2, default=(1920, 1080))
    p.add_argument("--crossfade", type=int, default=12, help="frames (0 = hard cuts)")
    p.add_argument("--still-seconds", type=float, default=3.0)
    p.add_argument("--title", default=None)
    p.add_argument("--title-seconds", type=float, default=3.0)
    p.add_argument("--audio", default=None)
    p.add_argument("--audio-fade", type=float, default=1.0, help="fade-out seconds")
    p.add_argument("--out", default=None, help=".mp4/.mov/.mkv = H.264 video, else PNG frames path")
    p.add_argument("--render", action="store_true")
    p.add_argument("--scene", default="Edit")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


