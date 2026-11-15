---
name: blender-hardsurface-modeling
description: "Hard-surface and prop modeling in Blender 5.3 - blockout-to-detail flow, non-destructive modifier stacks (Mirror, Boolean Exact/Manifold, Bevel, Weighted Normal, Smooth by Angle), mid-poly vs subdivision vs high-to-low workflows, shading/custom normals, cylinder segment budgets, edge attributes from Python. Use for weapons, vehicles, props, architecture, mechanical parts. Use it to use Blender Hardsurface Modeling for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Hardsurface Modeling

Hard-surface and prop modeling in Blender 5.3 - blockout-to-detail flow, non-destructive modifier stacks (Mirror, Boolean Exact/Manifold, Bevel, Weighted Normal, Smooth by Angle), mid-poly vs subdivision vs high-to-low workflows, shading/custom normals, cylinder segment budgets, edge attributes from Python. Use for weapons, vehicles, props, architecture, mechanical parts.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-hardsurface-modeling
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-hardsurface-modeling/SKILL.md
- SKILL.md sha256: 558d18dc0641975d45f80f48c9371c2c0bef1f3c087a2da38cd2738a9659498f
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

----- carried file: SKILL.md (sha256 558d18dc0641975d45f80f48c9371c2c0bef1f3c087a2da38cd2738a9659498f) -----
---
name: blender-hardsurface-modeling
description: Hard-surface and prop modeling in Blender 5.3 - blockout-to-detail flow, non-destructive modifier stacks (Mirror, Boolean Exact/Manifold, Bevel, Weighted Normal, Smooth by Angle), mid-poly vs subdivision vs high-to-low workflows, shading/custom normals, cylinder segment budgets, edge attributes from Python. Use for weapons, vehicles, props, architecture, mechanical parts.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Hard-Surface Modeling

The execution model is in `blender-core`. Run `blender-asset-qa` after every modeling pass.

## Pick the workflow first
| Workflow | When | Output |
|---|---|---|
| **Mid-poly** (bevel + weighted normals, no bake) | modern games, props seen up close, fast iteration | game mesh directly; tiling materials/trim sheets |
| **High → low** (high via booleans+bevel or subd, low baked) | hero assets, unique textures, tight tri budgets | `_high` + `_low` → `blender-texture-baking` |
| **Subdivision** (support loops/creases + Subsurf) | renders, product viz, film | smooth surfaces, edges held by loops/creases |

## Procedure
1. **Blockout** at real scale (`ob.dimensions`) from primitives. Settle the silhouette and proportions before any detail. Check against references.
2. **Apply scale** (`transform_apply(scale=True)`) before bevels, booleans or solidify, because modifier distances use object space.
3. **Primary → secondary → tertiary** forms. Booleans for cuts and panels, then bevels. Small tertiary details go in normal maps/decals, or into the high-poly as "floaters" for baking.
4. **UV the base mesh now** (mid-poly). Bevel/Boolean modifiers propagate UVs, but after bevels no edge is sharp enough to auto-seam. Then **build the stack** with `scripts/apply_stack.py -- --objects Body --preset midpoly --cutters Cut1 Cut2`. Order: Mirror → Booleans → Bevel → Weighted Normal → (Triangulate at export).
5. **Shading check**: smooth shading + Weighted Normal (keep sharp). There must be no gradients across flat faces. View with a matcap or `look` in `solid` shading.
6. **QA** with `blender-asset-qa`, then apply the stack only on an export copy (`--apply`), keeping the editable source.

