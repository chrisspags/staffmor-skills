---
name: blender-animation
description: "Animation in Blender 5.3 - slotted/layered actions and the channelbag API, Python keyframing, F-curves, game loops with pop/hitch checks, NLA clips, pose library, mocap/BVH/Mixamo retargeting with auto bone maps, baking control rigs to export skeletons, root motion, per-clip export. Use for any keyframe, action, NLA, mocap, or animation-export task. Use it to use Blender Animation for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Animation

Animation in Blender 5.3 - slotted/layered actions and the channelbag API, Python keyframing, F-curves, game loops with pop/hitch checks, NLA clips, pose library, mocap/BVH/Mixamo retargeting with auto bone maps, baking control rigs to export skeletons, root motion, per-clip export. Use for any keyframe, action, NLA, mocap, or animation-export task.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-animation
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-animation/SKILL.md
- SKILL.md sha256: f2ec65cdf89f36dbf4066223a68e29990d031f1f9bc3a99ec72f14b51c0861d5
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

----- carried file: SKILL.md (sha256 f2ec65cdf89f36dbf4066223a68e29990d031f1f9bc3a99ec72f14b51c0861d5) -----
---
name: blender-animation
description: Animation in Blender 5.3 - slotted/layered actions and the channelbag API, Python keyframing, F-curves, game loops with pop/hitch checks, NLA clips, pose library, mocap/BVH/Mixamo retargeting with auto bone maps, baking control rigs to export skeletons, root motion, per-clip export. Use for any keyframe, action, NLA, mocap, or animation-export task.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Animation

The execution model is in `blender-core` (its `references/bpy-patterns.md` has verified keyframe/driver snippets). Rigs are in `blender-character-rigging`.

## 5.x data model (what changed)
- An **Action** holds **slots** (one per animated ID) and **layers → strips → channelbags → F-curves**. A single action can animate several objects (e.g. a rig and its camera) through different slots.
- Assign: `ob.animation_data.action = act`, then make sure `ob.animation_data.action_slot` is set (picked automatically when a suitable slot exists; otherwise `act.slots.new(id_type="OBJECT", name=ob.name)`).
- F-curves: `cb = anim_utils.action_ensure_channelbag_for_slot(act, slot)`, then `cb.fcurves.ensure(path, index=i, group_name=...)`. `action.fcurves` **no longer exists**.
- The simplest route is still `pb.keyframe_insert("rotation_quaternion", frame=f)`, which creates the action, slot and channelbag.

## Workflow (keyframe animation, studio style)
1. **Blocking**: key poses on every channel (`CONSTANT` interpolation, `bpy.context.preferences.edit.keyframe_new_interpolation_type`) on golden frames (contact, down, passing, up for walks).
2. **Breakdowns**: add in-betweens that define arcs and spacing.
3. **Spline**: switch to `BEZIER`, fix spacing in the Graph Editor, and clean overshoot. Auto-clamped handles avoid overshoot.
4. **Polish**: offsets/overlap (follow-through on hair, tails, cloth bones), arcs, moving holds (never a perfectly frozen character), and contact stability (feet locked with IK).
5. **Review**: MCP `look(mode="frames", frame_count=8)` or a Workbench playblast (`blender-rendering`).

## Game animation rules
- **One action per clip**, named `<Rig>_<Clip>` or just `<Clip>`, with a fake user so it survives saving.
- **Loops**: first and last frames identical. Export frames 1..N and let the engine drop the duplicate, or exclude the last frame (UE/Unity "loop pose" options). An F-curve `CYCLES` modifier helps preview but **doesn't export**, so bake it. Verify with `scripts/loop_check.py -- --object RIG --action Walk [--root-motion root] [--fix]`: it reports pose **pops** (last ≠ first, per bone, in deg/m) and speed **hitches** across the seam, and `--fix` keys the first-frame values on the last frame (root travel is kept).
- **FPS**: author at 30 (or 24) and let engines resample. Set `scene.render.fps` before importing mocap.
- **Root motion**: the root bone carries the translation (and yaw). The hips keep the bob/sway. `scripts/bake_action.py --root-motion xy` moves the hips' ground motion to the root. In-place clips: the root stays at the origin.
- **Additive/overlay** clips (aim offsets, breathing) are exported as normal clips and marked additive in the engine.
- Keep the bone transform channels the engine expects. **Don't animate bone scale** unless the engine supports it (Roblox and many mobile pipelines don't).

