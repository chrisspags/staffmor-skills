---
name: blender-game-optimization
description: "Optimize Blender assets for real-time engines - triangle/material/texture/bone budgets per platform (mobile, Roblox, web, VR, console, PC), LOD chains, decimation modes, mesh cleanup, draw-call reduction (material merging, atlases, trim sheets), instancing, vertex-split costs, collision proxies, texture memory. Use when an asset is too heavy, before export, or when targeting a platform budget. Use it to use Blender Game Optimization for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Game Optimization

Optimize Blender assets for real-time engines - triangle/material/texture/bone budgets per platform (mobile, Roblox, web, VR, console, PC), LOD chains, decimation modes, mesh cleanup, draw-call reduction (material merging, atlases, trim sheets), instancing, vertex-split costs, collision proxies, texture memory. Use when an asset is too heavy, before export, or when targeting a platform budget.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-game-optimization
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-game-optimization/SKILL.md
- SKILL.md sha256: 15c900a72556e1a638c95ff78e03021601affa315d710bbdb55429247ffd9b96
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

----- carried file: SKILL.md (sha256 15c900a72556e1a638c95ff78e03021601affa315d710bbdb55429247ffd9b96) -----
---
name: blender-game-optimization
description: Optimize Blender assets for real-time engines - triangle/material/texture/bone budgets per platform (mobile, Roblox, web, VR, console, PC), LOD chains, decimation modes, mesh cleanup, draw-call reduction (material merging, atlases, trim sheets), instancing, vertex-split costs, collision proxies, texture memory. Use when an asset is too heavy, before export, or when targeting a platform budget.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Game Optimization

The execution model is in `blender-core`. Always re-run `blender-asset-qa` after optimizing.

## Procedure
1. **Measure**: `scripts/mesh_stats.py -- --objects ... --budget mobile|roblox|web|vr|console|pc`. It returns tris, estimated draw calls, materials, texture VRAM, bones, and the over-budget items.
2. **Clean**: `make_lods.py --cleanup` (merge by distance 0.1 mm, dissolve degenerate, delete loose). Remove hidden faces: back-to-back faces and faces under other parts (`qa_check` → `back_to_back`, plus manual xray).
3. **Reduce in this order** (cheapest visual loss first): hidden/interior geometry → unnecessary edge loops on flat areas (Limited Dissolve 1–5°) → over-segmented cylinders → Decimate → bake detail to normals (`blender-texture-baking`).
4. **Materials**: merge to 1–2 per asset (atlas / trim sheet / shared tiling material). Each material slot per mesh is roughly one draw call.
5. **LODs**: `scripts/make_lods.py -- --objects SM_X --rename` creates `_LOD1.._LOD3` at 50/25/12.5%. Check every LOD silhouette with `look`/`review_shots`.
6. **Re-measure**, then QA, then export (`blender-export-pipelines`).

## Budgets (guidance per asset, 2026)
| Platform | Hero char tris | Prop tris | Mats/asset | Max texture | Bones |
|---|---|---|---|---|---|
| Mobile | 5–15k | 0.3–3k | 1–2 | 1024 | ≤75 |
| Roblox | body ≤10,742 (head 4k, torso 1.75k, limb 1,248); accessory/clothing 4k | ≤20k per MeshPart | 1 (SurfaceAppearance) | 1024 (PBR), 4k max | R15 + optional |
| Web (three.js/Babylon) | 10–30k | 1–10k | 1–2 | 2048 | ≤100 |
| Standalone VR (Quest) | 10–40k | 1–10k | 1–3 | 2048 | ≤100 |
| Console / PC | 50–150k | 5–50k | 2–6 | 4096 | 150–300 |
| UE5 Nanite (static) | — | millions OK | few | 4096+ | n/a |
Whole-scene limits matter more than single assets: mobile ≈ 100–300k tris visible and < 100–200 draw calls; PC ≈ millions of tris and < 2–5k draw calls.

