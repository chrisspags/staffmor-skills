---
name: blender-hair-grooming
description: "Hair and fur in Blender 5.3 - hair curves on a surface, guides + interpolated children with the bundled hair node assets (clump, curl, noise, droop), density masks, Principled Hair BSDF (melanin), Curves Sculpt combing, 5.2 node Hair Dynamics, game hair cards with a rendered strand atlas, Alembic/USD groom export. Use for hair, fur, beards, eyebrows, grass tufts. Use it to use Blender Hair Grooming for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Hair Grooming

Hair and fur in Blender 5.3 - hair curves on a surface, guides + interpolated children with the bundled hair node assets (clump, curl, noise, droop), density masks, Principled Hair BSDF (melanin), Curves Sculpt combing, 5.2 node Hair Dynamics, game hair cards with a rendered strand atlas, Alembic/USD groom export. Use for hair, fur, beards, eyebrows, grass tufts.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-hair-grooming
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-hair-grooming/SKILL.md
- SKILL.md sha256: 4708ab11848b8f3a7fbf2ec887174d0db2a1756a2db718dee831c6e7236569a9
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

----- carried file: SKILL.md (sha256 4708ab11848b8f3a7fbf2ec887174d0db2a1756a2db718dee831c6e7236569a9) -----
---
name: blender-hair-grooming
description: Hair and fur in Blender 5.3 - hair curves on a surface, guides + interpolated children with the bundled hair node assets (clump, curl, noise, droop), density masks, Principled Hair BSDF (melanin), Curves Sculpt combing, 5.2 node Hair Dynamics, game hair cards with a rendered strand atlas, Alembic/USD groom export. Use for hair, fur, beards, eyebrows, grass tufts.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Hair grooming

The execution model is in `blender-core`. Hair physics details are in `blender-simulation`, and look-dev in `blender-lighting-lookdev`.

## One call each
```
scripts/groom.py -- --surface Head --mask Scalp --length 0.15 --children 150000 --clump 0.5
scripts/groom.py -- --surface Head --mask Beard --length 0.02 --droop 0.2 --curl 0.004 --melanin 0.9 --name Beard
scripts/groom.py -- --surface Body --length 0.025 --droop 0.3 --clump 0.3 --name Fur
scripts/groom.py -- --cards Hair --card-count 150 --atlas-res 2048 --out //textures      # game hair cards
```

## How pros groom
1. **Surface first**: the scalp is a mesh (or the head itself) with **UVs** (hair attaches by UV) and a **vertex group** painted where hair grows. That group becomes the density mask, so soft edges give a natural hairline.
2. **Guides → children**: a few hundred to a few thousand guides carry the shape, and thousands of interpolated children give the volume. Style the guides, never the children.
3. **Shape in layers**: length, then clump (strands gather into locks), then curl/wave, then frizz/noise, then profile (thin tips). Keep each a separate modifier you can toggle.
4. **Comb by hand** for anything hero: Curves Sculpt mode brushes (`Comb`, `Add`, `Puff`, `Pinch`, `Grow/Shrink`, `Smooth`, `Slide`, `Density`, `Delete`, `Pull Tips`). Procedural droop gives a believable base, not a hairstyle.
5. Look-dev under the final lights. Hair reads mostly from **specular** and depth (clumps catch highlights), not albedo.

## groom.py
- Runs 5.2's Add Empty Hair (`object.curves_empty_hair_add`). It parents to the surface, sets `surface`/`surface_uv_map`, adds **Capture Rest Geometry** to the surface, and adds the node **Hair Dynamics** modifier (pinned last, experimental). Then it stacks the bundled assets: Generate (`--density` guides/m²) → Interpolate (`--children`/m², `--viewport` fraction in the viewport) → Clump → Curl → Displace + Shrinkwrap (`--droop` × length down, kept 2 mm above the surface) → Noise → Set Hair Curve Profile (`--radius`, tip taper).
- **Clump/curl guide distance = 10% of `--length`.** The asset's default 0.1 m collapses a whole head into a few tufts.
- Each asset stays a modifier with live inputs, so tweak there. Inputs by name: `getattr(md.properties.inputs, identifier).value`; vertex-group masks use `.type = "ATTRIBUTE"`, `.attribute_name`.
- It reports curves, mean length, the max root gap to the surface (must be ~0) and the modifier stacks. Evaluated counts in background mode use the viewport amount.