## Bake control rig → export skeleton
```
scripts/bake_action.py -- --list
scripts/bake_action.py -- --source RIG_Body --target GAME_RIG_Body [--actions Walk Run] [--root-motion xy --hips spine]
```
This gives one baked action per clip (`GAME_RIG_Body|Walk`), cleaned, with fake users, plus one muted NLA track per clip (`CLIP_Walk`) so FBX (`bake_anim_use_nla_strips`/all actions) and glTF (`ACTIONS` mode) export every clip. The target's constraints are muted afterward so it plays the baked data; run `--follow` to drive it live again. Self-bake (IK/constraints → keys on the same rig): `--source X --target X`.

## Mocap and retargeting
- Import: `bpy.ops.import_anim.bvh(filepath=..., global_scale=0.01 if cm else 1, rotate_mode="NATIVE", update_scene_fps=True)`, `import_scene.fbx` (Mixamo, `automatic_bone_orientation=True`).
- Retarget: `scripts/retarget.py -- --source Mocap --target GAME_RIG [--map auto|map.json] [--in-place] [--name Walk]`. Each target bone gets the source bone's **world rotation change from rest** on its own rest orientation, so rolls, bone axes, Y-up/cm FBX object transforms and proportions don't matter. The hips travel is scaled by the hips-height ratio. Keys go straight into a new `TARGET|Name` action (quaternion, linear, fake user). Measured on a Mixamo-style rig (Y-up, 0.01 scale, rolled) → Rigify-named rig with 15% longer legs: 17 bones, < 0.1° error.
- The auto map understands Mixamo (`mixamorig:LeftUpLeg`), Rigify `DEF-`/`ORG-`, UE/Unity/BVH-style names, and spine chains of different lengths. Check it first with `--show-map` (`unmapped_key_parts` must be empty), and pass a JSON `{target: source}` for anything custom (fingers, props).
- **Rest poses must match** (T vs A matters most): pose the target's rest like the source's first. Then clean, add root motion, and export with `bake_action.py`.
- Clean mocap: decimate keys (`graph.decimate`, ratio 0.3–0.5), use an F-curve `SMOOTH` modifier or the Butterworth filter (`graph.butterworth_smooth`), and fix foot sliding with IK pins and then bake.
- Production retarget tools: Auto-Rig Pro (paid), Rokoko (free), and the engine-side retargeters (UE IK Retargeter, Unity Humanoid).

## NLA and pose library
- NLA: push actions down as strips (`track.strips.new(name, start, action)`) to layer/blend clips (blend type `REPLACE`/`ADD`/`COMBINE`), and use Tweak mode to edit. Strips need an action slot set when the action has several slots (`strip.action_slot`).
- The pose library (bundled `pose_library`) stores poses as **assets**: `poselib.create_pose_asset(pose_name=...)`, `poselib.apply_pose_asset` / `blend_pose_asset`. Use it for hand shapes, face poses, and a T/A rest pose.

## Shape keys and other properties
Any property can be keyed: `kb.keyframe_insert("value", frame=f)` (shape key), `mat.node_tree.nodes[...].inputs[...].keyframe_insert("default_value")` (materials, which engines usually ignore), custom props `ob.keyframe_insert('["prop"]')`.

## Gotchas
- `pb.matrix = ...` followed by `keyframe_insert` needs the right `scene.frame_set(f)` **first**, or an evaluation overwrites the pose.
- Connected bones (`use_connect`) can't translate. Hips/pelvis must be unconnected from the root.
- `bake_action` with visual keying reads **evaluated** poses, so constraints, IK and drivers are all captured. Mute the target's own constraints afterward (the script does), or they keep overriding the keys.
- Quaternion vs Euler: game bones should use `QUATERNION` (no gimbal lock, smooth slerp). Euler is fine for single-axis controls. Don't mix modes between keys. 5.3 converts existing animation: `pose_bone.convert_rotation_mode("QUATERNION", bake=False)` (also on objects) or `anim.rotation_mode_convert(mode=...)` for the selection.
- glTF sampling: `export_force_sampling` bakes every frame (the safe default). Non-linear F-curve modifiers and drivers only export when sampled.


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