## Decimate modes
| Mode | Use | Notes |
|---|---|---|
| `COLLAPSE` (ratio) | organic, scans, LODs | `use_symmetry`, vertex group factor to protect faces/hands; triangulates |
| `UNSUBDIV` (iterations) | meshes made by subdividing quads | restores the quad grid cleanly |
| `DISSOLVE` (planar, angle) | hard-surface / CAD | delimit `{"SEAM","SHARP","MATERIAL","UV"}`; keeps the silhouette, makes n-gons → triangulate on export |
Protect UV seams and silhouette: decimate a copy, then compare. If UVs tear at LOD1, the ratio is too aggressive for that topology, so re-unwrap or use a manual LOD.

## The hidden cost: vertex splits
GPU vertex count = unique (position, normal, UV, color) combinations. Every UV seam and hard edge **duplicates** vertices, so engine vertex counts are often 1.5–3× Blender's. Minimize seams where they aren't needed, keep hard edges = seams (so the split happens once), and don't add vertex colors or extra UV sets you don't use.

## LOD rules
- Halve the tris per level. Switch at screen size ~0.5 / 0.25 / 0.125 (UE "Screen Size", Unity LOD Group %, Godot `lod_bias` auto).
- LODs keep the same materials (or fewer: merge them at LOD2+), same pivot, same bounds.
- Skeletal LODs: remove finger/face bones at LOD2+ (the engine bone-reduction tools handle this). Keep the skinning on the same skeleton.
- Far LOD / foliage: impostor/billboard. Unreal Nanite (static, opaque/masked) and Godot's auto mesh LOD can replace a hand-made chain.
- Roblox: no manual LODs. `RenderFidelity=Automatic` does it. Keep each MeshPart ≤ 20k tris and use a simple `CollisionFidelity` (Box/Hull) for non-walkable parts.

## Draw calls and batching
- **Merge** static meshes that share a material and are always seen together (join objects). **Don't merge** across large areas, because that defeats frustum/occlusion culling.
- **Instancing**: repeated objects as linked duplicates (Alt+D, shared mesh) or collection instances. They export as instances (glTF `EXT_mesh_gpu_instancing` with `export_gpu_instances`) or as one mesh + transforms in the engine.
- **Atlases/trim sheets**: put many props on one texture set. Trim sheets let walls, panels and pipes share one 2k material.
- **Texture memory** (upper bound, uncompressed RGBA8 + mips): 1k = 5.3 MB, 2k = 21 MB, 4k = 85 MB. Engines compress (BC7/ASTC ≈ 4–8×). Pack grayscale maps into ORM channels to cut it 3×.

## Collision
Keep collision separate and simple: boxes/convex hulls of ≤ 32–255 verts. UE `UCX_<Mesh>_##`, Godot `-colonly`/`-convcolonly` suffix, Unity MeshCollider on a simplified mesh, Roblox `CollisionFidelity`. Never use the render mesh as a physics mesh for anything that moves.

## Rig and animation cost
Limit to 4 influences per vertex (`vertex_group_limit_total(limit=4)` + normalize). Remove non-deforming bones from the export (`use_armature_deform_only`). Bake constraints and drivers to keys. Shape keys cost memory per vertex, so drop unused ones and keep only deltas (glTF sparse accessors handle this).

## Gotchas
- Decimate on meshes with unapplied modifiers: `make_lods.py` evaluates them first. Other paths need you to apply them.
- Join (`Ctrl+J`) merges materials and UV maps by **name**. Rename the UV maps identically first, or the UVs get lost.
- The `Weld` modifier is the non-destructive merge by distance. Use `mode="CONNECTED"` to avoid welding separate parts.
- Triangulate before measuring if the engine will. Quads already count as 2 tris in the stats.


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


----- carried file: scripts/make_lods.py (sha256 61076e02df93cfa8126a54466540db5a87d763a9910c9e650d441608678c15de) -----
"""Generate an LOD chain (<name>_LOD1..N) with Decimate, preserving UV seams/normals/silhouette.

Default ratios halve the triangles per level: 1.0, 0.5, 0.25, 0.125. LOD0 is the source (renamed
<base>_LOD0 if --rename). Also cleans the mesh first (merge by distance, delete loose, degenerate).
Usage:
  blender -b f.blend -P make_lods.py -- --objects SM_Crate [--ratios 0.5 0.25 0.125]
      [--symmetry] [--cleanup] [--rename] [--collection LODs] [--save out.blend]
  MCP: import make_lods; print(make_lods.run(objects=["SM_Crate"], ratios=[0.5, 0.2]))
"""
import os
import sys