## Stack rules
- **Booleans**: put cutters in a `Cutters` collection with display `WIRE` and `hide_render=True`. Solver: `EXACT` (robust default), `MANIFOLD` (much faster, but inputs must be closed manifold), `FLOAT` (legacy fast, fragile with coplanar faces). With many cutters, use `operand_type="COLLECTION"`.
- Avoid coplanar boolean faces: extend cutters slightly past the surface. They also cause z-fighting.
- **Bevel**: `limit_method="ANGLE"` (30°), or `"WEIGHT"` with a `bevel_weight_edge` attribute for hand-picked edges. Turn on `use_clamp_overlap`, `harden_normals=True`, `miter_outer="MITER_ARC"`. Width ≈ 0.5–2% of the part's size, kept consistent across the asset.
- **Weighted Normal** after Bevel: `mode="FACE_AREA"`, `keep_sharp=True`, weight 50. Needs smooth faces (remove the `sharp_face` attribute or call `shade_smooth`).
- **Smooth by Angle** (4.1+, replaces auto smooth): `bpy.ops.object.shade_auto_smooth(angle=rad)` adds a GN modifier, or `shade_smooth_by_angle` sets `sharp_edge` destructively.
- **Mirror**: `use_clip=True`, `use_mirror_merge=True`. Model one half only at x ≥ 0.
- **Subdivision**: hold edges with support loops (a loop 1–5% of the face width from the edge) or `crease_edge` (0–1). Turn on `use_limit_surface`. Don't use creases if the asset goes to an engine.
- **Triangulate** only for export/baking (`keep_custom_normals=True`, `BEAUTY`). Triangulating the bake mesh and the export mesh identically keeps normal maps synced.

## Topology rules
- **N-gons**: fine on flat, non-deforming faces in mid-poly/game meshes. Never use them on curved surfaces or anything that subdivides or deforms.
- **Poles** (5+ edges) should sit on flat areas, never on a curvature peak or bevel.
- **Cylinder segments by on-screen size**: small (bolts) 6–8, medium (handles) 12–16, large (barrels) 24–32, hero/close-up 48+. Use multiples of 4 or 8 so booleans/mirrors line up with existing loops.
- **No long, thin triangles** across visible curved areas (shading and LOD artifacts).
- **Panel lines**: inset + extrude in (mid-poly) or a boolean groove on the high-poly, then bake.
- Spend density where the silhouette needs it, not on flat faces.

## Edge/face attributes from Python (4.0+ names)
```python
me = ob.data
bw = me.attributes.get("bevel_weight_edge") or me.attributes.new("bevel_weight_edge", "FLOAT", "EDGE")
cr = me.attributes.get("crease_edge") or me.attributes.new("crease_edge", "FLOAT", "EDGE")
sh = me.attributes.get("sharp_edge") or me.attributes.new("sharp_edge", "BOOLEAN", "EDGE")
bw.data[edge_index].value = 1.0; sh.data[edge_index].value = True
me.edges[edge_index].use_seam = True          # seams are still an edge property
```
Select sharp edges by angle in bmesh: `e.calc_face_angle(0) > math.radians(30)`.

## Gotchas
- A bevel that looks blobby or flips usually means unapplied/non-uniform scale or overlapping geometry (turn on clamp).
- A Boolean that returns nothing or garbage: the cutter isn't closed/manifold (Exact copes, Manifold fails), or its normals are inverted.
- Weighted Normal has no effect: faces are flat-shaded, or an earlier modifier destroyed the custom normals.
- 5.2: the GN `Mesh Bevel` node exists for procedural bevels inside node trees (`blender-geometry-nodes`).
- 5.3: LoopTools is built in (`mesh.relax_edge_loops`, `curve_edge_loops_between_selected`, `fit_edge_loops_to_annotation`, `space_edge_loops_evenly`). `mesh.primitive_quad_sphere_add(segments=4)` gives an all-quad cube-sphere: no pinched poles, so it subdivides and bevels cleanly.
- Trim-sheet/mid-poly assets: UVs go to the trim strips (`blender-retopology-uv`) and materials tile (`blender-pbr-materials`).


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


----- carried file: scripts/apply_stack.py (sha256 95127944b90646b75c73c55cb47d2a4a8e9616b4edd1c0489b94132bcd7f24e9) -----
"""Build (and optionally apply) a production hard-surface modifier stack.

Presets:
  midpoly : booleans -> Bevel(angle, harden normals) -> Weighted Normal(keep sharp)  [games]
  subd    : booleans -> Bevel(1 seg, support edge) -> Subdivision(2) + Smooth by Angle  [renders]
  render  : booleans -> Bevel(4 seg, arc miter) -> Weighted Normal                      [renders]
Bevel width defaults to 1% of the object's largest dimension (override with --width, metres).
Usage:
  blender -b f.blend -P apply_stack.py -- --objects Body [--preset midpoly] [--width 0.01]
      [--segments 3] [--angle 30] [--cutters CutA CutB] [--solver EXACT|MANIFOLD|FLOAT]
      [--triangulate] [--apply] [--save out.blend]
  MCP: import apply_stack; print(apply_stack.run(objects=["Body"], cutters=["Hole"]))
"""
import math
import os
import sys