----- carried file: scripts/bake_action.py (sha256 ff0e602c9f432872ebe4f34f368d92e36988abf4159c525981708caa962f349c) -----
"""Bake animation clips from a control rig onto an export skeleton (visual keying), one action per
clip, optional root motion, clean curves, NLA strips for exporters; or list clips.

Typical: Rigify RIG_Body (animated) -> GAME_RIG_Body (from rigify_build --game-skeleton).
After baking, the target's constraints are MUTED so exporters play the baked actions
(--follow unmutes them to drive the target from the control rig again).
Usage:
  blender -b f.blend -P bake_action.py -- --list
  blender -b f.blend -P bake_action.py -- --source RIG_Body --target GAME_RIG_Body
      [--actions Walk Run] [--root-motion xy|xyz] [--hips spine] [--step 1] [--no-clean] [--save out.blend]
  blender -b f.blend -P bake_action.py -- --target GAME_RIG_Body --follow
  MCP: import bake_action; print(bake_action.run(source="RIG_Body", target="GAME_RIG_Body", root_motion="xy"))
Self-bake (constraints/IK/drivers -> keys on the same rig): --source X --target X.
"""
import os
import sys

import bpy
from bpy_extras import anim_utils
from mathutils import Matrix, Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402


def list_actions():
    out = []
    for a in bpy.data.actions:
        cbs = [cb for layer in a.layers for strip in layer.strips for cb in strip.channelbags]
        out.append({"name": a.name, "range": [round(a.frame_range[0], 2), round(a.frame_range[1], 2)],
                    "slots": [f"{s.target_id_type}:{s.name_display}" for s in a.slots],
                    "fcurves": sum(len(cb.fcurves) for cb in cbs), "users": a.users,
                    "fake_user": a.use_fake_user, "cyclic": a.use_cyclic})
    return out


def _assign(ob, act):
    ob.animation_data_create()
    ob.animation_data.action = act
    if ob.animation_data.action_slot is None:
        slot = next(iter(ob.animation_data.action_suitable_slots), None) or act.slots.new(
            id_type="OBJECT", name=ob.name)
        ob.animation_data.action_slot = slot


def _mute(ob, state):
    for pb in ob.pose.bones:
        for c in pb.constraints:
            c.mute = state


def _root_motion(tgt, act, frames, hips, axes):
    root = next((b for b in tgt.pose.bones if b.parent is None), None)
    hp = tgt.pose.bones.get(hips) if hips else None
    if hp is None:  # first child chain bone under root
        hp = next((b for b in root.children), None) if root else None
    if root is None or hp is None or root == hp:
        return "skipped (need root bone with a hips child)"
    _assign(tgt, act)
    sc = bpy.context.scene
    start = None
    samples = []
    for f in frames:
        sc.frame_set(f)
        samples.append((f, hp.matrix.copy()))
    for f, m_h in samples:
        sc.frame_set(f)
        p = m_h.translation.copy()
        start = start or p.copy()
        d = p - start
        delta = Vector((d.x, d.y, d.z if axes == "xyz" else 0.0))
        root.matrix = Matrix.Translation(delta) @ root.bone.matrix_local  # keep rest orientation
        bpy.context.view_layer.update()
        hp.matrix = m_h  # keep hips where they were in armature space
        bpy.context.view_layer.update()
        root.keyframe_insert("location", frame=f)
        hp.keyframe_insert("location", frame=f)
    return f"{root.name} carries {axes} motion from {hp.name}"


