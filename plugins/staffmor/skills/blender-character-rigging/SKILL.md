---
name: blender-character-rigging
description: "Character rigging in Blender 5.3 - Rigify metarig fit/generate, bone naming/roll/collections, DEF/MCH/control layers, IK/FK, robust skinning (heat + proxy fallback), weight-painting rules, correctives, engine game skeletons (Unity, Unreal, Roblox R15), rig validation and deformation stress tests. Use for armature, skinning or weights tasks. Use it to use Blender Character Rigging for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Character Rigging

Character rigging in Blender 5.3 - Rigify metarig fit/generate, bone naming/roll/collections, DEF/MCH/control layers, IK/FK, robust skinning (heat + proxy fallback), weight-painting rules, correctives, engine game skeletons (Unity, Unreal, Roblox R15), rig validation and deformation stress tests. Use for armature, skinning or weights tasks.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-character-rigging
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-character-rigging/SKILL.md
- SKILL.md sha256: c10ccac932b023af9c3252e2a46b0bb9c8bb2cd706ecfcad0ae3ac8eba0a1a3d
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

----- carried file: SKILL.md (sha256 c10ccac932b023af9c3252e2a46b0bb9c8bb2cd706ecfcad0ae3ac8eba0a1a3d) -----
---
name: blender-character-rigging
description: Character rigging in Blender 5.3 - Rigify metarig fit/generate, bone naming/roll/collections, DEF/MCH/control layers, IK/FK, robust skinning (heat + proxy fallback), weight-painting rules, correctives, engine game skeletons (Unity, Unreal, Roblox R15), rig validation and deformation stress tests. Use for armature, skinning or weights tasks.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Character Rigging

The execution model is in `blender-core`. Faces and shape keys are in `blender-facial-shapekeys`, animation in `blender-animation`.

## Pipeline (scripts chain; each returns JSON)
1. **Prepare the mesh**: scale applied, facing **-Y**, feet at Z=0, centered on X=0, symmetric, in T- or A-pose (A-pose 30–45° deforms shoulders better). Run `blender-asset-qa` first.
2. **Metarig**: `scripts/rigify_build.py -- --add basic_human --fit Body` (`human` adds a full face rig; for games use `--no-face` + shape keys).
3. **Place the joints** (the fit only scales). Edit bones in X-ray against the mesh: joints sit at the **pivot of rotation** (inside the volume, not on the surface). The elbow and knee need a slight bend toward their natural direction (elbow back, knee forward) so the IK solves the right way. Symmetrize: `bpy.ops.armature.symmetrize()`. Check with `look` (`shading="xray"`).
4. **Generate**: `--metarig META_Body --generate` gives `RIG_Body` (control rig: FK/IK, IK/FK snapping, tweak bones, bone collections).
5. **Skin**: `scripts/bind_mesh.py -- --armature RIG_Body --meshes Body`. It uses heat weights, switches to the voxel-proxy transfer automatically when heat fails (non-manifold, kitbashed or AI meshes), then cleans to 4 influences and normalizes.
6. **Stress test**: `scripts/stress_poses.py -- --armature RIG_Body`, then `look(mode="frames", frames=[1,10,20,30,40,50])`. Fix collapsing elbows, candy-wrapped forearms, a sunken shoulder or a hip crease (below).
7. **Engine skeleton**: `rigify_build.py -- --rig RIG_Body --game-skeleton` gives `GAME_RIG_Body` = `root` + DEF bones in a clean hierarchy, with `DEF-` stripped, constrained to the control rig and with the meshes re-targeted. Animate with the control rig, then bake to the game skeleton and export it (`blender-animation` → `blender-export-pipelines`).
8. **Validate**: `scripts/rig_check.py -- --armature GAME_RIG_Body --profile unity|unreal|roblox [--fix]`.

