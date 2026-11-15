---
name: blender-texturing
description: "Texture authoring in Blender 5.3 - smart-material layers (edge wear, cavity grime, dust, rust, roughness breakup) from curvature/AO masks, z-fight-safe decal and sticker placement, trim sheets, tiling + vertex-color blends, texture painting, baking the look to game texture sets. Use when a material needs wear, dirt, a decal, trims or hand painting, not just wiring. Use it to use Blender Texturing for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Texturing

Texture authoring in Blender 5.3 - smart-material layers (edge wear, cavity grime, dust, rust, roughness breakup) from curvature/AO masks, z-fight-safe decal and sticker placement, trim sheets, tiling + vertex-color blends, texture painting, baking the look to game texture sets. Use when a material needs wear, dirt, a decal, trims or hand painting, not just wiring.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-texturing
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-texturing/SKILL.md
- SKILL.md sha256: d1df25354626165849dbaa8905715192318f6044bcdb82381aa4355d602e655d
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

----- carried file: SKILL.md (sha256 d1df25354626165849dbaa8905715192318f6044bcdb82381aa4355d602e655d) -----
---
name: blender-texturing
description: Texture authoring in Blender 5.3 - smart-material layers (edge wear, cavity grime, dust, rust, roughness breakup) from curvature/AO masks, z-fight-safe decal and sticker placement, trim sheets, tiling + vertex-color blends, texture painting, baking the look to game texture sets. Use when a material needs wear, dirt, a decal, trims or hand painting, not just wiring.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Texturing

The execution model is in `blender-core`. Material wiring and measured values are in `blender-pbr-materials`, and bakes are in `blender-texture-baking`. This skill authors the *surface story*: where paint chips, where dirt collects, what's printed on it.

## One call each
```
scripts/smart_material.py -- --objects Crate --wear 0.5 --grime 0.4 --dust 0.3
scripts/smart_material.py -- --objects Crate --rust 0.6 --under-color 0.3 0.29 0.28    # rusty iron
scripts/smart_material.py -- --objects SM_Crate --wear 0.5 --curvature-map //tex/T_Crate_CURV.png --ao-map //tex/T_Crate_AO.png
scripts/decal.py -- --target Wall --at 0 -0.1 1.5 --image //decals/hazard.png --size 0.4
scripts/smart_material.py -- --objects Crate --remove                                  # exact restore
```