def run(source=None, target=None, actions=None, root_motion=None, hips=None, step=1, clean=True,
        follow=False, list=False, **_):  # noqa: A002
    bx.object_mode()
    if list:
        return {"ok": True, "actions": list_actions()}
    tgt = bpy.data.objects[target]
    if follow:
        _mute(tgt, False)
        if tgt.animation_data:
            tgt.animation_data.action = None
        return {"ok": True, "following": True}
    src = bpy.data.objects[source]
    same = src == tgt
    acts = [bpy.data.actions[a] for a in actions] if actions else [
        a for a in bpy.data.actions if any(s.target_id_type == "OBJECT" for s in a.slots)
        and not a.name.startswith(("QA_", f"{tgt.name}|")) and (src.animation_data and (
            a == src.animation_data.action or a.use_fake_user or a.users))]
    if not acts:
        raise ValueError("no actions to bake (assign/fake-user them, or pass --actions)")
    opts = anim_utils.BakeOptions(only_selected=False, do_pose=True, do_object=False, do_visual_keying=True,
                                  do_constraint_clear=same, do_parents_clear=False, do_clean=clean,
                                  do_location=True, do_rotation=True, do_scale=True, do_bbone=False,
                                  do_custom_props=False)
    prev = src.animation_data.action if src.animation_data else None
    baked = []
    tgt.animation_data_create()
    for a in acts:
        _assign(src, a)
        f0, f1 = int(round(a.frame_range[0])), int(round(a.frame_range[1]))
        frames = range(f0, f1 + 1, step)
        _mute(tgt, False) if not same else None
        name = a.name if same else f"{tgt.name}|{a.name}"
        old = bpy.data.actions.get(name)
        if old and old != a:
            bpy.data.actions.remove(old)
        new = a if same else bpy.data.actions.new(name)
        new.use_fake_user = True
        if not same:
            _assign(tgt, new)
        anim_utils.bake_action(tgt, action=new, frames=frames, bake_options=opts)
        rec = {"clip": a.name, "action": new.name, "frames": [f0, f1]}
        if root_motion and not same:
            _mute(tgt, True)
            rec["root_motion"] = _root_motion(tgt, new, frames, hips, root_motion)
        new.use_cyclic = a.use_cyclic
        baked.append(rec)
    if not same:
        _mute(tgt, True)
        # one NLA track per clip (muted) so exporters can find every clip
        ad = tgt.animation_data
        for t in [t for t in ad.nla_tracks if t.name.startswith("CLIP_")]:
            ad.nla_tracks.remove(t)
        for rec in baked:
            act = bpy.data.actions[rec["action"]]
            tr = ad.nla_tracks.new()
            tr.name = f"CLIP_{rec['clip']}"
            st = tr.strips.new(rec["clip"], int(act.frame_range[0]), act)
            tr.mute = True
            st.name = rec["clip"]
        ad.action = bpy.data.actions[baked[0]["action"]]
    if prev is not None:
        _assign(src, prev)
    return {"ok": True, "baked": baked, "target_constraints_muted": not same}


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--list", action="store_true")
    p.add_argument("--source", default=None)
    p.add_argument("--target", default=None)
    p.add_argument("--actions", nargs="*", default=None)
    p.add_argument("--root-motion", choices=["xy", "xyz"], default=None)
    p.add_argument("--hips", default=None)
    p.add_argument("--step", type=int, default=1)
    p.add_argument("--no-clean", dest="clean", action="store_false")
    p.add_argument("--follow", action="store_true")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


----- carried file: scripts/loop_check.py (sha256 02d4301f890a09fdd1057eb728aad1eb001fe87583da864ad5d869971074644d) -----
"""Check that a cycle loops: the pose at the last frame equals the first (no pop), and the motion
across the seam keeps its speed (no hitch). --fix keys every F-curve's first-frame value onto the
last frame. Root-motion clips: --root-motion BONE ignores that bone's X/Y travel.

Compares evaluated poses (constraints, drivers included) per bone in armature space; works on
plain objects too (object transform). Engines drop the duplicate last frame on import ("loop pose").
Usage:
  blender -b f.blend -P loop_check.py -- --object GAME_RIG [--action Walk] [--frames 1 25]
      [--tol-deg 0.5] [--tol-m 0.001] [--root-motion root] [--fix] [--save out.blend]
  MCP: import loop_check; print(loop_check.run(object="GAME_RIG", action="Walk", fix=True))
"""
import math
import os
import sys