## Bone rules
- **Layers of a production rig**: `DEF` (deforming, the only ones exported), `ORG` (original metarig copy), `MCH` (mechanism helpers), controls (what animators touch). Never weight to control/MCH bones.
- **Naming**: `.L`/`.R` suffixes (mirror tools, Rigify and `rig_check` depend on them). Unique, ASCII. Bone collections (`arm.collections.new("FK")`, `bcoll.assign(bone)`) replace the old bone layers.
- **Roll**: consistent local axes. Y points down the bone; recalc with `armature.calculate_roll(type="GLOBAL_POS_Z")` for limbs, or per chain. Mirrored bones must have mirrored roll (`rig_check` flags this).
- **Chains**: connected parent→child for limbs. Spine 3–5 bones, neck 1–2. Twist bones on the forearm and upper arm (Rigify's `.001` segments) prevent candy-wrapping.
- The root bone sits at the origin, Y-forward, carries no weights, and is used for root motion.
- **Scale**: armature object scale 1, rotation 0. Apply before skinning. Non-uniform bone scale animation breaks engines.

## Weight painting rules (what pros check)
- ≤ 4 influences per vertex (mobile/Roblox), ≤ 8 on PC if the engine supports it. Always normalized. Weights below 0.01 removed.
- **Smooth falloff across joints**: a 50/50 blend at the joint line, fading over ~1–2 edge loops. A hard 1/0 cut shows a crease; too wide gives rubbery limbs.
- **Elbows/knees**: weight the outer side to the upper bone longer so the joint keeps volume. Add a helper/corrective bone or corrective shape for sharp bends.
- **Shoulders**: blend the clavicle, upper arm and spine. Test arms raised above the head (stress frame 10).
- **Hips**: the thigh-pelvis blend in front stays tight (crease) and soft at the back (glutes).
- **Head/neck**: rigid head (100% head bone above the jawline), smooth neck blend. Props (helmets, armor plates) get 100% weight to a single bone, so they stay rigid with no stretching.
- **Mirror**: paint one side, then `object.vertex_group_mirror(all_groups=True, flip_group_names=True, use_topology=False)`, or work with X-mirror on.
- **Tools** (live): Weight Paint mode with auto-normalize on (5.3 default, with Multi-Paint and Mirror Vertex Groups; brushes `Add Weight`/`Set Weight`, plus automasking), the gradient tool, Smooth (`vertex_group_smooth`), Levels, and `object.data_transfer` from a good mesh (clothing gets its weights from the body).

## Correctives (beyond weights)
Corrective shape keys driven by bone rotation fix elbows, knees and shoulders in hero rigs. Sculpt the fix in the posed state (`modifier_apply_as_shapekey` or the Corrective Shape Keys add-on approach), then drive the key value from the bone's local rotation (driver `TRANSFORMS` var `ROT_X` in `LOCAL_SPACE`, mapped from 0 at rest to 1 at full bend). Games: correctives export as blendshapes. Drive them in the engine (UE Pose Driver / Unity script) or bake them into the animation.

## Engine skeleton specifics
- **Unity Humanoid**: Hips → Spine → Chest → Neck → Head, plus limbs. The game skeleton maps automatically (`rig_check --profile unity` shows the mapping). T-pose bind pose recommended.
- **Unreal**: retarget to the UE5 Mannequin with IK Retargeter. Matching names (`pelvis`, `spine_01`, `thigh_l`...) speeds up chain mapping (`--profile unreal` lists the gaps). No leaf bones.
- **Roblox R15**: a fixed hierarchy and names (`LowerTorso`, `UpperTorso`, `LeftUpperArm`...), `Root > HumanoidRootNode > LowerTorso`, no weights on Root, ≤ 4 influences. Build it manually or from Roblox's Blender template rather than Rigify. Details are in `blender-export-pipelines/references/roblox.md`.

## Gotchas
- `rigify_generate` needs the metarig **selected and active** (`temp_override` isn't enough). The scripts handle this.
- "Bone Heat Weighting: failed to find solution" comes from non-manifold, intersecting parts or tiny scale. `bind_mesh.py` falls back to proxy. Fix the scale first.
- Meshes parented with "Keep Transform" but with unapplied scale get a double transform. Apply the scale before parenting.
- Modifier order: Armature should come **after** shape-key-like deforms and **before** Subdivision/Corrective Smooth (Corrective Smooth after Armature reduces collapsing).
- 5.0: `bone.select` is gone. Use `pose_bone.select` or `edit_bone.select`. `bone.hide` affects edit bones too.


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


----- carried file: scripts/bind_mesh.py (sha256 1da27ab64d659ee624ca4682ecba508b85fc9b3be32726279c74a689520b12b5) -----
"""Skin meshes to an armature with robust automatic weights, then clean them for engines.

Methods: auto (bone heat), proxy (voxel-remeshed manifold proxy gets heat weights, transferred
back - use for non-manifold/AI/kitbashed meshes or when heat fails), envelope, empty (groups only).
auto falls back to proxy when heat weighting leaves verts unweighted.
Cleanup: remove weights < --clean, limit to --limit influences, normalize.
Usage:
  blender -b f.blend -P bind_mesh.py -- --armature RIG --meshes Body Head [--method auto|proxy|envelope|empty]
      [--limit 4] [--clean 0.01] [--save out.blend]
  MCP: import bind_mesh; print(bind_mesh.run(armature="rig", meshes=["Body"]))
"""
import os
import sys

import bpy

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402


def _ctx(ob):
    return bpy.context.temp_override(object=ob, active_object=ob, selected_objects=[ob],
                                     selected_editable_objects=[ob])


def unweighted(me_ob, arm):
    deform = {b.name for b in arm.data.bones if b.use_deform}
    gi = {g.index for g in me_ob.vertex_groups if g.name in deform}
    return sum(1 for v in me_ob.data.vertices if not any(g.group in gi and g.weight > 1e-4 for g in v.groups))


def _parent(meshes, arm, kind):
    bx.select_only(meshes + [arm], active=arm)
    return bpy.ops.object.parent_set(type=kind, keep_transform=True)


def _proxy_weights(ob, arm):
    proxy = ob.copy()
    proxy.data = ob.data.copy()
    proxy.modifiers.clear()
    proxy.vertex_groups.clear()
    proxy.parent = None
    proxy.matrix_world = ob.matrix_world
    bpy.context.scene.collection.objects.link(proxy)
    bpy.context.view_layer.update()
    proxy.data.remesh_voxel_size = max(ob.dimensions) / 150
    with _ctx(proxy):
        bpy.ops.object.voxel_remesh()
    _parent([proxy], arm, "ARMATURE_AUTO")
    ob.vertex_groups.clear()
    dt = ob.modifiers.new("WeightTransfer", "DATA_TRANSFER")
    dt.object = proxy
    dt.use_vert_data = True
    dt.data_types_verts = {"VGROUP_WEIGHTS"}
    dt.vert_mapping = "POLYINTERP_NEAREST"
    dt.layers_vgroup_select_src = "ALL"
    dt.layers_vgroup_select_dst = "NAME"
    with _ctx(ob):
        bpy.ops.object.datalayout_transfer(modifier=dt.name)
        bpy.ops.object.modifier_move_to_index(modifier=dt.name, index=0)
        bpy.ops.object.modifier_apply(modifier=dt.name)
    bpy.data.objects.remove(proxy)


def cleanup(ob, limit=4, clean=0.01):
    if not ob.vertex_groups:
        return
    with _ctx(ob):
        bpy.ops.object.vertex_group_clean(group_select_mode="ALL", limit=clean, keep_single=True)
        bpy.ops.object.vertex_group_limit_total(group_select_mode="ALL", limit=limit)
        bpy.ops.object.vertex_group_normalize_all(group_select_mode="ALL", lock_active=False)


def run(armature=None, meshes=None, method="auto", limit=4, clean=0.01, **_):
    bx.object_mode()
    arm = bpy.data.objects[armature]
    obs = bx.objects(meshes)
    for ob in obs:  # clean slate: remove previous armature mods / parent
        for m in [m for m in ob.modifiers if m.type == "ARMATURE"]:
            ob.modifiers.remove(m)
    report = {}
    if method in ("auto", "envelope", "empty"):
        kind = {"auto": "ARMATURE_AUTO", "envelope": "ARMATURE_ENVELOPE", "empty": "ARMATURE_NAME"}[method]
        _parent(obs, arm, kind)
    for ob in obs:
        used = method
        if method == "proxy" or (method == "auto" and unweighted(ob, arm) > 0.02 * len(ob.data.vertices)):
            used = "proxy"
            _proxy_weights(ob, arm)
            if not any(m.type == "ARMATURE" for m in ob.modifiers):
                _parent([ob], arm, "ARMATURE_NAME")
        if method != "empty":
            cleanup(ob, limit, clean)
        mx = max((sum(1 for g in v.groups if g.weight > 1e-4) for v in ob.data.vertices), default=0)
        report[ob.name] = {"method": used, "groups": len(ob.vertex_groups),
                           "unweighted_verts": unweighted(ob, arm), "max_influences": mx}
    bx.select_only([arm])
    return {"ok": True, "armature": arm.name, "meshes": report}


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--armature", required=True)
    p.add_argument("--meshes", nargs="*", default=None)
    p.add_argument("--method", default="auto", choices=["auto", "proxy", "envelope", "empty"])
    p.add_argument("--limit", type=int, default=4)
    p.add_argument("--clean", type=float, default=0.01)
    p.add_argument("--save", default=None)
    bx.cli(run, p)


----- carried file: scripts/rig_check.py (sha256 e1b53e9626e1ab58c94f5a97c88bcbad74b2f416bf685bf648ec83234b9a0acf) -----
"""Validate a skeleton + its skinned meshes for animation/engine export; optional safe fixes.

Skeleton: applied transforms, single root at origin, zero-length bones, L/R pairs + mirrored
roll, deform count, constraints on deform bones (need baking), profile naming (roblox R15,
unity humanoid, unreal mannequin).
Skin: unweighted verts, >N influences, non-normalized, weights on non-deform/root bones,
groups without bones, L/R weight asymmetry.
Usage:
  blender -b f.blend -P rig_check.py -- --armature RIG [--meshes Body] [--profile game|roblox|unity|unreal]
      [--fix] [--limit 4] [--save out.blend]
  MCP: import rig_check; print(rig_check.run(armature="GAME_rig", profile="unity"))
"""
import os
import re
import sys

import bpy
from mathutils.kdtree import KDTree

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

R15 = ["LowerTorso", "UpperTorso", "Head", "LeftUpperArm", "LeftLowerArm", "LeftHand", "RightUpperArm",
       "RightLowerArm", "RightHand", "LeftUpperLeg", "LeftLowerLeg", "LeftFoot", "RightUpperLeg",
       "RightLowerLeg", "RightFoot"]
# Unity Humanoid required bones -> name patterns commonly seen (Rigify/Mixamo/UE/Blender)
HUMANOID = {
    "Hips": r"hips|pelvis$|^spine$|root_?hips", "Spine": r"spine(\.001|_01|1)?$|^spine$",
    "Head": r"head$|^spine\.006$", "LeftUpperLeg": r"(thigh|upleg|upperleg|upper_leg)[._]?l|left.?(up|upper).?leg",
    "LeftLowerLeg": r"(shin|calf|^leg|lowerleg|lower_leg)[._]?l|left.?(lower)?leg$",
    "LeftFoot": r"foot[._]?l|left.?foot", "RightUpperLeg": r"(thigh|upleg|upperleg|upper_leg)[._]?r|right.?(up|upper).?leg",
    "RightLowerLeg": r"(shin|calf|lowerleg|lower_leg)[._]?r|right.?(lower)?leg$",
    "RightFoot": r"foot[._]?r|right.?foot", "LeftUpperArm": r"(upper_?arm|upperarm|^arm)[._]?l|left.?arm",
    "LeftLowerArm": r"(forearm|lowerarm|lower_arm)[._]?l|left.?fore.?arm", "LeftHand": r"hand[._]?l|left.?hand",
    "RightUpperArm": r"(upper_?arm|upperarm|^arm)[._]?r|right.?arm",
    "RightLowerArm": r"(forearm|lowerarm|lower_arm)[._]?r|right.?fore.?arm", "RightHand": r"hand[._]?r|right.?hand",
}
UE = ["root", "pelvis", "spine_01", "spine_02", "spine_03", "neck_01", "head", "clavicle_l", "upperarm_l",
      "lowerarm_l", "hand_l", "clavicle_r", "upperarm_r", "lowerarm_r", "hand_r", "thigh_l", "calf_l",
      "foot_l", "ball_l", "thigh_r", "calf_r", "foot_r", "ball_r"]


def _mirror(name):
    for a, b in ((".L", ".R"), ("_L", "_R"), (".l", ".r"), ("_l", "_r"), ("Left", "Right"), ("left", "right")):
        if a in name:
            return name.replace(a, b)
        if b in name:
            return name.replace(b, a)
    return None


def run(armature=None, meshes=None, profile="game", fix=False, limit=4, **_):
    bx.object_mode()
    arm = bpy.data.objects[armature]
    bones = arm.data.bones
    errors, warnings = [], []
    if any(abs(s - 1) > 1e-4 for s in arm.scale) or any(abs(r) > 1e-4 for r in arm.rotation_euler):
        errors.append(f"armature object transform not applied (scale {tuple(arm.scale)}, rot {tuple(arm.rotation_euler)})")
    roots = [b for b in bones if b.parent is None]
    deform = [b for b in bones if b.use_deform]
    if len([b for b in roots if b.use_deform or b.children]) > 1:
        warnings.append(f"{len(roots)} root bones {[b.name for b in roots][:5]} - engines expect one hierarchy root")
    if roots and (arm.matrix_world @ roots[0].head_local).length > 1e-3:
        warnings.append(f"root bone '{roots[0].name}' not at world origin")
    zero = [b.name for b in bones if b.length < 1e-5]
    if zero:
        errors.append(f"zero-length bones: {zero[:10]}")
    unpaired, roll_bad = [], []
    for b in bones:
        m = _mirror(b.name)
        if m and m != b.name:
            if m not in bones:
                unpaired.append(b.name)
    if unpaired:
        warnings.append(f"L/R bones without mirror partner: {unpaired[:10]}")
    # mirrored roll check in edit mode data (z-axis of mirrored bones should mirror)
    for b in bones:
        m = _mirror(b.name)
        if m and m in bones and b.name < m:
            za, zb = b.z_axis, bones[m].z_axis
            if abs(za.x + zb.x) > 0.05 or abs(za.y - zb.y) > 0.05 or abs(za.z - zb.z) > 0.05:
                roll_bad.append(b.name)
    if roll_bad:
        warnings.append(f"asymmetric bone roll vs mirror: {roll_bad[:10]} (recalc roll / symmetrize)")
    constrained = [pb.name for pb in arm.pose.bones if arm.data.bones[pb.name].use_deform
                   and any(c.enabled for c in pb.constraints)]  # muted = already baked (bake_action)
    if constrained:
        warnings.append(f"{len(constrained)} deform bones have constraints - bake animation before export")
    names = [b.name for b in deform]
    prof = {}
    if profile == "roblox":
        missing = [n for n in R15 if n not in bones]
        prof["r15_missing"] = missing
        if missing:
            errors.append(f"R15 bones missing: {missing}")
    elif profile == "unity":
        mapped = {}
        for k, p in HUMANOID.items():  # one bone per slot (Rigify 'spine' is the hips, not Spine too)
            mapped[k] = next((n for n in names if re.search(p, n, re.I) and n not in mapped.values()), None)
        prof["humanoid_map"] = mapped
        miss = [k for k, v in mapped.items() if v is None]
        if miss:
            warnings.append(f"Humanoid auto-map may fail for: {miss} (map manually in Unity Avatar)")
    elif profile == "unreal":
        missing = [n for n in UE if n not in bones]
        prof["mannequin_missing"] = missing
        if missing:
            warnings.append(f"{len(missing)} UE mannequin names missing - IK Retargeter needs manual chains")
    if len(deform) > 300:
        warnings.append(f"{len(deform)} deform bones - heavy for games")

    skin = {}
    obs = bx.objects(meshes) if meshes else [o for o in bpy.data.objects if o.type == "MESH" and any(
        m.type == "ARMATURE" and m.object == arm for m in o.modifiers)]
    deform_names = {b.name for b in deform}
    root_names = {b.name for b in roots}
    for ob in obs:
        if fix:
            from bind_mesh import cleanup
            cleanup(ob, limit=limit, clean=0.001)
            for g in [g for g in ob.vertex_groups if g.name not in bones]:
                ob.vertex_groups.remove(g)
        gi = {g.index: g.name for g in ob.vertex_groups}
        unw = over = unnorm = on_root = on_nondeform = 0
        for v in ob.data.vertices:
            ws = [(gi.get(g.group), g.weight) for g in v.groups if g.weight > 1e-4]
            dws = [w for n, w in ws if n in deform_names]
            unw += not dws
            over += len(dws) > limit
            unnorm += bool(dws) and abs(sum(dws) - 1) > 0.01
            on_root += any(n in root_names for n, _ in ws)
            on_nondeform += any(n in bones and n not in deform_names for n, _ in ws)
        orphan_groups = [g.name for g in ob.vertex_groups if g.name not in bones]
        empty_deform = [n for n in deform_names if n not in ob.vertex_groups]
        # symmetry: weight of X at v vs mirrored group at mirrored vertex
        asym = 0
        kd = KDTree(len(ob.data.vertices))
        for v in ob.data.vertices:
            kd.insert(v.co, v.index)
        kd.balance()
        verts = ob.data.vertices
        for v in verts[:: max(1, len(verts) // 2000)]:
            co = v.co.copy()
            co.x = -co.x
            _, j, d = kd.find(co)
            if j is None or d > 1e-3 or v.co.x < 1e-4:
                continue
            a = {gi.get(g.group): g.weight for g in v.groups}
            b = {gi.get(g.group): g.weight for g in verts[j].groups}
            for n, w in a.items():
                m = _mirror(n) if n else None
                if m and abs(w - b.get(m, 0)) > 0.1:
                    asym += 1
                    break
        s = {"verts": len(verts), "unweighted": unw, f"over_{limit}": over, "not_normalized": unnorm,
             "weights_on_root": on_root, "weights_on_nondeform": on_nondeform,
             "groups_without_bone": orphan_groups[:10], "asymmetric_verts_sampled": asym,
             "deform_bones_without_group": len(empty_deform)}
        skin[ob.name] = s
        if unw:
            errors.append(f"{ob.name}: {unw} unweighted verts (they won't move)")
        if over:
            errors.append(f"{ob.name}: {over} verts > {limit} influences")
        if unnorm:
            warnings.append(f"{ob.name}: {unnorm} verts with weights not summing to 1")
        if on_root and profile == "roblox":
            errors.append(f"{ob.name}: {on_root} verts weighted to root (Roblox forbids)")
        if orphan_groups:
            warnings.append(f"{ob.name}: vertex groups without bones {orphan_groups[:5]}")
        if asym:
            warnings.append(f"{ob.name}: ~{asym} sampled verts with asymmetric L/R weights (mirror weights?)")
    return {"ok": True, "pass": not errors, "errors": errors, "warnings": warnings,
            "bones": len(bones), "deform_bones": len(deform), "profile": prof, "skin": skin, "fixed": fix}


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--armature", required=True)
    p.add_argument("--meshes", nargs="*", default=None)
    p.add_argument("--profile", default="game", choices=["game", "roblox", "unity", "unreal"])
    p.add_argument("--fix", action="store_true")
    p.add_argument("--limit", type=int, default=4)
    p.add_argument("--save", default=None)
    bx.cli(run, p)


----- carried file: scripts/rigify_build.py (sha256 66c242c512da7b10222feb859e11deb10a3c6273652eceb275357ccd7c8a6efc) -----
"""Rigify pipeline: add + fit metarig, generate control rig, build an engine-ready game skeleton.

Steps (combine freely):
  --add TYPE      add metarig (basic_human | human | basic_quadruped | horse | wolf | cat | bird | shark)
  --fit MESH      scale/center the metarig to the mesh height (joint placement is still yours)
  --no-face       remove the face rig from 'human' (games: use shape keys or a light face rig)
  --generate      generate the control rig from --metarig (or the one just added)
  --game-skeleton build GAME_<rig>: clean hierarchy of root + DEF bones (prefix stripped),
                  Copy Transforms to the control rig; re-targets skinned meshes to it.
Usage:
  blender -b f.blend -P rigify_build.py -- --add basic_human --fit Body --generate --game-skeleton [--save out.blend]
  MCP: import rigify_build as r; print(r.run(add="basic_human", fit="Body", generate=True))
After --add/--fit: place joints (edit bones) to the mesh, check with look (xray), then --generate.
"""
import os
import sys

import addon_utils
import bpy
from mathutils import Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

ADD_OPS = {"basic_human": "armature_basic_human_metarig_add", "human": "armature_human_metarig_add",
           "basic_quadruped": "armature_basic_quadruped_metarig_add", "horse": "armature_horse_metarig_add",
           "wolf": "armature_wolf_metarig_add", "cat": "armature_cat_metarig_add",
           "bird": "armature_bird_metarig_add", "shark": "armature_shark_metarig_add"}


def _ensure_rigify():
    if "rigify" not in bpy.context.preferences.addons:
        addon_utils.enable("rigify", default_set=True, persistent=False)


def _bounds(ob):
    bpy.context.view_layer.update()
    pts = [ob.matrix_world @ Vector(c) for c in ob.bound_box]
    lo = Vector((min(p.x for p in pts), min(p.y for p in pts), min(p.z for p in pts)))
    hi = Vector((max(p.x for p in pts), max(p.y for p in pts), max(p.z for p in pts)))
    return lo, hi


def _fit(meta, mesh):
    lo, hi = _bounds(mesh)
    ml, mh = _bounds(meta)
    s = (hi.z - lo.z) / max(mh.z - ml.z, 1e-6)
    meta.scale = (s, s, s)
    bpy.context.view_layer.update()
    ml, mh = _bounds(meta)
    meta.location += Vector(((lo.x + hi.x) / 2 - (ml.x + mh.x) / 2, (lo.y + hi.y) / 2 - (ml.y + mh.y) / 2,
                             lo.z - ml.z))
    bx.select_only([meta])
    bpy.ops.object.transform_apply(location=False, rotation=True, scale=True)
    return round(s, 4)


def _remove_face(meta):
    bx.select_only([meta])
    bpy.ops.object.mode_set(mode="EDIT")
    eb = meta.data.edit_bones
    face = eb.get("face")
    n = 0
    if face:
        for b in [face] + list(face.children_recursive):
            eb.remove(b)
            n += 1
    bpy.ops.object.mode_set(mode="OBJECT")
    return n


def _generate(meta):
    _ensure_rigify()
    bx.select_only([meta])
    res = bpy.ops.pose.rigify_generate()
    if res != {"FINISHED"}:
        raise RuntimeError("rigify_generate failed (check metarig bone types / Rigify messages)")
    rig = meta.data.rigify_target_rig
    return rig


def game_skeleton(rig, strip=True):
    """root + DEF bones with DEF-only parenting, constrained to the control rig."""
    name = f"GAME_{rig.name}"
    old = bpy.data.objects.get(name)
    if old:
        bpy.data.objects.remove(old)
    arm = bpy.data.armatures.new(name)
    gs = bpy.data.objects.new(name, arm)
    for c in rig.users_collection:
        c.objects.link(gs)
    gs.matrix_world = rig.matrix_world
    defs = [b for b in rig.data.bones if b.use_deform]
    names = {b.name for b in defs}

    def deform_parent(b):
        p = b.parent
        while p:
            if p.name in names and p.name != b.name:
                return p.name
            cand = "DEF-" + p.name[4:] if p.name.startswith(("ORG-", "MCH-")) else None
            if cand in names and cand != b.name:
                return cand
            p = p.parent
        return None

    new = (lambda n: n[4:] if strip and n.startswith("DEF-") else n)
    bx.select_only([gs])
    bpy.ops.object.mode_set(mode="EDIT")
    eb = arm.edit_bones
    root = eb.new("root")
    root.head, root.tail = (0, 0, 0), (0, 0.1 * max(rig.dimensions.z, 0.1), 0)
    root.use_deform = False
    for b in defs:
        e = eb.new(new(b.name))
        e.head, e.tail = b.head_local, b.tail_local
        e.matrix = b.matrix_local
        e.use_deform = True
    for b in defs:
        e = eb[new(b.name)]
        par = deform_parent(b)
        e.parent = eb[new(par)] if par else root
        e.use_connect = False
    bpy.ops.object.mode_set(mode="OBJECT")
    for b in defs:
        c = gs.pose.bones[new(b.name)].constraints.new("COPY_TRANSFORMS")
        c.target, c.subtarget = rig, b.name
    rc = gs.pose.bones["root"].constraints.new("COPY_TRANSFORMS")
    rc.target, rc.subtarget = rig, "root" if "root" in rig.pose.bones else ""
    # re-target skinned meshes
    moved = []
    for ob in bpy.data.objects:
        for m in ob.modifiers:
            if m.type == "ARMATURE" and m.object == rig:
                m.object = gs
                if strip:
                    for g in ob.vertex_groups:
                        if g.name.startswith("DEF-"):
                            g.name = g.name[4:]
                if ob.parent == rig:
                    mw = ob.matrix_world.copy()
                    ob.parent = gs
                    ob.matrix_world = mw
                moved.append(ob.name)
    return gs, len(defs), moved


def run(add=None, metarig=None, fit=None, no_face=False, generate=False, game_skel=False,
        rig=None, strip_prefix=True, **_):
    bx.object_mode()
    _ensure_rigify()
    out = {"ok": True}
    meta = bpy.data.objects[metarig] if metarig else None
    if add:
        getattr(bpy.ops.object, ADD_OPS[add])()
        meta = bpy.context.view_layer.objects.active
        meta.name = f"META_{fit}" if fit else "metarig"
        out["metarig"] = meta.name
    if fit and meta:
        out["fit_scale"] = _fit(meta, bpy.data.objects[fit])
    if no_face and meta:
        out["face_bones_removed"] = _remove_face(meta)
    if generate:
        if meta is None:
            raise ValueError("--generate needs --metarig or --add")
        r = _generate(meta)
        r.name = f"RIG_{fit}" if fit else r.name
        meta.hide_set(True)
        out["rig"] = r.name
        out["bones"] = len(r.data.bones)
        out["deform_bones"] = sum(b.use_deform for b in r.data.bones)
        rig = r.name
    if game_skel:
        gs, n, moved = game_skeleton(bpy.data.objects[rig], strip_prefix)
        out["game_skeleton"] = {"name": gs.name, "bones": n + 1, "retargeted_meshes": moved}
    return out


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--add", choices=list(ADD_OPS), default=None)
    p.add_argument("--metarig", default=None)
    p.add_argument("--fit", default=None, help="mesh to fit the metarig to")
    p.add_argument("--no-face", action="store_true")
    p.add_argument("--generate", action="store_true")
    p.add_argument("--game-skeleton", dest="game_skel", action="store_true")
    p.add_argument("--rig", default=None, help="existing generated rig (for --game-skeleton)")
    p.add_argument("--keep-prefix", dest="strip_prefix", action="store_false")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


----- carried file: scripts/stress_poses.py (sha256 71998a915aa95e20c20ab64bd6faff97e2bb95f8a7e7d7a832fa7973567b6bb8) -----
"""Create a QA_Stress action with extreme poses to review deformation (elbows, knees, shoulders, hips, spine, neck).

Works on Rigify control rigs (poses FK controls, switches IK->FK) and plain/game skeletons
(Rigify DEF/game names, Mixamo, UE, Roblox R15). Character must face -Y, Z up.
Frames: 1 rest | 10 arms raised | 20 elbows 130 + arms forward | 30 hip flex + knee 120 (L)
        | 40 crouch | 50 spine twist + head turn.
Usage:
  blender -b f.blend -P stress_poses.py -- --armature RIG [--save out.blend]
  then: MCP look(mode="frames", frames=[1,10,20,30,40,50]) or render the frames; remove with --clear.
  MCP: import stress_poses; print(stress_poses.run(armature="RIG"))
"""
import math
import os
import re
import sys

import bpy
from mathutils import Matrix, Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

ROLES = {  # role -> regex (searched in order of preference: fk controls first)
    "upper_arm": r"^(upper_arm_fk|upper_arm|upperarm|arm|leftarm|rightarm|(left|right)upperarm|mixamorig:(left|right)arm)",
    "forearm": r"^(forearm_fk|forearm|lowerarm|(left|right)lowerarm|(left|right)forearm|mixamorig:(left|right)forearm)",
    "thigh": r"^(thigh_fk|thigh|upperleg|upleg|(left|right)upperleg|(left|right)upleg|mixamorig:(left|right)upleg)",
    "shin": r"^(shin_fk|shin|calf|lowerleg|leg|(left|right)lowerleg|(left|right)leg|mixamorig:(left|right)leg)",
    "spine": r"^(torso|spine_fk\.001|spine\.002|spine_02|spine2|uppertorso|mixamorig:spine1)$",
    "head": r"^(head|mixamorig:head)$",
}


def _side(name):
    n = name.lower()
    if re.search(r"(\.l$|_l$|\.l\.|left)", n):
        return "L"
    if re.search(r"(\.r$|_r$|\.r\.|right)", n):
        return "R"
    return None


def _find(arm, role, side=None):
    pat = re.compile(ROLES[role], re.I)
    cands = []
    for pb in arm.pose.bones:
        base = re.sub(r"^(def-|org-|mch-)", "", pb.name, flags=re.I)
        base = re.sub(r"[._]?(l|r)(\.\d+)?$", "", base, flags=re.I) if role not in ("spine", "head") else base
        if pat.match(base) and (side is None or _side(pb.name) == side):
            if pb.name.lower().startswith(("mch-", "org-")):
                continue
            cands.append(pb)
    cands.sort(key=lambda p: (0 if "_fk" in p.name else 1, p.name.lower().startswith("def-"), len(p.name)))
    return cands[0] if cands else None


def _rotate(arm, pb, axis, deg):
    """Rotate a pose bone about a WORLD axis through its head (rig-agnostic: ignores bone roll)."""
    bpy.context.view_layer.update()
    head = pb.head.copy()
    R = Matrix.Rotation(math.radians(deg), 4, Vector(axis))
    pb.matrix = Matrix.Translation(head) @ R @ Matrix.Translation(-head) @ pb.matrix
    bpy.context.view_layer.update()


POSES = {  # frame -> list of (role, side, world axis, degrees); L side is +X when facing -Y
    1: [],
    10: [("upper_arm", "L", (0, 1, 0), -70), ("upper_arm", "R", (0, 1, 0), 70)],
    20: [("upper_arm", "L", (0, 0, 1), -60), ("upper_arm", "R", (0, 0, 1), 60),
         ("forearm", "L", (0, 0, 1), -130), ("forearm", "R", (0, 0, 1), 130)],
    30: [("thigh", "L", (1, 0, 0), -90), ("shin", "L", (1, 0, 0), 120)],
    40: [("thigh", "L", (1, 0, 0), -100), ("thigh", "R", (1, 0, 0), -100),
         ("shin", "L", (1, 0, 0), 130), ("shin", "R", (1, 0, 0), 130)],
    50: [("spine", None, (0, 0, 1), 45), ("head", None, (0, 0, 1), 70)],
}


def run(armature=None, clear=False, **_):
    bx.object_mode()
    arm = bpy.data.objects[armature]
    act = bpy.data.actions.get("QA_Stress")
    if clear:
        if act:
            bpy.data.actions.remove(act)
        for pb in arm.pose.bones:
            pb.matrix_basis = Matrix()
        return {"ok": True, "cleared": True}
    for pb in arm.pose.bones:  # Rigify: switch limbs to FK so FK controls drive the pose
        for k in ("IK_FK",):
            if k in pb.keys():
                pb[k] = 1.0
    if act:
        bpy.data.actions.remove(act)
    arm.animation_data_create()
    act = bpy.data.actions.new("QA_Stress")
    arm.animation_data.action = act
    found = {}
    bx.select_only([arm])
    bpy.ops.object.mode_set(mode="POSE")
    try:
        for frame, ops in POSES.items():
            bpy.context.scene.frame_set(frame)
            for pb in arm.pose.bones:
                pb.matrix_basis = Matrix()
            for role, side, axis, deg in ops:
                pb = _find(arm, role, side)
                key = f"{role}.{side}" if side else role
                found[key] = pb.name if pb else None
                if pb:
                    _rotate(arm, pb, axis, deg)
            for pb in arm.pose.bones:
                for path in ("location", "rotation_quaternion", "rotation_euler", "scale"):
                    pb.keyframe_insert(path, frame=frame)
    finally:
        bpy.ops.object.mode_set(mode="OBJECT")
    sc = bpy.context.scene
    sc.frame_start, sc.frame_end = 1, 50
    missing = [k for k, v in found.items() if v is None]
    return {"ok": True, "action": act.name, "frames": list(POSES), "bones_used": found,
            "missing_roles": missing}


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--armature", required=True)
    p.add_argument("--clear", action="store_true")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