import bpy

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

PREFIX = "HS_"  # our modifiers; re-running replaces them


def _smooth_faces(me):
    a = me.attributes.get("sharp_face")
    if a:
        me.attributes.remove(a)


def run(objects=None, preset="midpoly", width=None, segments=None, angle=30.0, cutters=None,
        solver="EXACT", operation="DIFFERENCE", triangulate=False, apply=False, **_):
    bx.object_mode()
    obs = bx.objects(objects)
    cut_obs = [bpy.data.objects[n] for n in cutters or []]
    for c in cut_obs:
        c.display_type = "WIRE"
        c.hide_render = True
        c.visible_shadow = False
    report = {}
    for ob in obs:
        if ob in cut_obs:
            continue
        for m in [m for m in ob.modifiers if m.name.startswith(PREFIX)]:
            ob.modifiers.remove(m)
        _smooth_faces(ob.data)  # harden normals / weighted normals need smooth shading
        w = width or max(ob.dimensions) * 0.01 / max(max(ob.scale), 1e-6)
        for c in cut_obs:
            b = ob.modifiers.new(f"{PREFIX}Bool_{c.name}", "BOOLEAN")
            b.object, b.operation = c, operation
            bx.set_enum(b, "solver", solver)
        bev = ob.modifiers.new(f"{PREFIX}Bevel", "BEVEL")
        bev.width = w
        bev.limit_method = "ANGLE"
        bev.angle_limit = math.radians(angle)
        bev.use_clamp_overlap = True
        bev.miter_outer = "MITER_ARC"
        if preset == "subd":
            bev.segments = segments or 1
            sub = ob.modifiers.new(f"{PREFIX}Subd", "SUBSURF")
            sub.levels, sub.render_levels = 2, 2
            with bpy.context.temp_override(object=ob, active_object=ob, selected_objects=[ob],
                                           selected_editable_objects=[ob]):
                bpy.ops.object.shade_auto_smooth(angle=math.radians(angle))
            sba = ob.modifiers[-1]
            sba.name = f"{PREFIX}SmoothByAngle"
        else:
            bev.segments = segments or (3 if preset == "midpoly" else 4)
            bev.profile = 0.5
            bev.harden_normals = True
            wn = ob.modifiers.new(f"{PREFIX}WeightedNormal", "WEIGHTED_NORMAL")
            wn.mode, wn.weight, wn.keep_sharp = "FACE_AREA", 50, True
        if triangulate:
            t = ob.modifiers.new(f"{PREFIX}Triangulate", "TRIANGULATE")
            t.keep_custom_normals = True
            t.quad_method, t.ngon_method = "BEAUTY", "BEAUTY"
        before = bx.mesh_tris(ob, evaluated=False)
        after = bx.mesh_tris(ob)
        applied = []
        if apply:
            # names first: a modifier struct is freed once applied (reading it after = garbage/crash)
            for name in [m.name for m in ob.modifiers if m.name.startswith(PREFIX)]:
                with bpy.context.temp_override(object=ob, active_object=ob, selected_objects=[ob],
                                               selected_editable_objects=[ob]):
                    res = bpy.ops.object.modifier_apply(modifier=name)
                applied.append(name if res == {"FINISHED"} else f"FAILED:{name}")
        report[ob.name] = {"bevel_width": round(w, 5), "tris_base": before, "tris_final": after,
                           "stack": [m.name for m in ob.modifiers], "applied": applied}
    return {"ok": True, "preset": preset, "objects": report}


if __name__ == "__main__":
    p = bx.add_common(bx.parser(__doc__))
    p.add_argument("--preset", default="midpoly", choices=["midpoly", "subd", "render"])
    p.add_argument("--width", type=float, default=None)
    p.add_argument("--segments", type=int, default=None)
    p.add_argument("--angle", type=float, default=30.0)
    p.add_argument("--cutters", nargs="*", default=None)
    p.add_argument("--solver", default="EXACT", choices=["EXACT", "MANIFOLD", "FLOAT"])
    p.add_argument("--operation", default="DIFFERENCE", choices=["DIFFERENCE", "UNION", "INTERSECT"])
    p.add_argument("--triangulate", action="store_true")
    p.add_argument("--apply", action="store_true")
    bx.cli(run, p)