import bpy
from bpy_extras import anim_utils
from mathutils import Matrix, Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402


def _poses(ob, f, root=None):
    bpy.context.scene.frame_set(f)
    if ob.type != "ARMATURE":
        return {"<object>": ob.matrix_world.copy()}
    pose = {pb.name: pb.matrix.copy() for pb in ob.pose.bones}
    if root in pose:  # remove the root's ground travel from it and its children (they inherit it)
        t = pose[root].translation.copy()
        t.z = 0.0
        off = Matrix.Translation(-t)
        moved = {root, *(c.name for c in ob.pose.bones[root].children_recursive)}
        pose = {k: (off @ m if k in moved else m) for k, m in pose.items()}
    return pose


def _diff(a, b):
    rot = math.degrees(a.to_quaternion().rotation_difference(b.to_quaternion()).angle)
    return min(rot, 360.0 - rot), (a.translation - b.translation).length


def _w(a, b):
    """Signed angular velocity a -> b (deg, as a vector) so direction reversals are visible."""
    q = a.to_quaternion().rotation_difference(b.to_quaternion())
    if q.w < 0:
        q.negate()
    return Vector(q.to_exponential_map()) * (180.0 / math.pi)


def _check(ob, f0, f1, tol_deg, tol_m, root):
    p0, p1 = _poses(ob, f0, root), _poses(ob, f1, root)
    n0, n1 = _poses(ob, f0 + 1, root), _poses(ob, f1 - 1, root)
    m0, m1 = _poses(ob, f0 + 2, root), _poses(ob, f1 - 2, root)
    pops, hitch = [], []
    for k in p0:
        r, t = _diff(p0[k], p1[k])
        if r > tol_deg or t > tol_m:
            pops.append({"bone": k, "rot_deg": round(r, 3), "loc_m": round(t, 5)})
        # velocities over the 4 frame steps around the seam (f1-2 .. f1 == f0 .. f0+2)
        v1, v2, v3, v4 = _w(m1[k], n1[k]), _w(n1[k], p1[k]), _w(p0[k], n0[k]), _w(n0[k], m0[k])
        a_before, a_seam, a_after = v2 - v1, v3 - v2, v4 - v3
        jerk = (a_seam - (a_before + a_after) / 2).length  # seam accel unlike its neighbours
        kink = jerk > tol_deg and jerk > max(a_before.length, a_after.length)
        # ease-out/ease-in at the seam: speed dips without the motion reversing
        same_dir = v1.dot(v2) > 0 and v2.dot(v3) > 0 and v3.dot(v4) > 0
        lo, hi = min(v2.length, v3.length), min(v1.length, v4.length)
        dip = same_dir and hi - lo > tol_deg and lo < 0.5 * hi
        if kink or dip:
            hitch.append({"bone": k, "deg_per_frame_in": round(v2.length, 3),
                          "deg_per_frame_out": round(v3.length, 3), "kind": "kink" if kink else "dip"})
    pops.sort(key=lambda x: -x["rot_deg"] - 100 * x["loc_m"])
    hitch.sort(key=lambda x: -abs(x["deg_per_frame_in"] - x["deg_per_frame_out"]))
    return pops, hitch