## How pros layer a material
Start with a clean base (correct albedo/roughness, `blender-pbr-materials`), then stack from the inside out: **base → edge wear → rust → grime → dust**. Each layer has a physical cause:
| Layer | Mask (cause) | Look |
|---|---|---|
| Edge wear | convex curvature (edges get hit) + chip noise | reveals the under-material: bare metal, primer, raw wood |
| Rust | cavities and worn edges + blotch noise | orange-brown, metallic 0, roughness ~0.85 |
| Grime | concave curvature + (1 − AO) (dirt collects where it can't be wiped) | dark, rougher, not metallic |
| Dust | world up-facing normal × patch noise (it settles from above) | light, roughness ~0.9 |
| Breakup | fine noise on roughness (±25%) | the cheapest realism win; never ship a flat roughness value |
Pure curvature looks procedural and even. Always multiply in noise so wear is heavy in some places and absent in others. Less is more: wear 0.2–0.4 reads as "used", and 0.7+ reads as "abandoned".

## smart_material.py
- Inserts one `TX_Layers` group in front of every Principled BSDF (Base Color, Roughness, Metallic) and records the originals, so `--remove` restores links and values exactly. Re-running updates values in place. All layer amounts stay inputs on the group node, so you can tweak them there.
- **Curvature**, live and portable (Cycles + EEVEE, no bake): the `TX_Curvature` point attribute is the mean elevation of the neighbours within `--edge-width` (m, default 0.02). It's density-independent: band ≈ edge width. Set the width to roughly the bevel width (1–3 cm on props, 5–10 cm on buildings). Cost: ~1.5 s per 30k verts.
- It needs **mid-poly density** (bevels/supports). When the median edge is > 4× the edge width, the result carries a `note`: wear would smear across whole faces. On low-poly game meshes, bake from the high (`bake_maps.py --high ... --maps normal ao curvature`) and pass `--curvature-map`/`--ao-map` (loaded as Non-Color, read through `--uv`).
- Noise is in **object space** (`--scale` = feature size in m), so masks stick to the asset when it moves. Mirrored/linked duplicates share the pattern, so vary `--scale` or the object if that shows.
- Colors are sRGB 0–1. Defaults: steel under paint (0.56, 0.57, 0.58, metallic 1, roughness 0.35). For wood under paint, use `--under-color 0.45 0.32 0.2 --under-metallic 0 --under-roughness 0.7`.

## To game engines
Engines don't run Blender node trees. Bake the result into a texture set: `bake_maps.py -- --low SM_Crate --maps basecolor roughness metallic normal --pack-orm` (self-bake, no `--high`). Then `build_pbr_material.py --textures` and export. Check the result with `blender-asset-qa` and a lit `look`.

## Decals (decal.py)
- Places a subdivided plane at the closest surface point to `--at`, oriented to the normal and spun by `--rotation`. A Shrinkwrap (project, above surface) keeps it `--offset` (2 mm) off the surface. It's parented, has no shadow, uses Dithered alpha, and its height follows the image aspect.
- It measures the gap at every triangle like `blender-asset-qa` does, and doubles `--subdiv` (to 128) until flat triangles stop dipping over convex creases. The result reports `gap_min_m`/`gap_max_m`. Never place decals at 0 offset: that's guaranteed z-fighting.
- Games: mesh decals cost a draw call each and need alpha sorting. Merge decals that share an atlas into one mesh, use engine projectors (UE Decal Actor, Unity URP Decal Projector, Godot `Decal`) for dynamic ones, or bake them into the base texture.

## Trim sheets, tiling, painting
Trim sheets, tiling with vertex-color blends, hand/texture painting (5.2 brush assets) and headless pixel writes: [references/trims-tiling-painting.md](references/trims-tiling-painting.md).

## Gotchas
- Mask textures (curvature, AO, roughness, ID) must be **Non-Color**. The script forces it, but hand-made nodes often don't.
- Apply scale before computing curvature or setting `--scale`. Both are world-sized.
- `TX_Curvature` is mesh data. Applying modifiers or remeshing afterward invalidates it, so re-run after topology changes.
- Viewport EEVEE vs Cycles: identical masks (no Bevel/Pointiness/AO shader nodes are used, because those are Cycles-only or screen-space).


----- carried file: references/trims-tiling-painting.md (sha256 f5e17afe945dd3b489416ed9c1a7d2a0cd9e19b7f84920fcf0c9689275d0663f) -----
# Trim sheets, tiling blends, texture painting (verified in Blender 5.2.3)

## Trim sheets (environment and hard-surface kits)
- One texture holds horizontal **strips** (trims) that tile in U: panels, edges, bolts, pipes, rails. Many meshes share one material, which means few draw calls, high texel density, and consistent wear.
- Layout: a 2048² or 4096² sheet with strip heights in powers of two (32/64/128/256/512 px), so mips don't bleed. Put the most-used trims tallest. Leave 4–8 px gutters.
- Model with UV-friendly pieces: each face's UVs go into exactly one strip, with U running along the length. Keep the kit's **texel density** fixed (`blender-retopology-uv` `texel_density.py`, e.g. 512 px/m) and let U overrun 0–1 to tile.
- Snap an island to a strip with numpy (`v0`/`v1` are the strip's bounds, 0–1 from the bottom):
```python
uv = me.uv_layers.active.uv; a = np.empty(len(uv) * 2, np.float32); uv.foreach_get("vector", a)
a = a.reshape(-1, 2); sel = ...  # loop indices of the island
a[sel, 1] = v0 + (a[sel, 1] - a[sel, 1].min()) / np.ptp(a[sel, 1]) * (v1 - v0)
uv.foreach_set("vector", a.ravel())
```
- Unique hero assets still get unique textures. Trims are for kits, architecture and vehicles' repeated parts.

## Tiling materials + vertex-color blends (large surfaces)
- Tiling textures (concrete, brick, ground) + a **color attribute** that blends a second layer (moss, dirt, wet). This keeps resolution infinite and memory tiny. Paint the mask in Vertex Paint (5.2: spherical falloff draws a surface-aligned cursor), or compute it (`blender-weather-fx` `--vertex-mask`, slope/height masks in `blender-environment-kits`).
- Height-blend instead of a linear fade: `t = clamp((hB − hA + (mask·2 − 1)) · contrast + 0.5)`. The second layer fills the cracks of the first first, which looks natural. The node is `ShaderNodeVertexColor` (`layer_name`).
- Engines get the mask as COLOR_0 (glTF exports the active color attribute, `export_vertex_color`). Rebuild the blend in the engine shader.

## Texture painting (live session with UI)
```python
img = bpy.data.images.new("T_Hand_BC", 2048, 2048)          # or load the baked base color
tex = mat.node_tree.nodes.new("ShaderNodeTexImage"); tex.image = img
mat.node_tree.nodes.active = tex                           # the active image node is the paint target
bpy.ops.object.mode_set(mode="TEXTURE_PAINT")
bpy.ops.brush.asset_activate(asset_library_type="ESSENTIALS",
    relative_asset_identifier="brushes/essentials_brushes-mesh_texture.blend/Brush/Paint Hard")
ts = bpy.context.tool_settings.image_paint; ts.mode = "IMAGE"; ts.canvas = img   # or "MATERIAL"
```
- Essentials texture brushes include `Paint Hard`, `Paint Soft`, `Airbrush`, `Blur`, `Smear`, `Clone`, `Fill`, `Mask`, `Erase Hard`, `Paint Pixel Art`.
- Strokes from Python are fragile (`paint.image_paint(stroke=[...])` needs a 3D View region). Agents should set up the canvas and brushes and let the human paint, or write pixels directly.
- **Save images explicitly** (`img.filepath_raw = ...; img.save()`). Painted images live only in memory. 5.2 autosave covers texture paint sessions, but don't rely on it.
- Projection painting from a photo: `paint.project_image(image=...)` projects onto the mesh from the view (UI only). `ts.seam_bleed` (px) hides UV seams, and `ts.use_occlude` stops paint going through.

## Headless pixel writes (masks, IDs, procedural stencils)
```python
a = np.zeros((h, w, 4), np.float32); a[..., 3] = 1; a[y0:y1, x0:x1, 0] = 1   # rows = y from the bottom
img.pixels.foreach_set(a.ravel()); img.update(); img.save()
```
5.2 adds the `imbuf` module (`imbuf.new((w, h))`, `load`, `write`, `with_buffer` for buffer-protocol access, `quality`/`compress`) for file I/O without creating an Image data-block.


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


----- carried file: scripts/decal.py (sha256 46ce5673b4138087b74d04f8b254bdbd5f804698ed8885c055b2c25287fc1e2c) -----
"""Mesh decal that conforms to a surface without z-fighting: a subdivided plane placed at the
closest surface point, shrinkwrapped a fixed offset above it, parented, alpha material, no shadow.

The offset (default 2 mm) stays above blender-asset-qa's 1 mm z-fight threshold and below what the
eye sees as floating. Size follows the image aspect. The result reports the measured min/max gap.
Usage:
  blender -b f.blend -P decal.py -- --target Wall --at 0 -0.1 1.5 --image //decals/logo.png
      [--size 0.5] [--rotation 0] [--offset 0.002] [--subdiv 16 (auto-doubles to 128)] [--name DC_Logo] [--save out.blend]
  blender -b f.blend -P decal.py -- --target Wall --at 0 -0.1 1.5 --color 0.8 0.1 0.1 --size 0.3
  MCP: import decal; print(decal.run(target="Wall", at=(0, -0.1, 1.5), image="C:/decals/logo.png"))
"""
import math
import os
import sys

import bmesh
import bpy
from mathutils import Matrix, Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402


def _material(name, image, color):
    mat = bpy.data.materials.get(name) or bpy.data.materials.new(name)
    nt = mat.node_tree
    bsdf = bx.node(nt, "BSDF_PRINCIPLED")
    bsdf.inputs["Roughness"].default_value = 0.5
    if image:
        tex = bx.node(nt, "TEX_IMAGE") or nt.nodes.new("ShaderNodeTexImage")
        tex.image = image
        tex.extension = "CLIP"  # no smeared border pixels
        tex.location = bsdf.location.x - 320, bsdf.location.y
        nt.links.new(tex.outputs["Color"], bsdf.inputs["Base Color"])
        nt.links.new(tex.outputs["Alpha"], bsdf.inputs["Alpha"])
    else:
        bsdf.inputs["Base Color"].default_value = (*color, 1.0)
    mat.surface_render_method = "DITHERED"  # sorts correctly in EEVEE; glTF exports alpha from the Alpha link
    mat.use_backface_culling = True
    return mat


def _gaps(ob, target):
    """World distance to the target at every evaluated triangle's centroid and corners-towards-centroid
    (where flat triangles over a convex crease dip closest), like blender-asset-qa samples them."""
    dg = bpy.context.evaluated_depsgraph_get()
    eo = ob.evaluated_get(dg)
    me = eo.to_mesh()
    me.calc_loop_triangles()
    tinv, tev = target.matrix_world.inverted(), target.evaluated_get(dg)
    out = []
    for t in me.loop_triangles:
        a, b, c = (ob.matrix_world @ me.vertices[i].co for i in t.vertices)
        cen = (a + b + c) / 3
        for p in (cen, cen.lerp(a, .6), cen.lerp(b, .6), cen.lerp(c, .6), a):
            ok, loc, _n, _i = tev.closest_point_on_mesh(tinv @ p)
            if ok:
                out.append((target.matrix_world @ loc - p).length)
    eo.to_mesh_clear()
    return out


def _grid(me, subdiv, w, h):
    bm = bmesh.new()
    bm.loops.layers.uv.new("UVMap")  # calc_uvs only fills an existing layer
    bmesh.ops.create_grid(bm, x_segments=subdiv, y_segments=subdiv, size=0.5, calc_uvs=True)
    bmesh.ops.scale(bm, vec=(w, h, 1), verts=bm.verts)
    bm.to_mesh(me)
    bm.free()


def run(target=None, at=None, image=None, color=(0.8, 0.8, 0.8), size=0.5, rotation=0.0, offset=0.002,
        subdiv=16, name=None, **_):
    bx.object_mode()
    if not target or at is None:
        raise ValueError("--target and --at are required")
    tgt = bpy.data.objects[target]
    tev = tgt.evaluated_get(bpy.context.evaluated_depsgraph_get())
    ok, loc, nrm, _i = tev.closest_point_on_mesh(tgt.matrix_world.inverted() @ Vector(at))
    if not ok:
        raise ValueError(f"no surface found on {target}")
    loc = tgt.matrix_world @ loc
    nrm = (tgt.matrix_world.to_3x3().inverted().transposed() @ nrm).normalized()
    img = bpy.data.images.load(bpy.path.abspath(image), check_existing=True) if image else None
    w = h = size
    if img and img.size[0] and img.size[1]:
        h = size * img.size[1] / img.size[0]
    name = name or "DC_" + (os.path.splitext(os.path.basename(image))[0] if image else "Decal")
    me = bpy.data.meshes.new(name)
    _grid(me, subdiv, w, h)
    ob = bpy.data.objects.new(name, me)
    bpy.context.scene.collection.objects.link(ob)
    # orient +Z to the surface normal, spin about it, sit `offset` above the surface
    rot = nrm.to_track_quat("Z", "Y").to_matrix().to_4x4() @ Matrix.Rotation(math.radians(rotation), 4, "Z")
    ob.matrix_world = Matrix.Translation(loc + nrm * offset) @ rot
    sw = ob.modifiers.new("Conform", "SHRINKWRAP")
    sw.target, sw.wrap_method, sw.wrap_mode, sw.offset = tgt, "PROJECT", "ABOVE_SURFACE", offset
    sw.use_project_z, sw.use_negative_direction, sw.use_positive_direction = True, True, True
    sw.project_limit = max(w, h)  # don't jump to far faces behind the target
    me.materials.append(_material("M_" + name, img, color))
    ob.visible_shadow = False
    ob.parent = tgt
    ob.matrix_parent_inverse = tgt.matrix_world.inverted()
    bpy.context.view_layer.update()
    gaps = _gaps(ob, tgt)
    while min(gaps, default=offset) < 0.6 * offset and subdiv < 128:  # flat tris dip over convex creases
        subdiv *= 2
        _grid(me, subdiv, w, h)
        ob.data.update()
        bpy.context.view_layer.update()
        gaps = _gaps(ob, tgt)
    res = {"ok": True, "decal": name, "target": target, "size_m": bx.r([w, h], 3), "offset_m": offset, "subdiv": subdiv,
           "gap_min_m": round(min(gaps), 5) if gaps else None, "gap_max_m": round(max(gaps), 5) if gaps else None}
    if gaps and max(gaps) > offset * 3:
        res["warning"] = "decal lifts off the surface (gaps > 3x offset): smaller --size, or split it"
    elif gaps and min(gaps) < 0.6 * offset:
        res["warning"] = "decal dips near the surface on sharp creases: raise --offset or move it off the edge"
    return res


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--target", required=True)
    p.add_argument("--at", type=float, nargs=3, required=True, help="world point near the surface")
    p.add_argument("--image", default=None)
    p.add_argument("--color", type=float, nargs=3, default=(0.8, 0.8, 0.8), help="linear RGB if no image")
    p.add_argument("--size", type=float, default=0.5, help="width in m (height from image aspect)")
    p.add_argument("--rotation", type=float, default=0.0, help="degrees about the surface normal")
    p.add_argument("--offset", type=float, default=0.002)
    p.add_argument("--subdiv", type=int, default=16)
    p.add_argument("--name", default=None)
    p.add_argument("--save", default=None)
    bx.cli(run, p)


----- carried file: scripts/smart_material.py (sha256 4ace4d3820c042c6ee60223eb2d4e0a7d4151f9af0334724e1c2cda0c57d3cdb) -----
"""Reversible "smart material" layers on existing Principled materials: edge wear (paint chipped to
an under-material), cavity grime, top dust, rust and roughness breakup, driven by curvature.

Curvature comes from a TX_Curvature point attribute computed here (convex > 0.5, concave < 0.5,
needs mid-poly density) or from a baked map (--curvature-map, e.g. bake_maps.py T_<name>_CURV) for
low-poly meshes. --ao-map adds baked AO to the grime mask. Inserts one TX_Layers group node in
front of each Principled BSDF (Base Color, Roughness, Metallic); --remove restores the originals.
Works in Cycles and EEVEE; bake to textures with blender-texture-baking bake_maps.py (no --high).
Usage:
  blender -b f.blend -P smart_material.py -- --objects Crate [--wear 0.5] [--grime 0.4] [--dust 0.3]
      [--rust 0] [--breakup 0.3] [--scale 0.1] [--edge-width 0.02] [--under-color 0.56 0.57 0.58] [--under-metallic 1]
      [--under-roughness 0.35] [--grime-color R G B] [--dust-color R G B] [--curvature-map T_CURV.png]
      [--ao-map T_AO.png] [--uv UVMap] [--save out.blend]
  blender -b f.blend -P smart_material.py -- --objects Crate --remove
  MCP: import smart_material as sm; print(sm.run(objects=["Crate"], wear=0.6, grime=0.4))
"""
import json
import os
import sys

import bpy
import numpy as np
from mathutils.kdtree import KDTree

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

GROUP, TAG, KEY, ATTR = "TX_Layers", "TX_", "tx_layers", "TX_Curvature"
WRAPPED = ("Base Color", "Roughness", "Metallic")
COLORS = ("Under Color", "Grime Color", "Dust Color")


def _lin(c):
    """sRGB 0-1 -> linear (Blender color sockets are linear)."""
    return tuple(x / 12.92 if x <= 0.04045 else ((x + 0.055) / 1.055) ** 2.4 for x in c[:3]) + (1.0,)


class _G:
    def __init__(self, nt):
        self.nt = nt

    def link(self, a, b):
        self.nt.links.new(a, b)

    def set(self, sock, v):
        if isinstance(v, bpy.types.NodeSocket):
            self.link(v, sock)
        elif v is not None:
            sock.default_value = v

    def n(self, type_, **props):
        node = self.nt.nodes.new(type_)
        for k, v in props.items():
            setattr(node, k, v)
        return node

    def math(self, op, a, b=0.0, c=None, clamp=False):
        m = self.n("ShaderNodeMath", operation=op, use_clamp=clamp)
        for i, v in enumerate((a, b, c)):
            self.set(m.inputs[i], v)
        return m.outputs[0]

    def mrange(self, v, a, b, lo=0.0, hi=1.0):
        m = self.n("ShaderNodeMapRange", clamp=True)
        for i, x in enumerate((v, a, b, lo, hi)):
            self.set(m.inputs[i], x)
        return m.outputs[0]

    def mix(self, kind, fac, a, b):
        m = self.n("ShaderNodeMix", data_type=kind)
        sock = {"FLOAT": (0, 2, 3, 0), "RGBA": (0, 6, 7, 2)}[kind]
        self.set(m.inputs[sock[0]], fac)
        self.set(m.inputs[sock[1]], a)
        self.set(m.inputs[sock[2]], b)
        return m.outputs[sock[3]]

    def noise(self, vec, scale, detail=4.0, rough=0.6):
        n = self.n("ShaderNodeTexNoise")
        self.set(n.inputs["Vector"], vec)
        self.set(n.inputs["Scale"], scale)
        n.inputs["Detail"].default_value = detail
        n.inputs["Roughness"].default_value = rough
        return n.outputs["Factor"]


def build_group():
    ng = bpy.data.node_groups.get(GROUP) or bpy.data.node_groups.new(GROUP, "ShaderNodeTree")
    ng.nodes.clear()
    ng.interface.clear()
    for nm, kind, d in (("Base Color", "Color", (0.8, 0.8, 0.8, 1)), ("Roughness", "Float", 0.5),
                        ("Metallic", "Float", 0.0), ("Curvature", "Float", 0.5), ("AO", "Float", 1.0),
                        ("Wear", "Float", 0.0), ("Grime", "Float", 0.0), ("Dust", "Float", 0.0),
                        ("Rust", "Float", 0.0), ("Breakup", "Float", 0.3), ("Scale", "Float", 0.1),
                        ("Under Color", "Color", (0.27, 0.28, 0.29, 1)), ("Under Metallic", "Float", 1.0),
                        ("Under Roughness", "Float", 0.35), ("Grime Color", "Color", (0.04, 0.03, 0.02, 1)),
                        ("Dust Color", "Color", (0.45, 0.4, 0.33, 1))):
        s = ng.interface.new_socket(nm, in_out="INPUT", socket_type=f"NodeSocket{kind}")
        s.default_value = d
    for nm, kind in (("Base Color", "Color"), ("Roughness", "Float"), ("Metallic", "Float"),
                     ("Wear Mask", "Float")):
        ng.interface.new_socket(nm, in_out="OUTPUT", socket_type=f"NodeSocket{kind}")
    g = _G(ng)
    gi, go = g.n("NodeGroupInput"), g.n("NodeGroupOutput")
    I = gi.outputs  # noqa: E741
    obj = g.n("ShaderNodeTexCoord").outputs["Object"]  # object space: masks stick to the asset
    inv = g.math("DIVIDE", 1.0, I["Scale"])
    up = g.n("ShaderNodeSeparateXYZ")
    g.link(g.n("ShaderNodeNewGeometry").outputs["Normal"], up.inputs[0])
    convex = g.mrange(I["Curvature"], 0.5, 1.0)
    concave = g.mrange(I["Curvature"], 0.5, 0.0)
    # edge wear: convexity above 1 - Wear, noise breaks the line into chips
    chips = g.math("SUBTRACT", g.noise(obj, g.math("MULTIPLY", inv, 2.0), 8.0, 0.7), 0.5)
    w_thr = g.math("SUBTRACT", 1.0, I["Wear"])
    wear = g.mrange(g.math("MULTIPLY_ADD", chips, 1.2, convex), w_thr, g.math("ADD", w_thr, 0.08))
    wear = g.math("MULTIPLY", wear, g.math("GREATER_THAN", I["Wear"], 0.0))
    # grime: cavities + (1 - AO), blotchy
    cav = g.math("MAXIMUM", concave, g.math("SUBTRACT", 1.0, I["AO"]))
    blot = g.noise(obj, inv, 4.0, 0.55)
    g_thr = g.math("SUBTRACT", 1.0, I["Grime"])
    grime = g.mrange(g.math("MULTIPLY_ADD", g.math("SUBTRACT", blot, 0.5), 0.8, cav), g_thr, g.math("ADD", g_thr, 0.2))
    grime = g.math("MULTIPLY", grime, g.math("GREATER_THAN", I["Grime"], 0.0))
    # dust: up-facing, in noisy patches whose coverage grows with Dust
    d_thr = g.math("SUBTRACT", 1.0, I["Dust"])
    patches = g.mrange(g.noise(obj, g.math("MULTIPLY", inv, 0.5), 5.0, 0.6), g.math("MULTIPLY", d_thr, 0.75),
                       g.math("ADD", g.math("MULTIPLY", d_thr, 0.75), 0.15))
    dust = g.math("MULTIPLY", g.mrange(up.outputs["Z"], 0.45, 0.85), patches)
    dust = g.math("MULTIPLY", dust, g.math("GREATER_THAN", I["Dust"], 0.0))
    # rust: blotches seeded in cavities and on worn edges
    r_n = g.noise(obj, g.math("MULTIPLY", inv, 0.7), 6.0, 0.65)
    r_seed = g.math("ADD", g.math("MAXIMUM", concave, wear), r_n)
    r_thr = g.math("MULTIPLY_ADD", I["Rust"], -0.9, 1.45)
    rust = g.mrange(r_seed, r_thr, g.math("ADD", r_thr, 0.12))
    rust = g.math("MULTIPLY", rust, g.math("GREATER_THAN", I["Rust"], 0.0))
    rust_col = g.mix("RGBA", g.noise(obj, g.math("MULTIPLY", inv, 6.0)), (0.12, 0.03, 0.01, 1), (0.3, 0.1, 0.03, 1))
    # roughness breakup: +-25% fine variation, the cheapest realism win
    br = g.math("MULTIPLY_ADD", g.math("SUBTRACT", g.noise(obj, g.math("MULTIPLY", inv, 4.0), 6.0), 0.5),
                g.math("MULTIPLY", I["Breakup"], 0.5), 1.0)
    # stack: base -> wear (reveals under-material) -> rust -> grime -> dust
    col = g.mix("RGBA", wear, I["Base Color"], I["Under Color"])
    rough = g.mix("FLOAT", wear, I["Roughness"], I["Under Roughness"])
    metal = g.mix("FLOAT", wear, I["Metallic"], I["Under Metallic"])
    col = g.mix("RGBA", rust, col, rust_col)
    rough = g.mix("FLOAT", rust, rough, 0.85)
    metal = g.mix("FLOAT", rust, metal, 0.0)
    col = g.mix("RGBA", g.math("MULTIPLY", grime, 0.85), col, I["Grime Color"])
    rough = g.mix("FLOAT", grime, rough, g.math("MAXIMUM", rough, 0.7))
    metal = g.mix("FLOAT", grime, metal, 0.0)
    col = g.mix("RGBA", dust, col, I["Dust Color"])
    rough = g.mix("FLOAT", dust, rough, 0.9)
    metal = g.mix("FLOAT", dust, metal, 0.0)
    g.link(col, go.inputs["Base Color"])
    g.link(g.math("MULTIPLY", rough, br, clamp=True), go.inputs["Roughness"])
    g.link(metal, go.inputs["Metallic"])
    g.link(wear, go.inputs["Wear Mask"])
    return ng


def curvature_attribute(ob, width=0.02, gain=1.0):
    """TX_Curvature point attribute: 0.5 flat, -> 1 convex, -> 0 concave.

    Mean elevation of the neighbours within `width` (world m) below/above the vertex tangent plane,
    so the band is ~width wide whatever the mesh density. Vertices with < 3 neighbours in range
    (low-poly) fall back to their 1-ring.
    """
    me = ob.data
    n = len(me.vertices)
    co = np.empty(n * 3, np.float32)
    me.vertices.foreach_get("co", co)
    mw = np.array(ob.matrix_world, np.float32)
    co = co.reshape(n, 3) @ mw[:3, :3].T + mw[:3, 3]
    nr = np.empty(n * 3, np.float32)
    me.vertex_normals.foreach_get("vector", nr)
    nr = nr.reshape(n, 3) @ np.linalg.inv(mw[:3, :3])  # normal matrix = inverse transpose
    nr /= np.maximum(np.linalg.norm(nr, axis=1), 1e-9)[:, None]
    ed = np.empty(len(me.edges) * 2, np.int32)
    me.edges.foreach_get("vertices", ed)
    ring = [[] for _ in range(n)]
    for a, b in zip(ed[0::2].tolist(), ed[1::2].tolist()):
        ring[a].append(b)
        ring[b].append(a)
    kd = KDTree(n)
    for i, p in enumerate(co.tolist()):
        kd.insert(p, i)
    kd.balance()
    c = np.zeros(n)
    for i in range(n):
        idx = [j for _, j, _ in kd.find_range(co[i], width) if j != i]
        if len(idx) < 3:
            idx = ring[i]
        if not idx:
            continue
        d = co[idx] - co[i]
        ln = np.maximum(np.linalg.norm(d, axis=1), 1e-9)
        c[i] = -(d @ nr[i] / ln).mean()  # sine of elevation: below the tangent plane = convex
    c = np.clip(0.5 + c * gain * 2.0, 0.0, 1.0).astype(np.float32)
    at = me.attributes.get(ATTR) or me.attributes.new(ATTR, "FLOAT", "POINT")
    at.data.foreach_set("value", c)
    edge = float(np.median(np.linalg.norm(co[ed[0::2]] - co[ed[1::2]], axis=1))) if len(ed) else 0.0
    return c, edge


def _src(sock):
    if sock.is_linked:
        lk = sock.links[0]
        return {"node": lk.from_node.name, "out": lk.from_socket.identifier}
    v = sock.default_value
    return {"value": list(v) if hasattr(v, "__len__") else v}


def _image_node(nt, name, path, uv, x, y):
    node = nt.nodes.get(name) or nt.nodes.new("ShaderNodeTexImage")
    node.name, node.location = name, (x, y)
    node.image = bpy.data.images.load(bpy.path.abspath(path), check_existing=True)
    node.image.colorspace_settings.is_data = True  # masks are data, never sRGB
    if uv:
        m = nt.nodes.get(name + "_uv") or nt.nodes.new("ShaderNodeUVMap")
        m.name, m.uv_map, m.location = name + "_uv", uv, (x - 200, y)
        nt.links.new(m.outputs["UV"], node.inputs["Vector"])
    return node.outputs["Color"]


def _apply_mat(mat, ng, vals, curv_map, ao_map, uv):
    nt = mat.node_tree
    record = json.loads(mat.get(KEY, "{}"))
    for bsdf in [n for n in nt.nodes if n.type == "BSDF_PRINCIPLED"]:
        gname = TAG + bsdf.name
        gn = nt.nodes.get(gname)
        x, y = bsdf.location.x - 280, bsdf.location.y
        if gn is None:  # first application: remember the originals
            record[bsdf.name] = {k: _src(bsdf.inputs[k]) for k in WRAPPED}
            gn = nt.nodes.new("ShaderNodeGroup")
            gn.name, gn.label, gn.node_tree, gn.location = gname, "TX Layers", ng, (x, y)
        # (re)wire on every run: re-running rebuilds the group, which recreates its sockets and drops links
        for k, src in record[bsdf.name].items():
            if "node" in src and src["node"] in nt.nodes:
                nt.links.new(nt.nodes[src["node"]].outputs[src["out"]], gn.inputs[k])
            else:
                gn.inputs[k].default_value = src["value"]
            nt.links.new(gn.outputs[k], bsdf.inputs[k])
        if curv_map:
            nt.links.new(_image_node(nt, TAG + "curv", curv_map, uv, x - 260, y - 420), gn.inputs["Curvature"])
        else:
            at = nt.nodes.get(TAG + "attr") or nt.nodes.new("ShaderNodeAttribute")
            at.name, at.attribute_type, at.attribute_name = TAG + "attr", "GEOMETRY", ATTR
            at.location = x - 260, y - 420
            nt.links.new(at.outputs["Fac"], gn.inputs["Curvature"])
        if ao_map:
            nt.links.new(_image_node(nt, TAG + "ao", ao_map, uv, x - 260, y - 700), gn.inputs["AO"])
        for k, v in vals.items():
            gn.inputs[k].default_value = v
    mat[KEY] = json.dumps(record)


def _remove_mat(mat):
    nt = mat.node_tree
    record = json.loads(mat.get(KEY, "{}"))
    for bname, socks in record.items():
        bsdf = nt.nodes.get(bname)
        if bsdf is None:
            continue
        for k, src in socks.items():
            s = bsdf.inputs[k]
            for lk in list(s.links):
                nt.links.remove(lk)
            if "node" in src and src["node"] in nt.nodes:
                nt.links.new(nt.nodes[src["node"]].outputs[src["out"]], s)
            elif "value" in src:
                s.default_value = src["value"]
    for nd in [nd for nd in nt.nodes if nd.name.startswith(TAG)]:
        nt.nodes.remove(nd)
    if KEY in mat:
        del mat[KEY]


def run(objects=None, wear=0.0, grime=0.0, dust=0.0, rust=0.0, breakup=0.3, scale=0.1,
        under_color=(0.56, 0.57, 0.58), under_metallic=1.0, under_roughness=0.35,
        grime_color=(0.22, 0.19, 0.15), dust_color=(0.71, 0.67, 0.6), curvature_map=None, ao_map=None,
        uv=None, edge_width=0.02, gain=1.0, remove=False, **_):
    bx.object_mode()
    obs = [o for o in bx.objects(objects) if o.type == "MESH"]
    mats = {s.material for o in obs for s in o.material_slots if s.material and s.material.node_tree}
    if remove:
        for m in mats:
            _remove_mat(m)
        for o in obs:
            if ATTR in o.data.attributes:
                o.data.attributes.remove(o.data.attributes[ATTR])
        return {"ok": True, "removed": sorted(m.name for m in mats), "objects": [o.name for o in obs]}
    res = {"ok": True, "objects": [o.name for o in obs], "materials": sorted(m.name for m in mats)}
    no_mat = [o.name for o in obs if not any(s.material for s in o.material_slots)]
    if no_mat:
        res["warning"] = f"no material (skipped): {no_mat}"
    if not curvature_map:
        coarse, stats = [], {}
        for o in obs:
            c, edge = curvature_attribute(o, edge_width, gain)
            stats[o.name] = {"convex_verts_pct": round(float((c > 0.65).mean()) * 100, 1),
                             "concave_verts_pct": round(float((c < 0.35).mean()) * 100, 1)}
            if edge > 4 * edge_width:
                coarse.append(o.name)
        res["curvature"] = stats
        if coarse:
            res["note"] = (f"{coarse}: low vertex density, wear spreads over whole faces. Bake a curvature "
                           "map (bake_maps.py --maps normal curvature) and pass --curvature-map")
    elif any(not o.data.uv_layers for o in obs):
        raise ValueError("--curvature-map/--ao-map need a UV map")
    ng = build_group()
    vals = {"Wear": wear, "Grime": grime, "Dust": dust, "Rust": rust, "Breakup": breakup, "Scale": scale,
            "Under Color": _lin(under_color), "Under Metallic": under_metallic,
            "Under Roughness": under_roughness, "Grime Color": _lin(grime_color), "Dust Color": _lin(dust_color)}
    for m in mats:
        _apply_mat(m, ng, vals, curvature_map, ao_map, uv)
    res["params"] = {k: v for k, v in vals.items() if k in ("Wear", "Grime", "Dust", "Rust", "Breakup", "Scale")}
    return res


if __name__ == "__main__":
    p = bx.add_common(bx.parser(__doc__))
    for k, d in (("wear", 0.0), ("grime", 0.0), ("dust", 0.0), ("rust", 0.0), ("breakup", 0.3),
                 ("scale", 0.1), ("edge-width", 0.02), ("under-metallic", 1.0), ("under-roughness", 0.35), ("gain", 1.0)):
        p.add_argument(f"--{k}", type=float, default=d)
    p.add_argument("--under-color", type=float, nargs=3, default=(0.56, 0.57, 0.58), help="sRGB 0-1")
    p.add_argument("--grime-color", type=float, nargs=3, default=(0.22, 0.19, 0.15), help="sRGB 0-1")
    p.add_argument("--dust-color", type=float, nargs=3, default=(0.71, 0.67, 0.6), help="sRGB 0-1")
    p.add_argument("--curvature-map", default=None)
    p.add_argument("--ao-map", default=None)
    p.add_argument("--uv", default=None, help="UV map for the mask images (default: active)")
    p.add_argument("--remove", action="store_true")
    bx.cli(run, p)


