---
name: blender-stylized-npr
description: "Stylized / NPR looks in Blender 5.3 - toon and cel shading (bands, shadow tint, rim, hard specular), anime faces with custom normals, inverted-hull outlines with smoothed outline normals for game engines, Line Art and Freestyle lines, Grease Pencil drawing, unlit export. Use for anime, cartoon, comic, cel-shaded or outlined styles. Use it to use Blender Stylized Npr for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Stylized NPR

Stylized / NPR looks in Blender 5.3 - toon and cel shading (bands, shadow tint, rim, hard specular), anime faces with custom normals, inverted-hull outlines with smoothed outline normals for game engines, Line Art and Freestyle lines, Grease Pencil drawing, unlit export. Use for anime, cartoon, comic, cel-shaded or outlined styles.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-stylized-npr
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-stylized-npr/SKILL.md
- SKILL.md sha256: 78042e1fbfc1e095767e6c84657668c6e051014ab544d595e12016451e8746dd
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

----- carried file: SKILL.md (sha256 78042e1fbfc1e095767e6c84657668c6e051014ab544d595e12016451e8746dd) -----
---
name: blender-stylized-npr
description: Stylized / NPR looks in Blender 5.3 - toon and cel shading (bands, shadow tint, rim, hard specular), anime faces with custom normals, inverted-hull outlines with smoothed outline normals for game engines, Line Art and Freestyle lines, Grease Pencil drawing, unlit export. Use for anime, cartoon, comic, cel-shaded or outlined styles.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Stylized / NPR

The execution model is in `blender-core`. Base colors still come from `blender-pbr-materials`/`blender-texturing`. This skill replaces how they're lit.

## One call each
```
scripts/toon_setup.py -- --objects Hero Sword --bands 2 --rim 0.4 --outline 0.004
scripts/toon_setup.py -- --objects Hero --bands 3 --spec 0.3 --smooth-normals      # + engine outline data
scripts/toon_setup.py -- --objects Hero --lighting scene                           # EEVEE: all lights + cast shadows
scripts/toon_setup.py -- --line-art --outline 0                                    # scene-wide Line Art
scripts/toon_setup.py -- --objects Hero Sword --remove --line-art                  # exact restore
```