def run(object=None, action=None, frames=None, tol_deg=0.5, tol_m=0.001, root_motion=None, fix=False, **_):
    if not object:
        raise ValueError("--object is required")
    ob = bpy.data.objects[object]
    ad = ob.animation_data
    if action:
        ob.animation_data_create()
        ob.animation_data.action = bpy.data.actions[action]
        ad = ob.animation_data
        if ad.action_slot is None:
            ad.action_slot = next(iter(ad.action_suitable_slots), None)
    if ad is None or ad.action is None:
        raise ValueError(f"{object} has no action")
    act = ad.action
    f0, f1 = (int(frames[0]), int(frames[1])) if frames else (int(round(v)) for v in act.frame_range)
    pops, hitch = _check(ob, f0, f1, tol_deg, tol_m, root_motion)
    res = {"ok": True, "object": ob.name, "action": act.name, "frames": [f0, f1], "loops": not pops,
           "pops": pops[:10], "hitches": hitch[:10]}
    if fix and pops:
        cb = anim_utils.action_get_channelbag_for_slot(act, ad.action_slot)
        ground = set()
        if root_motion and ob.type == "ARMATURE":  # local location axes that point along the ground
            ml = ob.data.bones[root_motion].matrix_local.to_3x3()
            ground = {i for i in range(3) if abs(ml.col[i].normalized().z) < 0.5}
        n = 0
        for fc in cb.fcurves:
            if fc.data_path == f'pose.bones["{root_motion}"].location' and fc.array_index in ground:
                continue  # root travel is the point of a root-motion clip
            fc.keyframe_points.insert(f1, fc.evaluate(f0), options={"REPLACE", "FAST"})
            fc.update()
            n += 1
        pops2, hitch2 = _check(ob, f0, f1, tol_deg, tol_m, root_motion)
        res.update(fixed_curves=n, loops=not pops2, pops=pops2[:10], hitches=hitch2[:10])
    if res["hitches"]:
        res["note"] = "speed changes across the seam: match the tangents (Graph Editor, auto-clamped/cyclic) or re-pose frame 2/N-1"
    bpy.context.scene.frame_set(f0)
    return res


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--object", required=True)
    p.add_argument("--action", default=None)
    p.add_argument("--frames", type=int, nargs=2, default=None)
    p.add_argument("--tol-deg", type=float, default=0.5)
    p.add_argument("--tol-m", type=float, default=0.001)
    p.add_argument("--root-motion", default=None, help="bone whose X/Y travel is ignored")
    p.add_argument("--fix", action="store_true")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


----- carried file: scripts/retarget.py (sha256 37f90283ebd72212af135ec25d866ad92f2537425472ec943a216eca1926bafa) -----
"""Retarget an animated skeleton (mocap/BVH/Mixamo/any rig) onto another rig, constraint-free.

Each mapped target bone gets the source bone's world-space rotation *change from rest* applied to its
own rest orientation (so different rolls, axes, object rotation/scale don't matter); the hips also
get the source hips' translation scaled by the hips-height ratio. Keys are written straight into a
new slotted action (quaternions, linear) on the target. Rest poses must match in spirit (T vs A pose
matters most): pose the target's rest to the source's first, or use a source rest-pose frame.
Bone map: auto (Mixamo, Rigify DEF-/ORG-, UE/Unity-style names, BVH) or a JSON {target: source}.
Usage:
  blender -b f.blend -P retarget.py -- --source Mocap --target GAME_RIG [--map auto|map.json]
      [--frames 1 120] [--in-place] [--name Walk] [--save out.blend]
  blender -b f.blend -P retarget.py -- --source Mocap --target GAME_RIG --show-map
  MCP: import retarget; print(retarget.run(source="Armature", target="GAME_RIG", name="Walk"))
"""
import json
import math
import os
import re
import sys

import bpy
from bpy_extras import anim_utils
from mathutils import Matrix, Quaternion, Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

CANON = {  # normalized core name -> canonical body part
    "hips": "hips", "pelvis": "hips", "root": None, "neck": "neck", "head": "head",
    "shoulder": "shoulder", "clavicle": "shoulder", "collar": "shoulder",
    "upperarm": "upperarm", "arm": "upperarm", "uparm": "upperarm",
    "forearm": "forearm", "lowerarm": "forearm", "elbow": "forearm",
    "hand": "hand", "wrist": "hand",
    "thigh": "thigh", "upleg": "thigh", "upperleg": "thigh", "hip": "thigh",
    "shin": "shin", "leg": "shin", "calf": "shin", "lowerleg": "shin", "knee": "shin",
    "foot": "foot", "ankle": "foot", "toe": "toe", "toebase": "toe", "toes": "toe", "ball": "toe",
}
SPINE = re.compile(r"^(spine\d*|chest|upperchest|torso|abdomen|back)$")