import bmesh
import bpy

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402


def cleanup(ob, dist=1e-4):
    """Merge by distance, dissolve degenerate, delete loose. Returns removed vert count."""
    bm = bmesh.new()
    bm.from_mesh(ob.data)
    n0 = len(bm.verts)
    bmesh.ops.remove_doubles(bm, verts=bm.verts[:], dist=dist)
    bmesh.ops.dissolve_degenerate(bm, edges=bm.edges[:], dist=dist)
    loose = [v for v in bm.verts if not v.link_faces]
    bmesh.ops.delete(bm, geom=loose, context="VERTS")
    bm.to_mesh(ob.data)
    bm.free()
    return n0 - len(ob.data.vertices)


def run(objects=None, ratios=None, symmetry=False, do_cleanup=False, rename=False,
        collection=None, **_):
    bx.object_mode()
    ratios = ratios or [0.5, 0.25, 0.125]
    out = {}
    for src in bx.objects(objects):
        base = src.name.split("_LOD")[0]
        rec = {}
        if do_cleanup:
            rec["cleanup_removed_verts"] = cleanup(src)
        if rename and not src.name.endswith("_LOD0"):
            src.name = f"{base}_LOD0"
        col = None
        if collection:
            col = bpy.data.collections.get(collection) or bpy.data.collections.new(collection)
            if col.name not in bpy.context.scene.collection.children:
                bpy.context.scene.collection.children.link(col)
        tris0 = bx.mesh_tris(src)
        rec["LOD0"] = tris0
        for i, ratio in enumerate(ratios, start=1):
            name = f"{base}_LOD{i}"
            old = bpy.data.objects.get(name)
            if old:
                bpy.data.objects.remove(old)
            lod = src.copy()
            lod.data = src.data.copy()
            lod.name = lod.data.name = name
            for c in [col] if col else src.users_collection:
                c.objects.link(lod)
            # apply existing modifiers into the copy, then decimate
            dg = bpy.context.evaluated_depsgraph_get()
            me = bpy.data.meshes.new_from_object(src.evaluated_get(dg))
            old_me, lod.data = lod.data, me
            bpy.data.meshes.remove(old_me)
            me.name = name
            lod.modifiers.clear()
            d = lod.modifiers.new("Decimate", "DECIMATE")
            d.decimate_type = "COLLAPSE"
            d.ratio = ratio
            d.use_symmetry = symmetry
            d.use_collapse_triangulate = True
            with bpy.context.temp_override(object=lod, active_object=lod, selected_objects=[lod],
                                           selected_editable_objects=[lod]):
                bpy.ops.object.modifier_apply(modifier=d.name)
            lod.hide_set(True)
            lod.hide_render = True
            rec[f"LOD{i}"] = bx.mesh_tris(lod, evaluated=False)
        out[src.name] = rec
    return {"ok": True, "lods": out,
            "screen_size_hint": {"LOD1": 0.5, "LOD2": 0.25, "LOD3": 0.125},
            "note": "check each LOD silhouette (look/review_shots) and UV seams; LOD3+ may need a billboard/imposter"}


if __name__ == "__main__":
    p = bx.add_common(bx.parser(__doc__))
    p.add_argument("--ratios", nargs="*", type=float, default=None)
    p.add_argument("--symmetry", action="store_true")
    p.add_argument("--cleanup", dest="do_cleanup", action="store_true")
    p.add_argument("--rename", action="store_true")
    p.add_argument("--collection", default=None)
    bx.cli(run, p)


----- carried file: scripts/mesh_stats.py (sha256 6f48790b87b90cd15d4c20e6884dcfedf9aa65292f4afcc7fad9fcf7eb8216bc) -----
"""Budget report: tris/verts per object, materials (draw calls), textures + VRAM, vs a platform budget.

Usage:
  blender -b f.blend -P mesh_stats.py -- [--objects A B] [--budget mobile|roblox|console|pc|vr|web]
  MCP: import mesh_stats; print(mesh_stats.run(budget="mobile"))
"""
import os
import sys