## Numbers
| | Value |
|---|---|
| Human scalp | ~100–150k hairs, ~200/cm². CG: 30k–150k rendered strands, 300–3000 guides |
| Strand radius | real 0.03–0.05 mm. Use 0.05 mm (`--radius 0.00005`), thicker with fewer strands |
| Melanin (Principled Hair, Chiang) | black 1.0 · dark brown 0.8 · brown 0.65 · light brown 0.45 · blond 0.25 · platinum 0.1. Red: 0.5 + redness 0.9. Grey: 0 + tint |
| Roughness | 0.25–0.35 (glossy) … 0.5 (dry). Radial roughness 0.3 |
| Fur | length 1–5 cm, density 200k–2M/m², little clump |
`HUANG` (4.0+) models elliptical cross-sections and is better for close-ups. `CHIANG` is the reference default.

## Game hair cards (`--cards HAIR`)
- Picks `--card-count` well-spread strands (farthest-point sampling) of the evaluated groom and builds a ribbon along each: `--card-width` m, tapering to 30% at the tip, lying flat on the surface (side = tangent × surface normal). UV v runs root 0 → tip 1, one atlas column per card (`--atlas-columns`).
- Renders the atlas with Cycles from flat strand clumps: `T_<name>_BC` (darker roots, coverage in alpha, Standard view), plus `T_<name>_RootTip` and `T_<name>_ID` (Raw, linear data). The card material uses Dithered alpha with no backface culling.
- Pros layer cards from the scalp outward: dense, wide, opaque cards on the scalp to hide skin; mid layers; then thin flyaway cards on top. Budgets: hero 20k–60k tris, NPC 5k–15k. Bend cards in S/C shapes, never flat planes, and check from every angle. Engines use alpha test/dither + depth prepass, root-tip for darkening/AO and ID for per-strand variation. Add a tangent (flow) map along V for anisotropic specular.

## Export grooms
Strand hair for UE Groom/Houdini: Alembic (`wm.alembic_export`) or USD (`wm.usd_export(export_curves=True)`). Both write the evaluated curves (measured: 246/246 curves round-trip). Bake the modifier stack first if the target needs guides only.

## Gotchas
- No UVs on the surface means `Generate` has nothing to attach to. Add UVs before grooming.
- Changing the surface topology after grooming breaks attachment. Groom last, or re-run.
- Scale: apply the head's scale. Lengths and densities are world meters.
- Viewport: keep `--viewport` ≤ 0.2 on full heads. Final strand counts only appear in renders.
- Hair Dynamics simulates on playback. For stills on frame 1 it's a pass-through. Bake it (`blender-simulation`) before animated renders.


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


----- carried file: scripts/groom.py (sha256 d4c7789d1fa67c436c6f74a50c56b76585a812b7cb9dc7dac38235f579cfee0f) -----
"""Groom hair curves on a surface with Blender's bundled hair node assets, and turn a groom into
game hair cards with a rendered strand atlas.

Groom: Add Empty Hair (5.2: attaches to --surface, UV, rest geometry, node Hair Dynamics), then
Generate (density per m^2, optional vertex-group mask) -> Clump -> Curl -> Droop (Displace +
Shrinkwrap off the scalp) -> Noise -> Set Profile, plus a
Principled Hair BSDF (melanin). Every asset stays a modifier with live inputs.
Cards: ribbons along --card-count well-spaced strands of the evaluated groom (UV v: root 0 -> tip 1,
one atlas column per card), plus an atlas rendered with Cycles from flat strand clumps:
T_<name>_BC (color + coverage alpha), T_<name>_RootTip, T_<name>_ID.
Usage:
  blender -b f.blend -P groom.py -- --surface Head [--mask Scalp] [--density 2000] [--children 100000] [--viewport 0.2]
      [--length 0.12]
      [--points 12] [--clump 0.5] [--curl 0] [--droop 0.8] [--noise 0.003] [--radius 0.00005] [--melanin 0.65]
      [--redness 0.1] [--roughness 0.3] [--seed 0] [--name Hair] [--save out.blend]
  blender -b f.blend -P groom.py -- --cards Hair [--card-count 120] [--card-width 0.012]
      [--atlas-columns 8] [--atlas-res 1024] [--out //textures] [--save out.blend]
  MCP: import groom; print(groom.run(surface="Head", density=20000, length=0.12))
"""
import os
import random
import sys