def _split(name):
    """'mixamorig:LeftUpLeg' -> ('upleg', 'L'); 'DEF-upper_arm.L' -> ('upperarm', 'L')."""
    n = re.sub(r"^(mixamorig\d*:|def[-_]|org[-_]|cc_base_|bip0?1[ _]?|b_|bn_)", "", name.lower())
    side = ""
    for pat, s in ((r"(^left|left$|^l[_.]|[_.]l$|\.l\.|_l_)", "L"), (r"(^right|right$|^r[_.]|[_.]r$|\.r\.|_r_)", "R")):
        if re.search(pat, n):
            side = s
            n = re.sub(pat, "", n)
            break
    n = n.replace("left", "").replace("right", "")
    core = re.sub(r"[^a-z0-9]", "", n)
    core = re.sub(r"0+(\d)", r"\1", core)  # spine.001 -> spine1
    return core, side


def _parts(arm):
    """{(part, side): bone}, plus the spine chain (hips -> neck order)."""
    out, spine = {}, []
    for b in arm.data.bones:
        core, side = _split(b.name)
        if SPINE.match(core):
            spine.append(b)
            continue
        part = CANON.get(core) or CANON.get(re.sub(r"\d+$", "", core))
        if part and (part, side) not in out:
            out[(part, side)] = b.name
    spine.sort(key=lambda b: len(b.parent_recursive))
    return out, [b.name for b in spine]


def auto_map(src, tgt):
    sp, ss = _parts(src)
    tp, ts = _parts(tgt)
    m = {tb: sp[k] for k, tb in tp.items() if k in sp}
    for i, tb in enumerate(ts):  # spine chains of different lengths map proportionally
        if ss:
            m[tb] = ss[round(i * (len(ss) - 1) / max(1, len(ts) - 1))]
    sn = {_split(b.name): b.name for b in src.data.bones}
    for b in tgt.data.bones:  # same normalized name (fingers, extras) maps directly
        if b.name not in m and _split(b.name) in sn:
            m[b.name] = sn[_split(b.name)]
    hips = tp.get(("hips", ""))
    return m, hips


def _rot(mat):
    return mat.to_3x3().normalized().to_quaternion()