## toon_setup.py
- Inserts an `NPR_Toon` emission group between each material's Principled base color and the output, and records the original surface link for `--remove`. Re-running updates values in place.
- **`--lighting key`** (default, Cycles + EEVEE): shading = N·L against one sun (`--light`; `NPR_Key` is created if there's none). Drivers follow the sun's rotation, so rotate the sun to art-direct the shadow shape. This is how engine toon shaders work, and the look matches after export.
- **`--lighting scene`**: Shader to RGB on a white diffuse, so every light and cast shadow shapes the bands. **EEVEE only.** Measured: in Cycles, Shader to RGB returns a constant regardless of light (identical render at 0, 3 and 10 W/m² sun).
- Bands: 2 (lit/shadow, classic anime) or 3 (adds a mid band 0.45 above `--threshold`). `--softness` (0.02) is the half-width of the band edge, so 0 aliases. `--shadow-tint` multiplies the base color: use cool and saturated (0.6, 0.55, 0.75), never grey/black, because grey shadows read as dirty.
- `--rim` (0–1) adds a lit-side rim, and `--spec` (0–1) a hard Blinn highlight disc (0.2–0.4 for hair/metal, 0 for skin).
- Sets **view transform Standard**: AgX/Filmic desaturate and compress flat colors, so the albedo you pick is the pixel you get only under Standard. The original is restored on `--remove`.

## Outlines (pros use several at once)
| Method | Where it works | Notes |
|---|---|---|
| Inverted hull (`--outline`, m) | Cycles, EEVEE, engines | Solidify outward, flipped normals, outline slot, Backfacing→transparent. Width 2–6 mm on a 1.75 m character. `--outline-group` = vertex group for width (taper toward tips, 0 inside the mouth) |
| `--smooth-normals` | engine outline shaders | `NPR_OutlineNormal` corner color = position-welded normal in tangent space (0.5 + 0.5n). Hard edges/UV splits no longer open gaps. Decode `n = TBN·(c·2−1)` |
| Line Art (`--line-art`, Grease Pencil) | renders | contour + crease + intersection from the camera. Needs a scene camera. `--line-radius` (m) |
| Freestyle | renders | `scene.render.use_freestyle = True`, `line_thickness` px. Slowest, most options |
Known hull limits: lines at intersections and inner creases are missing (use Line Art for those in renders), and hard-edged meshes split the hull. In Blender, merge by distance before the Solidify. In engines, use `--smooth-normals`.

## Anime faces and hair
- Face shadows from real normals look blotchy. Transfer **custom normals** from a simple ellipsoid proxy: a Data Transfer modifier with `use_loop_data=True`, `data_types_loops={'CUSTOM_NORMAL'}`, `loop_mapping='POLYINTERP_NEAREST'` (no auto smooth needed since 4.1), masked by a face vertex group. Engines import the custom normals (FBX/glTF export normals).
- For a stylized nose/cheek shadow, many games use an SDF face shadow texture sampled with the light angle in-engine. Author it as a grayscale threshold map, not in the node tree.
- Hair: a strong `--spec` plus a hand-painted highlight band ("angel ring") in the base color texture.

## Grease Pencil (5.x API)
```python
gp = bpy.data.grease_pencils.new("Ink"); ob = bpy.data.objects.new("Ink", gp); scene.collection.objects.link(ob)
mat = bpy.data.materials.new("Ink"); bpy.data.materials.create_gpencil_data(mat); gp.materials.append(mat)
drawing = gp.layers.new("Lines").frames.new(1).drawing
drawing.add_strokes([3]); s = drawing.strokes[0]
for i, p in enumerate(s.points): p.position, p.radius = (i * 0.5, 0, 0), 0.01   # radius in m
```
Strokes expose `cyclic`, `material_index`, `fill_id`, `hide_stroke`. Raw attributes: `drawing.attributes` (`position`, `radius`). `GreasePencilv3`/`grease_pencils_v3` are gone (5.0). 5.2 Line Art can emit fill strokes (`fill_strokes`).

## To game engines
Node toon shading doesn't export. Export the base color textures and rebuild the toon ramp in the engine (UE material/post-process, Unity URP toon shader, Godot `ShaderMaterial`), driven by the same sun direction. Ship the hull as a second material slot (apply the modifier), or as `NPR_OutlineNormal` for a shader outline pass.
For flat, unlit assets in glTF, use a **Background** shader, or Light Path *Is Camera Ray* mixing Transparent→Background: both export as `KHR_materials_unlit`. Emission exports as emissive on a black base, not unlit (measured).

## Gotchas
- Apply scale before `--outline`: Solidify thickness is in object space.
- Bloom and AO fight the flat look. Keep the world dim and uniform, and use one key light plus maybe a rim light.
- `--lighting scene` bands shift with light energy (luminance 0.3 ≈ threshold 0). Raise/lower `--threshold` instead of the light power.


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


----- carried file: scripts/toon_setup.py (sha256 17b311952b856a4c252b592373b43459f6dedab3deed7f48ca70ca7a6f26e1d9) -----
"""Reversible toon/cel look: banded shading, shadow tint, rim, hard specular, inverted-hull outlines,
smoothed outline normals for engine shaders, and an optional Line Art (Grease Pencil) pass.

--lighting key (default): N.L against one sun (--light, created if missing) through drivers. Works in
Cycles and EEVEE and matches engine toon shaders. --lighting scene: EEVEE Shader to RGB, reacting
to every light and cast shadows (Shader to RGB is constant in Cycles). Sets view transform Standard
(AgX desaturates flat colors). --remove restores materials, slots, modifiers and view transform.
Usage:
  blender -b f.blend -P toon_setup.py -- --objects Hero Sword [--bands 2|3] [--shadow-tint 0.6 0.55 0.75]
      [--threshold 0.0] [--softness 0.02] [--rim 0.4] [--spec 0.0] [--lighting key|scene] [--light Sun]
      [--outline 0.004] [--outline-color 0.05 0.04 0.06] [--outline-group LineWidth]
      [--smooth-normals] [--line-art] [--line-radius 0.002] [--save out.blend]
  blender -b f.blend -P toon_setup.py -- --objects Hero Sword --remove
  MCP: import toon_setup as t; print(t.run(objects=["Hero"], bands=3, outline=0.004, rim=0.4))
"""
import json
import os
import sys

import bpy
import numpy as np

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

GROUP, TAG, KEY = "NPR_Toon", "NPR_", "npr_toon"
OUTLINE_MAT, OUTLINE_MOD, NORMAL_ATTR = "NPR_M_Outline", "NPR_Outline", "NPR_OutlineNormal"
LINEART = "NPR_LineArt"


def _lin(c):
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

    def math(self, op, a, b=0.0, clamp=False):
        m = self.n("ShaderNodeMath", operation=op, use_clamp=clamp)
        self.set(m.inputs[0], a)
        self.set(m.inputs[1], b)
        return m.outputs[0]

    def vmath(self, op, a, b=None):
        m = self.n("ShaderNodeVectorMath", operation=op)
        self.set(m.inputs[0], a)
        self.set(m.inputs[1], b)
        return m.outputs["Value" if op == "DOT_PRODUCT" else "Vector"]

    def step(self, v, edge, soft):
        m = self.n("ShaderNodeMapRange", interpolation_type="SMOOTHSTEP", clamp=True)
        self.set(m.inputs[0], v)
        self.set(m.inputs[1], self.math("SUBTRACT", edge, soft))
        self.set(m.inputs[2], self.math("ADD", edge, soft))
        return m.outputs[0]

    def mix(self, fac, a, b, blend="MIX"):
        m = self.n("ShaderNodeMix", data_type="RGBA", blend_type=blend)
        self.set(m.inputs[0], fac)
        self.set(m.inputs[6], a)
        self.set(m.inputs[7], b)
        return m.outputs[2]


def build_group():
    ng = bpy.data.node_groups.get(GROUP) or bpy.data.node_groups.new(GROUP, "ShaderNodeTree")
    ng.nodes.clear()
    ng.interface.clear()
    for nm, kind, d in (("Base Color", "Color", (0.8, 0.8, 0.8, 1)), ("Light Direction", "Vector", (0.3, -0.5, 0.8)),
                        ("Scene Lighting", "Float", 0.0), ("Bands", "Float", 2.0), ("Threshold", "Float", 0.0),
                        ("Softness", "Float", 0.02), ("Shadow Tint", "Color", (0.32, 0.27, 0.52, 1)),
                        ("Rim", "Float", 0.0), ("Specular", "Float", 0.0)):
        s = ng.interface.new_socket(nm, in_out="INPUT", socket_type=f"NodeSocket{kind}")
        s.default_value = d
    ng.interface.new_socket("Shader", in_out="OUTPUT", socket_type="NodeSocketShader")
    g = _G(ng)
    gi, go = g.n("NodeGroupInput"), g.n("NodeGroupOutput")
    I = gi.outputs  # noqa: E741
    geo = g.n("ShaderNodeNewGeometry")
    N, V = geo.outputs["Normal"], geo.outputs["Incoming"]
    L = g.vmath("NORMALIZE", I["Light Direction"])
    ndl = g.vmath("DOT_PRODUCT", N, L)
    # scene lighting (EEVEE): luminance of a lit white diffuse, remapped to the same -1..1 range
    s2r = g.n("ShaderNodeShaderToRGB")
    g.link(g.n("ShaderNodeBsdfDiffuse").outputs[0], s2r.inputs[0])
    lum = g.n("ShaderNodeRGBToBW")
    g.link(s2r.outputs["Color"], lum.inputs[0])
    scene_v = g.n("ShaderNodeMapRange", clamp=False)
    g.link(lum.outputs[0], scene_v.inputs[0])
    scene_v.inputs[1].default_value, scene_v.inputs[2].default_value = 0.0, 0.6
    scene_v.inputs[3].default_value, scene_v.inputs[4].default_value = -1.0, 1.0
    shade = g.n("ShaderNodeMix", data_type="FLOAT")
    g.link(I["Scene Lighting"], shade.inputs[0])
    g.link(ndl, shade.inputs[2])
    g.link(scene_v.outputs[0], shade.inputs[3])
    s = shade.outputs[0]
    lit = g.step(s, I["Threshold"], I["Softness"])
    # optional mid band (Bands >= 3) halfway between shadow and light, 0.45 above the threshold
    mid = g.math("MULTIPLY", g.step(s, g.math("ADD", I["Threshold"], 0.45), I["Softness"]),
                 g.math("GREATER_THAN", I["Bands"], 2.5))
    shadow_col = g.mix(1.0, I["Base Color"], I["Shadow Tint"], "MULTIPLY")
    mid_col = g.mix(0.5, shadow_col, I["Base Color"])
    three = g.math("GREATER_THAN", I["Bands"], 2.5)
    col = g.mix(lit, shadow_col, g.mix(three, I["Base Color"], g.mix(mid, mid_col, I["Base Color"])))
    # hard specular: N.H above 1 - size (Blinn half vector), only on the lit side
    H = g.vmath("NORMALIZE", g.vmath("ADD", L, V))
    spec_on = g.math("GREATER_THAN", I["Specular"], 0.0)
    spec = g.step(g.vmath("DOT_PRODUCT", N, H), g.math("SUBTRACT", 1.0, g.math("MULTIPLY", I["Specular"], 0.03)), 0.002)
    spec = g.math("MULTIPLY", g.math("MULTIPLY", spec, lit), spec_on)
    col = g.mix(spec, col, (1, 1, 1, 1), "SCREEN")
    # rim: grazing angles on the lit side
    lw = g.n("ShaderNodeLayerWeight")
    lw.inputs["Blend"].default_value = 0.5
    rim = g.step(lw.outputs["Facing"], g.math("SUBTRACT", 1.0, g.math("MULTIPLY", I["Rim"], 0.35)), 0.02)
    rim = g.math("MULTIPLY", g.math("MULTIPLY", rim, lit), g.math("GREATER_THAN", I["Rim"], 0.0))
    col = g.mix(g.math("MULTIPLY", rim, 0.6), col, (1, 1, 1, 1), "SCREEN")
    em = g.n("ShaderNodeEmission")
    g.link(col, em.inputs["Color"])
    g.link(em.outputs[0], go.inputs[0])
    return ng


def _outline_material(color):
    mat = bpy.data.materials.get(OUTLINE_MAT) or bpy.data.materials.new(OUTLINE_MAT)
    nt = mat.node_tree
    nt.nodes.clear()
    out = nt.nodes.new("ShaderNodeOutputMaterial")
    em, tr, mx = (nt.nodes.new(t) for t in ("ShaderNodeEmission", "ShaderNodeBsdfTransparent", "ShaderNodeMixShader"))
    geo = nt.nodes.new("ShaderNodeNewGeometry")
    em.inputs["Color"].default_value = _lin(color)
    nt.links.new(geo.outputs["Backfacing"], mx.inputs[0])  # flipped hull: only its far shell faces us
    nt.links.new(em.outputs[0], mx.inputs[1])
    nt.links.new(tr.outputs[0], mx.inputs[2])
    nt.links.new(mx.outputs[0], out.inputs["Surface"])
    mat.use_backface_culling = True  # EEVEE/Workbench; Cycles relies on the Backfacing mix
    mat.surface_render_method = "DITHERED"
    return mat


def _key_light(name):
    if name:
        return bpy.data.objects[name]
    sun = next((o for o in bpy.context.scene.objects if o.type == "LIGHT" and o.data.type == "SUN"), None)
    if sun is None:
        sun = bpy.data.objects.new("NPR_Key", bpy.data.lights.new("NPR_Key", "SUN"))
        bpy.context.scene.collection.objects.link(sun)
        sun.rotation_euler = (0.7, 0.0, 0.6)
        sun.data.energy = 3.0
    return sun


def _drive_light(sock, sun):
    """Light Direction = the sun's local +Z in world space (the sun shines along -Z)."""
    for i in range(3):
        fc = sock.driver_add("default_value", i)
        d = fc.driver
        d.type = "SCRIPTED"
        for v in list(d.variables):
            d.variables.remove(v)
        var = d.variables.new()
        var.name, var.type = "m", "SINGLE_PROP"
        var.targets[0].id, var.targets[0].data_path = sun, f"matrix_world[2][{i}]"
        d.expression = "m"


def _apply_mat(mat, ng, vals, sun):
    nt = mat.node_tree
    out = next((n for n in nt.nodes if n.type == "OUTPUT_MATERIAL" and n.is_active_output), None)
    bsdf = bx.node(nt, "BSDF_PRINCIPLED")
    if out is None:
        return False
    gn = nt.nodes.get(TAG + "toon")
    surf = out.inputs["Surface"]
    if gn is None:  # first application: remember the original surface
        rec = {"out": out.name}
        if surf.is_linked:
            rec["from"] = [surf.links[0].from_node.name, surf.links[0].from_socket.identifier]
        mat[KEY] = json.dumps(rec)
        gn = nt.nodes.new("ShaderNodeGroup")
        gn.name, gn.label, gn.node_tree = TAG + "toon", "NPR Toon", ng
        gn.location = out.location.x - 220, out.location.y + 220
    # (re)wire on every run: re-running rebuilds the group, which recreates its sockets and drops links
    if bsdf is not None:
        bc = bsdf.inputs["Base Color"]
        if bc.is_linked:
            nt.links.new(bc.links[0].from_socket, gn.inputs["Base Color"])
        else:
            gn.inputs["Base Color"].default_value = bc.default_value
    nt.links.new(gn.outputs[0], surf)
    for k, v in vals.items():
        gn.inputs[k].default_value = v
    if sun is not None:
        _drive_light(gn.inputs["Light Direction"], sun)
    return True


def _remove_mat(mat):
    nt = mat.node_tree
    rec = json.loads(mat.get(KEY, "{}"))
    out = nt.nodes.get(rec.get("out", ""))
    for nd in [nd for nd in nt.nodes if nd.name.startswith(TAG)]:
        if nd.inputs.get("Light Direction") is not None:
            nd.inputs["Light Direction"].driver_remove("default_value")
        nt.nodes.remove(nd)
    if out is not None and "from" in rec and rec["from"][0] in nt.nodes:
        nt.links.new(nt.nodes[rec["from"][0]].outputs[rec["from"][1]], out.inputs["Surface"])
    if KEY in mat:
        del mat[KEY]


def smooth_outline_normals(ob, uv=None):
    """NPR_OutlineNormal corner color: position-averaged normal in tangent space, packed 0.5 + 0.5 n.

    Engine outline shaders extrude along this instead of the split normal, so hard edges don't open
    gaps. Decode: n = TBN * (c * 2 - 1)."""
    me = ob.data
    if not me.uv_layers:
        raise ValueError(f"{ob.name}: --smooth-normals needs a UV map (tangent space)")
    me.calc_tangents(uvmap=uv or me.uv_layers.active.name)
    nl, nv = len(me.loops), len(me.vertices)
    co = np.empty(nv * 3, np.float32)
    me.vertices.foreach_get("co", co)
    key = np.unique(np.round(co.reshape(-1, 3), 5), axis=0, return_inverse=True)[1].ravel()
    vn = np.empty(nv * 3, np.float32)
    me.vertex_normals.foreach_get("vector", vn)
    acc = np.zeros((key.max() + 1, 3))
    np.add.at(acc, key, vn.reshape(-1, 3))  # weld split vertices by position
    acc /= np.maximum(np.linalg.norm(acc, axis=1), 1e-9)[:, None]
    lv = np.empty(nl, np.int32)
    me.loops.foreach_get("vertex_index", lv)
    t, n, sgn = np.empty(nl * 3, np.float32), np.empty(nl * 3, np.float32), np.empty(nl, np.float32)
    me.loops.foreach_get("tangent", t)
    me.loops.foreach_get("normal", n)
    me.loops.foreach_get("bitangent_sign", sgn)
    t, n = t.reshape(-1, 3), n.reshape(-1, 3)
    b = np.cross(n, t) * sgn[:, None]
    s = acc[key[lv]]
    ts = np.stack([(t * s).sum(1), (b * s).sum(1), (n * s).sum(1)], 1)
    me.free_tangents()
    at = me.color_attributes.get(NORMAL_ATTR) or me.color_attributes.new(NORMAL_ATTR, "FLOAT_COLOR", "CORNER")
    at.data.foreach_set("color", np.hstack([ts * 0.5 + 0.5, np.ones((nl, 1))]).astype(np.float32).ravel())
    return float(ts[:, 2].min())


def _line_art(radius, color):
    ob = bpy.data.objects.get(LINEART)
    if ob is None:
        gp = bpy.data.grease_pencils.new(LINEART)
        gp.layers.new("Lines")
        ob = bpy.data.objects.new(LINEART, gp)
        bpy.context.scene.collection.objects.link(ob)
    gp = ob.data
    mat = bpy.data.materials.get("NPR_M_Line") or bpy.data.materials.new("NPR_M_Line")
    if not mat.is_grease_pencil:
        bpy.data.materials.create_gpencil_data(mat)
    mat.grease_pencil.color = _lin(color)
    if mat.name not in gp.materials:
        gp.materials.append(mat)
    md = ob.modifiers.get("LineArt") or ob.modifiers.new("LineArt", "LINEART")
    md.source_type, md.target_layer, md.target_material = "SCENE", "Lines", mat
    md.use_contour = md.use_crease = md.use_intersection = True
    md.radius = radius
    return ob.name


def run(objects=None, bands=2, shadow_tint=(0.6, 0.55, 0.75), threshold=0.0, softness=0.02, rim=0.0,
        spec=0.0, lighting="key", light=None, outline=0.004, outline_color=(0.05, 0.04, 0.06),
        outline_group=None, smooth_normals=False, line_art=False, line_radius=0.002, remove=False, **_):
    bx.object_mode()
    sc = bpy.context.scene
    obs = [o for o in bx.objects(objects) if o.type == "MESH"]
    mats = {s.material for o in obs for s in o.material_slots if s.material and s.material.node_tree
            and s.material.name != OUTLINE_MAT}
    if remove:
        for m in mats:
            _remove_mat(m)
        for o in obs:
            md = o.modifiers.get(OUTLINE_MOD)
            if md:
                o.modifiers.remove(md)
            idx = o.data.materials.find(OUTLINE_MAT)
            if idx >= 0:
                o.data.materials.pop(index=idx)
            ca = o.data.color_attributes.get(NORMAL_ATTR)
            if ca:
                o.data.color_attributes.remove(ca)
        if KEY in sc:
            sc.view_settings.view_transform = sc[KEY]
            del sc[KEY]
        la = bpy.data.objects.get(LINEART)
        if la and line_art:
            bpy.data.objects.remove(la)
        return {"ok": True, "removed": sorted(m.name for m in mats), "objects": [o.name for o in obs]}
    if lighting not in ("key", "scene"):
        raise ValueError("--lighting must be key or scene")
    sun = _key_light(light) if lighting == "key" else None
    ng = build_group()
    vals = {"Bands": float(bands), "Threshold": threshold, "Softness": softness, "Shadow Tint": _lin(shadow_tint),
            "Rim": rim, "Specular": spec, "Scene Lighting": 1.0 if lighting == "scene" else 0.0}
    done = [m.name for m in mats if _apply_mat(m, ng, vals, sun)]
    if KEY not in sc:
        sc[KEY] = sc.view_settings.view_transform
    sc.view_settings.view_transform = "Standard"
    res = {"ok": True, "objects": [o.name for o in obs], "materials": sorted(done), "lighting": lighting,
           "view_transform": "Standard"}
    if sun is not None:
        res["key_light"] = sun.name
    if lighting == "scene" and sc.render.engine != "BLENDER_EEVEE":
        res["warning"] = "lighting=scene needs EEVEE (Shader to RGB is constant in Cycles)"
    no_mat = [o.name for o in obs if not any(s.material for s in o.material_slots)]
    if no_mat:
        res["warning"] = f"no material (skipped): {no_mat}"
    if outline > 0:
        omat = _outline_material(outline_color)
        for o in obs:
            if o.data.materials.find(OUTLINE_MAT) < 0:
                o.data.materials.append(omat)
            md = o.modifiers.get(OUTLINE_MOD) or o.modifiers.new(OUTLINE_MOD, "SOLIDIFY")
            md.thickness, md.offset = outline, 1.0  # grow outward only
            md.use_flip_normals, md.use_rim, md.use_quality_normals = True, False, True
            md.material_offset = o.data.materials.find(OUTLINE_MAT)  # shell faces use the outline slot
            if outline_group:
                md.vertex_group = outline_group if outline_group in o.vertex_groups else ""
        res["outline"] = {"modifier": OUTLINE_MOD, "thickness_m": outline}
    if smooth_normals:
        res["outline_normals"] = {o.name: {"attribute": NORMAL_ATTR, "min_z": round(smooth_outline_normals(o), 3)}
                                  for o in obs}
    if line_art:
        res["line_art"] = _line_art(line_radius, outline_color)
        if sc.camera is None:
            res["warning"] = "Line Art needs a scene camera"
    return res


if __name__ == "__main__":
    p = bx.add_common(bx.parser(__doc__))
    p.add_argument("--bands", type=int, default=2, choices=(2, 3))
    p.add_argument("--shadow-tint", type=float, nargs=3, default=(0.6, 0.55, 0.75), help="sRGB multiplier")
    for k, d in (("threshold", 0.0), ("softness", 0.02), ("rim", 0.0), ("spec", 0.0), ("outline", 0.004),
                 ("line-radius", 0.002)):
        p.add_argument(f"--{k}", type=float, default=d)
    p.add_argument("--lighting", default="key", choices=("key", "scene"))
    p.add_argument("--light", default=None, help="sun object for key lighting (default: first sun)")
    p.add_argument("--outline-color", type=float, nargs=3, default=(0.05, 0.04, 0.06), help="sRGB")
    p.add_argument("--outline-group", default=None, help="vertex group scaling outline width")
    p.add_argument("--smooth-normals", action="store_true")
    p.add_argument("--line-art", action="store_true")
    p.add_argument("--remove", action="store_true")
    bx.cli(run, p)