import bpy
import numpy as np
from mathutils import Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

ASSETS = ("Generate Hair Curves", "Interpolate Hair Curves", "Clump Hair Curves", "Curl Hair Curves", "Displace Hair Curves",
          "Shrinkwrap Hair Curves", "Hair Curves Noise", "Set Hair Curve Profile")


def _assets():
    path = os.path.join(bpy.utils.system_resource("DATAFILES"), "assets", "nodes", "procedural_hair_node_assets.blend")
    need = [n for n in ASSETS if n not in bpy.data.node_groups]
    if need:
        with bpy.data.libraries.load(path, link=False) as (src, dst):
            dst.node_groups = need
    return {n: bpy.data.node_groups[n] for n in ASSETS}


def _modifier(ob, group, vals):
    md = ob.modifiers.get(group.name) or ob.modifiers.new(group.name, "NODES")
    md.node_group = group
    ids = {}
    for i in group.interface.items_tree:  # assets reuse names ("Surface" Object + Geometry): "Name:Type" picks one
        if getattr(i, "in_out", "") == "INPUT":
            ids.setdefault(i.name, i.identifier)
            ids[f"{i.name}:{i.socket_type[len('NodeSocket'):]}"] = i.identifier
    for k, v in vals.items():
        sock = getattr(md.properties.inputs, ids[k])
        if isinstance(v, tuple) and v[0] == "ATTR":
            sock.type, sock.attribute_name = "ATTRIBUTE", v[1]
        else:
            sock.value = v
    return md


def hair_material(name, melanin, redness, roughness):
    mat = bpy.data.materials.get(name) or bpy.data.materials.new(name)
    nt = mat.node_tree
    nt.nodes.clear()
    out = nt.nodes.new("ShaderNodeOutputMaterial")
    h = nt.nodes.new("ShaderNodeBsdfHairPrincipled")
    h.model, h.parametrization = "CHIANG", "MELANIN"
    h.inputs["Melanin"].default_value = melanin
    h.inputs["Melanin Redness"].default_value = redness
    h.inputs["Roughness"].default_value = roughness
    h.inputs["Radial Roughness"].default_value = 0.3
    nt.links.new(h.outputs[0], out.inputs["Surface"])
    return mat


def groom(surface, mask=None, density=2000.0, children=100000.0, viewport=0.2, length=0.12, points=12, clump=0.5, curl=0.0, droop=0.8,
          noise=0.003, radius=0.00005, melanin=0.65, redness=0.1, roughness=0.3, seed=0, name="Hair"):
    surf = bpy.data.objects[surface]
    if not surf.data.uv_layers:
        raise ValueError(f"{surface} needs a UV map (hair attaches by UV)")
    if mask and mask not in surf.vertex_groups:
        raise KeyError(f"vertex group {mask!r} not on {surface}")
    before = set(bpy.data.objects)
    bx.select_only([surf])
    with bpy.context.temp_override(object=surf, active_object=surf, selected_objects=[surf]):
        bpy.ops.object.curves_empty_hair_add()
    hair = next(o for o in bpy.data.objects if o not in before and o.type == "CURVES")
    hair.name = hair.data.name = name
    g = _assets()
    gen = {"Hair Length": length, "Density": density, "Control Points": points, "Seed": seed}
    if mask:
        gen["Density Mask"] = ("ATTR", mask)
    _modifier(hair, g["Generate Hair Curves"], gen)
    if children > 0:  # guides -> interpolated children: the production way to get strand counts
        ch = {"Density": children, "Viewport Amount": viewport, "Interpolation Guides": 4, "Seed": seed}
        if mask:
            ch["Density Mask"] = ("ATTR", mask)
        _modifier(hair, g["Interpolate Hair Curves"], ch)
    guide = max(0.004, length * 0.1)  # asset default 0.1 m clumps a whole head into a few tufts
    if clump > 0:
        _modifier(hair, g["Clump Hair Curves"], {"Factor": clump, "Shape": 0.5, "Guide Distance": guide, "Seed": seed})
    if curl > 0:
        _modifier(hair, g["Curl Hair Curves"], {"Factor": 1.0, "Radius": curl, "Frequency": 3.0,
                                                "Guide Distance": guide, "Seed": seed})
    if droop > 0:  # gravity: tips fall by droop x length, then pushed back above the scalp
        _modifier(hair, g["Displace Hair Curves"], {"Displace Vector": (0.0, 0.0, -droop * length), "Shape": 0.35})
        _modifier(hair, g["Shrinkwrap Hair Curves"], {"Surface Input Type": "Object", "Surface:Object": surf,
                                                      "Offset Distance": 0.002, "Lock Roots": True})
    if noise > 0:
        _modifier(hair, g["Hair Curves Noise"], {"Distance": noise, "Seed": seed})
    _modifier(hair, g["Set Hair Curve Profile"], {"Radius": radius, "Shape": 0.5})
    mat = hair_material("M_" + name, melanin, redness, roughness)
    hair.data.materials.clear()
    hair.data.materials.append(mat)
    for md in hair.modifiers:  # the material lives on the generated curves, set by the Generate input
        if md.node_group and md.node_group.name == "Generate Hair Curves":
            ids = {i.name: i.identifier for i in md.node_group.interface.items_tree if getattr(i, "in_out", "") == "INPUT"}
            getattr(md.properties.inputs, ids["Hair Material"]).value = mat
    stats = curve_stats(hair, surf)
    return {"ok": True, "hair": hair.name, "surface": surface, "modifiers": [m.name for m in hair.modifiers],
            "surface_modifiers": [m.name for m in surf.modifiers], "material": mat.name, **stats}