def run(source=None, target=None, map="auto", frames=None, in_place=False, name=None, show_map=False, **_):
    bx.object_mode()
    if not source or not target:
        raise ValueError("--source and --target are required")
    src, tgt = bpy.data.objects[source], bpy.data.objects[target]
    if map == "auto":
        bmap, hips = auto_map(src, tgt)
    else:
        with open(bpy.path.abspath(map), encoding="utf-8") as f:
            bmap = json.load(f)
        hips = auto_map(src, tgt)[1]
        hips = hips if hips in bmap else None
    bmap = {t: s for t, s in bmap.items() if t in tgt.data.bones and s in src.data.bones}
    key_parts = ("hips", "upperarm", "forearm", "thigh", "shin", "head")
    tparts = _parts(tgt)[0]
    missing = sorted(f"{p}{'.' + sd if sd else ''}" for (p, sd), b in tparts.items() if p in key_parts and b not in bmap)
    if show_map:
        return {"ok": True, "map": bmap, "hips": hips, "unmapped_key_parts": missing}
    if not bmap:
        raise ValueError("no bones mapped: pass --map map.json {target_bone: source_bone}")
    act_src = src.animation_data.action if src.animation_data else None
    if frames:
        f0, f1 = int(frames[0]), int(frames[1])
    elif act_src:
        f0, f1 = (int(round(v)) for v in act_src.frame_range)
    else:
        raise ValueError("source has no action: pass --frames")
    tw_rot = _rot(tgt.matrix_world)
    order = sorted(tgt.data.bones, key=lambda b: len(b.parent_recursive))  # parents first
    rest_rel = {b.name: (b.parent.matrix_local.inverted() @ b.matrix_local if b.parent else b.matrix_local.copy())
                for b in order}
    t_rest_w = {b: _rot(tgt.matrix_world @ tgt.data.bones[b].matrix_local) for b in bmap}
    sc = bpy.context.scene
    sc.frame_set(f0)
    s_rest_w = {s: _rot(src.matrix_world @ src.data.bones[s].matrix_local) for s in bmap.values()}
    ratio = 1.0
    if hips:
        sh = (src.matrix_world @ src.data.bones[bmap[hips]].head_local).z
        th = (tgt.matrix_world @ tgt.data.bones[hips].head_local).z
        ratio = th / sh if abs(sh) > 1e-6 else 1.0
        s_hips_rest = src.matrix_world @ src.data.bones[bmap[hips]].head_local
        t_hips_rest = tgt.matrix_world @ tgt.data.bones[hips].head_local
    keys = {b: [] for b in bmap}
    locs = []
    err = 0.0
    for f in range(f0, f1 + 1):
        sc.frame_set(f)
        pose = {}
        for b in order:
            M_parent = pose.get(b.parent.name, Matrix.Identity(4)) if b.parent else Matrix.Identity(4)
            base = M_parent @ rest_rel[b.name]
            if b.name not in bmap:
                pose[b.name] = base
                continue
            s = bmap[b.name]
            sw = _rot(src.matrix_world @ src.pose.bones[s].matrix)
            dw = sw @ s_rest_w[s].inverted() @ t_rest_w[b.name]  # source's change from rest, on our rest
            da = tw_rot.inverted() @ dw
            lq = _rot(base).inverted() @ da
            prev = keys[b.name][-1][1] if keys[b.name] else None
            if prev is not None and lq.dot(prev) < 0:
                lq.negate()  # keep quaternions continuous for linear interpolation
            loc = Vector()
            if b.name == hips and not in_place:
                hs = src.matrix_world @ src.pose.bones[s].head
                want_w = t_hips_rest + (hs - s_hips_rest) * ratio
                want_a = tgt.matrix_world.inverted() @ want_w
                loc = base.to_3x3().inverted() @ (want_a - base.translation)
                locs.append((f, loc.copy()))
            pose[b.name] = base @ Matrix.Translation(loc) @ lq.to_matrix().to_4x4()
            keys[b.name].append((f, lq))
            got = tw_rot @ _rot(pose[b.name])
            a = (got @ t_rest_w[b.name].inverted()).rotation_difference(sw @ s_rest_w[s].inverted()).angle
            err = max(err, math.degrees(min(a, 2 * math.pi - a)))  # q and -q are the same rotation
    name = name or (act_src.name if act_src else "Retarget")
    act = bpy.data.actions.new(f"{tgt.name}|{name}")
    act.use_fake_user = True
    tgt.animation_data_create()
    tgt.animation_data.action = act
    slot = tgt.animation_data.action_slot or act.slots.new(id_type="OBJECT", name=tgt.name)
    tgt.animation_data.action_slot = slot
    cb = anim_utils.action_ensure_channelbag_for_slot(act, slot)

    def write(path, idx, group, pts):
        fc = cb.fcurves.ensure(path, index=idx, group_name=group)
        fc.keyframe_points.add(len(pts))
        fc.keyframe_points.foreach_set("co", [v for p in pts for v in p])
        fc.keyframe_points.foreach_set("interpolation", [bpy.types.Keyframe.bl_rna.properties["interpolation"].enum_items["LINEAR"].value] * len(pts))
        fc.update()
    for b, ks in keys.items():
        tgt.pose.bones[b].rotation_mode = "QUATERNION"
        for i in range(4):
            write(f'pose.bones["{b}"].rotation_quaternion', i, b, [(f, q[i]) for f, q in ks])
    if locs:
        for i in range(3):
            write(f'pose.bones["{hips}"].location', i, hips, [(f, v[i]) for f, v in locs])
    sc.frame_set(f0)
    return {"ok": True, "action": act.name, "frames": [f0, f1], "mapped": len(bmap), "hips": hips,
            "hips_scale": round(ratio, 4), "unmapped_key_parts": missing, "max_error_deg": round(err, 3)}


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--source", required=True)
    p.add_argument("--target", required=True)
    p.add_argument("--map", default="auto", help="auto or JSON file {target_bone: source_bone}")
    p.add_argument("--frames", type=int, nargs=2, default=None)
    p.add_argument("--in-place", action="store_true", help="no hips translation")
    p.add_argument("--name", default=None)
    p.add_argument("--show-map", action="store_true")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