import bpy

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

# per-ASSET guidance, not hard engine limits (Roblox: 20k tris/mesh, 10,742 tris/R15 body - Creator Hub)
BUDGETS = {
    "mobile":  {"char_tris": 15000, "prop_tris": 3000, "materials": 2, "tex": 1024, "bones": 75},
    "roblox":  {"char_tris": 10742, "prop_tris": 20000, "materials": 1, "tex": 1024, "bones": None},
    "web":     {"char_tris": 30000, "prop_tris": 10000, "materials": 2, "tex": 2048, "bones": 100},
    "vr":      {"char_tris": 40000, "prop_tris": 10000, "materials": 3, "tex": 2048, "bones": 100},
    "console": {"char_tris": 80000, "prop_tris": 30000, "materials": 4, "tex": 4096, "bones": 250},
    "pc":      {"char_tris": 150000, "prop_tris": 50000, "materials": 6, "tex": 4096, "bones": 300},
}


def _vram(img):
    w, h = img.size
    bpp = 16 if img.is_float else 4
    return w * h * bpp * 4 / 3  # + mip chain, uncompressed upper bound


def run(objects=None, budget=None, **_):
    bx.object_mode()
    obs = bx.objects(objects, types=("MESH",))
    per, mats, imgs = {}, set(), set()
    total_tris = total_verts = 0
    is_char = False
    for ob in obs:
        eo = ob.evaluated_get(bpy.context.evaluated_depsgraph_get())
        me = eo.to_mesh()
        me.calc_loop_triangles()
        t, v = len(me.loop_triangles), len(me.vertices)
        eo.to_mesh_clear()
        used = {s.material for s in ob.material_slots if s.material}
        mats |= used
        for m in used:
            for n in m.node_tree.nodes if m.node_tree else []:
                if n.type == "TEX_IMAGE" and n.image:
                    imgs.add(n.image)
        arm = next((m.object for m in ob.modifiers if m.type == "ARMATURE" and m.object), None)
        is_char |= arm is not None
        per[ob.name] = {"tris": t, "verts": v, "materials": len(used),
                        "modifiers": [m.type for m in ob.modifiers],
                        "uv_maps": len(ob.data.uv_layers), "shape_keys":
                        len(ob.data.shape_keys.key_blocks) if ob.data.shape_keys else 0}
        total_tris += t
        total_verts += v
    bones = max((len(m.object.data.bones) for ob in obs for m in ob.modifiers
                 if m.type == "ARMATURE" and m.object), default=0)
    tex = [{"name": i.name, "size": list(i.size), "mb": round(_vram(i) / 2**20, 1)} for i in imgs]
    rep = {"ok": True, "objects": per, "total_tris": total_tris, "total_verts": total_verts,
           "draw_calls_est": sum(p["materials"] or 1 for p in per.values()),
           "unique_materials": len(mats), "textures": tex,
           "texture_vram_mb_uncompressed": round(sum(_vram(i) for i in imgs) / 2**20, 1),
           "bones": bones, "kind": "character" if is_char else "prop"}
    if budget:
        b = BUDGETS[budget]
        lim = b["char_tris"] if is_char else b["prop_tris"]
        over = []
        if total_tris > lim:
            over.append(f"tris {total_tris} > {lim}")
        if len(mats) > b["materials"]:
            over.append(f"materials {len(mats)} > {b['materials']} (merge/atlas)")
        big = [t["name"] for t in tex if max(t["size"]) > b["tex"]]
        if big:
            over.append(f"textures > {b['tex']}px: {big}")
        if b["bones"] and bones > b["bones"]:
            over.append(f"bones {bones} > {b['bones']}")
        rep["budget"] = {"name": budget, "limits": b, "over": over, "pass": not over}
    return rep


if __name__ == "__main__":
    p = bx.add_common(bx.parser(__doc__), save=False)
    p.add_argument("--budget", choices=list(BUDGETS), default=None)
    bx.cli(run, p)