def _evaluated(hair):
    ev = hair.evaluated_get(bpy.context.evaluated_depsgraph_get()).data
    n = len(ev.points)
    pos = np.empty(n * 3, np.float32)
    ev.attributes["position"].data.foreach_get("vector", pos)
    off = np.empty(len(ev.curves) + 1, np.int32)
    ev.curve_offset_data.foreach_get("value", off)
    mw = np.array(hair.matrix_world, np.float32)
    return pos.reshape(-1, 3) @ mw[:3, :3].T + mw[:3, 3], off


def curve_stats(hair, surf):
    pos, off = _evaluated(hair)
    if len(off) < 2:
        return {"curves": 0}
    roots, tips = pos[off[:-1]], pos[off[1:] - 1]
    seg = np.linalg.norm(np.diff(pos, axis=0), axis=1)
    lens = np.array([seg[a:b - 1].sum() for a, b in zip(off[:-1], off[1:])])
    sinv = surf.matrix_world.inverted()
    sev = surf.evaluated_get(bpy.context.evaluated_depsgraph_get())
    gap = max((surf.matrix_world @ sev.closest_point_on_mesh(sinv @ Vector(r))[1] - Vector(r)).length
              for r in roots[:: max(1, len(roots) // 400)])
    return {"curves": int(len(off) - 1), "points": int(len(pos)), "length_mean_m": round(float(lens.mean()), 4),
            "root_gap_max_m": round(gap, 5), "tip_z_mean": round(float(tips[:, 2].mean()), 4)}


def _spaced(roots, k, rng):
    """Farthest-point sampling: k well-spread curve indices."""
    k = min(k, len(roots))
    pick = [rng.randrange(len(roots))]
    d = np.linalg.norm(roots - roots[pick[0]], axis=1)
    for _ in range(k - 1):
        i = int(d.argmax())
        pick.append(i)
        d = np.minimum(d, np.linalg.norm(roots - roots[i], axis=1))
    return pick


def build_cards(hair, count=120, width=0.012, columns=8, seed=0):
    surf = hair.data.surface
    pos, off = _evaluated(hair)
    roots = pos[off[:-1]]
    rng = random.Random(seed)
    idx = _spaced(roots, count, rng)
    sev = surf.evaluated_get(bpy.context.evaluated_depsgraph_get()) if surf else None
    verts, faces, uvs = [], [], []
    for c, ci in enumerate(idx):
        p = pos[off[ci]:off[ci + 1]]
        if len(p) < 2:
            continue
        nrm = Vector((0, 0, 1))
        if sev is not None:  # side vector = tangent x surface normal: cards lie flat on the head
            sinv = surf.matrix_world.inverted()
            nrm = (surf.matrix_world.to_3x3() @ sev.closest_point_on_mesh(sinv @ Vector(p[0]))[2]).normalized()
        col = c % columns
        u0, u1 = col / columns, (col + 1) / columns
        base = len(verts)
        n = len(p)
        for j in range(n):
            t = Vector(p[min(j + 1, n - 1)] - p[max(j - 1, 0)]).normalized()
            side = t.cross(nrm)
            if side.length < 1e-6:
                side = t.orthogonal()
            side.normalize()
            w = width * 0.5 * (1.0 - 0.7 * j / (n - 1))  # taper to 30% at the tip
            verts += [Vector(p[j]) - side * w, Vector(p[j]) + side * w]
            v = j / (n - 1)
            uvs += [(u0, v), (u1, v)]
        for j in range(n - 1):
            a = base + 2 * j
            faces.append((a, a + 1, a + 3, a + 2))
    me = bpy.data.meshes.new(hair.name + "_Cards")
    me.from_pydata([tuple(v) for v in verts], [], faces)
    uv = me.uv_layers.new(name="UVMap")
    loop_v = np.empty(len(me.loops), np.int32)
    me.loops.foreach_get("vertex_index", loop_v)
    uv.uv.foreach_set("vector", np.array(uvs, np.float32)[loop_v].ravel())
    ob = bpy.data.objects.get(me.name)
    if ob is None:
        ob = bpy.data.objects.new(me.name, me)
        bpy.context.scene.collection.objects.link(ob)
    else:
        ob.data = me
    return ob, len(idx), len(faces)


def render_atlas(name, columns=8, res=1024, out="//textures", seed=0, color=(0.12, 0.07, 0.04)):
    """Flat strand clumps (one per column) rendered orthographically: BC+alpha, root-tip, ID."""
    rng = np.random.default_rng(seed)
    src = bpy.context.window.scene if bpy.context.window else bpy.context.scene
    sc = bpy.data.scenes.new("HairAtlas")
    strands, pts = 40, 16
    curves = bpy.data.hair_curves.new("HairAtlas")
    curves.add_curves([pts] * (strands * columns))
    P = np.zeros((strands * columns, pts, 3), np.float32)
    for c in range(columns):
        cx = (c + 0.5) / columns
        for s in range(strands):
            k = c * strands + s
            x0 = cx + rng.uniform(-0.38, 0.38) / columns
            ln = rng.uniform(0.82, 0.98)
            t = np.linspace(0, 1, pts)
            wave = 0.04 / columns * np.sin(t * rng.uniform(4, 9) + rng.uniform(0, 6.28))
            pinch = (cx - x0) * t ** 1.5 * 0.6  # clump toward the column center at the tip
            P[k, :, 0] = x0 + wave + pinch
            P[k, :, 2] = 0.01 + t * ln
    curves.attributes["position"].data.foreach_set("vector", P.ravel())
    rad = curves.attributes.get("radius") or curves.attributes.new("radius", "FLOAT", "POINT")
    rad.data.foreach_set("value", np.full(strands * columns * pts, 0.6 / res, np.float32))  # ~1.2 px wide
    ob = bpy.data.objects.new("HairAtlas", curves)
    sc.collection.objects.link(ob)
    cam = bpy.data.objects.new("AtlasCam", bpy.data.cameras.new("AtlasCam"))
    sc.collection.objects.link(cam)
    cam.data.type, cam.data.ortho_scale = "ORTHO", 1.0
    cam.location, cam.rotation_euler = (0.5, -2.0, 0.5), (np.pi / 2, 0, 0)
    sc.camera = cam
    sc.render.engine = "CYCLES"
    sc.cycles.samples, sc.cycles.device = 16, "CPU"
    sc.render.resolution_x = sc.render.resolution_y = res
    sc.render.film_transparent = True
    sc.render.image_settings.file_format, sc.render.image_settings.color_mode = "PNG", "RGBA"
    mat = bpy.data.materials.new("HairAtlas_Emit")
    nt = mat.node_tree
    nt.nodes.clear()
    o, em, info = (nt.nodes.new(t) for t in ("ShaderNodeOutputMaterial", "ShaderNodeEmission", "ShaderNodeHairInfo"))
    nt.links.new(em.outputs[0], o.inputs["Surface"])
    curves.materials.append(mat)
    out_dir = bpy.path.abspath(out)
    os.makedirs(out_dir, exist_ok=True)
    paths = {}
    for key, setup in (("BC", "color"), ("RootTip", "Intercept"), ("ID", "Random")):
        for lk in list(em.inputs["Color"].links):
            nt.links.remove(lk)
        if setup == "color":  # darker roots, the usual card albedo
            mix = nt.nodes.get("rootdark") or nt.nodes.new("ShaderNodeMix")
            mix.name, mix.data_type = "rootdark", "RGBA"
            mix.inputs[6].default_value = tuple(x * 0.45 for x in color) + (1,)
            mix.inputs[7].default_value = (*color, 1)
            nt.links.new(info.outputs["Intercept"], mix.inputs[0])
            nt.links.new(mix.outputs[2], em.inputs["Color"])
        else:
            nt.links.new(info.outputs[setup], em.inputs["Color"])
        sc.view_settings.view_transform = "Standard" if key == "BC" else "Raw"  # data maps stay linear
        sc.render.filepath = os.path.join(out_dir, f"T_{name}_{key}.png")
        with bpy.context.temp_override(scene=sc):
            bpy.ops.render.render(write_still=True, scene=sc.name)
        paths[key] = sc.render.filepath
    for d in (ob, cam):
        bpy.data.objects.remove(d)
    bpy.data.scenes.remove(sc)
    if bpy.context.window:
        bpy.context.window.scene = src
    return paths


def card_material(name, bc_path):
    mat = bpy.data.materials.get("M_" + name) or bpy.data.materials.new("M_" + name)
    nt = mat.node_tree
    bsdf = bx.node(nt, "BSDF_PRINCIPLED")
    tex = bx.node(nt, "TEX_IMAGE") or nt.nodes.new("ShaderNodeTexImage")
    tex.image = bpy.data.images.load(bc_path, check_existing=True)
    tex.location = bsdf.location.x - 320, bsdf.location.y
    nt.links.new(tex.outputs["Color"], bsdf.inputs["Base Color"])
    nt.links.new(tex.outputs["Alpha"], bsdf.inputs["Alpha"])
    bsdf.inputs["Roughness"].default_value = 0.45
    mat.surface_render_method = "DITHERED"
    mat.use_backface_culling = False  # cards are seen from both sides
    return mat


def run(surface=None, cards=None, mask=None, density=2000.0, children=100000.0, viewport=0.2, length=0.12, points=12, clump=0.5, curl=0.0,
        droop=0.8, noise=0.003, radius=0.00005, melanin=0.65, redness=0.1, roughness=0.3, seed=0, name="Hair",
        card_count=120, card_width=0.012, atlas_columns=8, atlas_res=1024, out="//textures", **_):
    bx.object_mode()
    if surface:
        return groom(surface, mask, density, children, viewport, length, points, clump, curl, droop, noise, radius, melanin, redness,
                     roughness, seed, name)
    if not cards:
        raise ValueError("give --surface (groom) or --cards HAIR_OBJECT")
    hair = bpy.data.objects[cards]
    ob, n_cards, quads = build_cards(hair, card_count, card_width, atlas_columns, seed)
    paths = render_atlas(cards + "Card", atlas_columns, atlas_res, out, seed)
    mat = card_material(cards + "Card", paths["BC"])
    ob.data.materials.clear()
    ob.data.materials.append(mat)
    if hair.parent:
        ob.parent = hair.parent
        ob.matrix_parent_inverse = hair.parent.matrix_world.inverted()
    return {"ok": True, "cards": ob.name, "card_count": n_cards, "tris": quads * 2, "atlas": paths,
            "material": mat.name}


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--surface", default=None)
    p.add_argument("--cards", default=None, help="hair curves object to convert to cards")
    p.add_argument("--mask", default=None, help="surface vertex group = density mask")
    for k, t, d in (("density", float, 2000.0), ("children", float, 100000.0), ("viewport", float, 0.2), ("length", float, 0.12), ("points", int, 12),
                    ("clump", float, 0.5), ("curl", float, 0.0), ("droop", float, 0.8), ("noise", float, 0.003), ("radius", float, 0.00005),
                    ("melanin", float, 0.65), ("redness", float, 0.1), ("roughness", float, 0.3), ("seed", int, 0),
                    ("card-count", int, 120), ("card-width", float, 0.012), ("atlas-columns", int, 8),
                    ("atlas-res", int, 1024)):
        p.add_argument(f"--{k}", type=t, default=d)
    p.add_argument("--name", default="Hair")
    p.add_argument("--out", default="//textures")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


