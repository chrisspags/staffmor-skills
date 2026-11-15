---
name: blender-simulation
description: "Physics in Blender 5.3 - rigid bodies (density mass, shapes, bake to keys), classic cloth presets and pinning, new node-based Cloth/Hair Dynamics (XPBD, Collider, effectors), Mantaflow fluids, hair curves, GN simulation zones, headless baking. Use for destruction, drapes, flags, falling objects, liquids, smoke, hair motion. Use it to use Blender Simulation for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Simulation

Physics in Blender 5.3 - rigid bodies (density mass, shapes, bake to keys), classic cloth presets and pinning, new node-based Cloth/Hair Dynamics (XPBD, Collider, effectors), Mantaflow fluids, hair curves, GN simulation zones, headless baking. Use for destruction, drapes, flags, falling objects, liquids, smoke, hair motion.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-simulation
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-simulation/SKILL.md
- SKILL.md sha256: b4c80843a7bbc5e6e31266837f16cab973ed7d4cab45d204d8a7dedb9114f5ce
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

----- carried file: SKILL.md (sha256 b4c80843a7bbc5e6e31266837f16cab973ed7d4cab45d204d8a7dedb9114f5ce) -----
---
name: blender-simulation
description: Physics in Blender 5.3 - rigid bodies (density mass, shapes, bake to keys), classic cloth presets and pinning, new node-based Cloth/Hair Dynamics (XPBD, Collider, effectors), Mantaflow fluids, hair curves, GN simulation zones, headless baking. Use for destruction, drapes, flags, falling objects, liquids, smoke, hair motion.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Simulation

The execution model is in `blender-core`. Procedural sim zones are in `blender-geometry-nodes`.

## One call
```
scripts/sim_setup.py -- --rigid --active Crate1 Crate2 --passive Floor --density 500 --frames 1 120 --bake --to-keys
scripts/sim_setup.py -- --cloth Flag --preset cotton --pin Pin --colliders Pole --bake
scripts/sim_setup.py -- --gn-cloth Sheet --colliders Table --set Bendiness=0.5 Stretchiness=0.1 --bake
```
`--bake` steps through every frame in order (this works headless for point caches **and** GN simulation zones) and reports final positions and `min_z`, so you can verify contact. `--to-keys` turns rigid-body motion into keyframes for engines.

## Choose the solver
| Need | Use |
|---|---|
| Falling/stacking/destruction | Rigid Body (Bullet). Pre-fracture with Cell Fracture (extension) or GN Voronoi |
| Clothing, flags, drapes (production-proven) | Classic **Cloth** modifier + Collision modifiers |
| New node-based cloth/hair, custom forces, procedural setups | **Cloth Dynamics (Experimental)** / **Hair Dynamics** assets (5.2, XPBD) |
| Liquids, smoke, fire | Mantaflow fluid domain + flow/effector (`fluid.bake_all`) |
| Hair grooms | Curves objects + hair node assets (`procedural_hair_node_assets`), Hair Dynamics for motion |
| Growth, trails, custom per-frame logic | GN Simulation zone |
| Soft jiggle for games | bones with spring/jiggle in-engine, or Wiggle-style constraints baked to keys |

## Rigid bodies
- Real scale and real mass matter: mass = volume × density (wood 500–700, concrete 2400, steel 7850, plastic 950 kg/m³). The script computes it.
- Collision shape: `CONVEX_HULL` for dynamic objects (fast, stable), `MESH` only for **passive** concave colliders, and primitives (`BOX`, `SPHERE`, `CAPSULE`) when they fit.
- Stability: substeps 10 and iterations 10 (set by the script). Use a small collision margin (1 mm). Avoid objects starting interpenetrated.
- Export: bake to keyframes (`--to-keys`; the built-in `rigidbody.bake_to_keyframes` needs a UI, so the script samples `matrix_world` itself), then export the actions (`blender-export-pipelines`).

## Classic cloth
- Presets (from Blender's): cotton, denim, leather, rubber, silk. The mesh needs even quad density (2–5 cm edges for clothing). Use a subdivided plane or retopologized garment, never ngons.
- **Pinning**: vertex group with weight 1 = pinned (`settings.vertex_group_mass`). Animate pinned verts with hooks/armature.
- Collisions: colliders get a `COLLISION` modifier (thickness 1–5 mm), plus self-collision for folds. Raise `quality` (steps) for fast motion.
- Apply cloth as a shape (`modifier_apply_as_shapekey`) or bake to an Alembic/point cache for render. Games: bake to bones, or apply a static drape.

## Node-based dynamics (5.2, experimental)
- Assets live in `datafiles/assets/nodes/geometry_nodes_dynamics_assets.blend`: `Cloth Dynamics (Experimental)`, `Hair Dynamics`, `Collider`, `Set Effector`, `Custom Force`, `Custom Effector`. The script appends them.
- Cloth inputs include `Pin Group` (attribute), `Stretchiness`, `Bendiness`, `Substeps` (5), `Constraint Steps` (15), `Mass`, `Friction`, `Collision Radius`, `Linear Damping`, `Gravity`, `Tearing` (+ mode/threshold), `Effectors Collection`, `Effectors` (bundle).
- Colliders: put a `Collider` modifier on each collider object and add those objects to the collection fed into `Effectors Collection` (the script does both).
- Hair: Add → Empty Hair sets up the surface + `Capture Rest Geometry`. Hair Dynamics reads the rest/deformed surface through geometry bundles.
- Limits (5.2): no self-collision yet, no built-in wind/turbulence (build a `Custom Force`). Interfaces may change, so pin the Blender version in production.
- The solver itself (`GeometryNodeXPBDSolver`) takes a `World` bundle, `Delta Time`, `Substeps`, `Constraint Iterations`. Building directly on it is advanced; start from the assets.

## Fluids (Mantaflow) quick setup
Domain object (`FLUID` modifier `fluid_type="DOMAIN"`, `domain_type="LIQUID"|"GAS"`), resolution 64 preview / 128–256 final, cache directory set and `cache_type="ALL"` for headless; flow objects `fluid_type="FLOW"` (`flow_type` LIQUID/SMOKE/FIRE, `flow_behavior` INFLOW/GEOMETRY); obstacles `EFFECTOR`. Bake with `bpy.ops.fluid.bake_all()` under a context override with the domain active. This is slow. Test at low resolution first.

## Rules
- Simulations are frame-rate and scale dependent. Set `scene.render.fps` and the scale before tuning.
- Always bake before rendering/exporting, and never rely on viewport playback order.
- GN simulation zones: bake per modifier (`mod.bakes`, `object.geometry_node_bake_single`), or step frames sequentially (script) in background.
- Point caches in background: stepping frames from `frame_start` fills the cache. `ptcache.bake_all(bake=True)` needs a valid context.
- Verify with `look(mode="frames")` plus the numbers (`min_z` ≈ the collider top = contact, no tunnelling).

## Gotchas
- Objects tunnelling through colliders: thin colliders, too few substeps, or too-fast motion. Thicken, raise substeps/quality, or use a bigger collision distance.
- Exploding cloth at frame 1: starting interpenetration or a zero-area face. Run `blender-asset-qa`, offset the start.
- Rigid body world cache ranges are separate from the scene range (the script syncs them).
- Changing anything (frame range, settings) invalidates caches. Re-bake.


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


----- carried file: scripts/sim_setup.py (sha256 8c9f7cf99b4539343873caf707dd1b8eff8d78c55ccd19f9aa2dae26ef7150f2) -----
"""Set up and bake simulations: rigid bodies, classic cloth (presets), 5.2 node-based cloth
(experimental Cloth Dynamics asset + Collider assets), then bake / bake-to-keyframes.

Usage:
  blender -b f.blend -P sim_setup.py -- --rigid --active Crate1 Crate2 --passive Floor [--shape CONVEX_HULL]
      [--density 500] [--frames 1 120] [--bake] [--to-keys] [--save out.blend]
  blender -b f.blend -P sim_setup.py -- --cloth Flag --preset cotton --pin PinGroup --colliders Pole [--bake]
  blender -b f.blend -P sim_setup.py -- --gn-cloth Sheet --colliders Table --set Bendiness=0.5 [--bake]
  MCP: import sim_setup as s; print(s.run(rigid=True, active=["Crate"], passive=["Floor"], bake=True))
Returns per-object settings and, after baking, the final world positions / evaluated bounds.
"""
import os
import sys

import bmesh
import bpy

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

CLOTH = {  # Blender's built-in presets (scripts/presets/cloth)
    "cotton": dict(quality=5, mass=0.3, tension_stiffness=15, compression_stiffness=15, shear_stiffness=15,
                   bending_stiffness=0.5, tension_damping=5, air_damping=1),
    "denim": dict(quality=12, mass=1, tension_stiffness=40, compression_stiffness=40, shear_stiffness=40,
                  bending_stiffness=10, tension_damping=25, air_damping=1),
    "leather": dict(quality=15, mass=0.4, tension_stiffness=80, compression_stiffness=80, shear_stiffness=80,
                    bending_stiffness=150, tension_damping=25, air_damping=1),
    "rubber": dict(quality=7, mass=3, tension_stiffness=15, compression_stiffness=15, shear_stiffness=15,
                   bending_stiffness=25, tension_damping=25, air_damping=1),
    "silk": dict(quality=5, mass=0.15, tension_stiffness=5, compression_stiffness=5, shear_stiffness=5,
                 bending_stiffness=0.05, tension_damping=0, air_damping=1),
}
DYN_BLEND = "geometry_nodes_dynamics_assets.blend"


def _ctx(ob):
    return bpy.context.temp_override(object=ob, active_object=ob, selected_objects=[ob],
                                     selected_editable_objects=[ob])


def _volume(ob):
    bm = bmesh.new()
    bm.from_object(ob, bpy.context.evaluated_depsgraph_get())
    bm.transform(ob.matrix_world)
    v = abs(bm.calc_volume(signed=False))
    bm.free()
    return v


def _asset_group(name_prefix):
    ng = next((g for g in bpy.data.node_groups if g.name.startswith(name_prefix)), None)
    if ng:
        return ng
    path = os.path.join(bpy.utils.system_resource("DATAFILES"), "assets", "nodes", DYN_BLEND)
    with bpy.data.libraries.load(path, link=False) as (src, dst):
        dst.node_groups = [n for n in src.node_groups if n.startswith(name_prefix)][:1]
    if not dst.node_groups:
        raise RuntimeError(f"asset '{name_prefix}' not found in {DYN_BLEND} (needs Blender 5.2+)")
    return dst.node_groups[0]


def _set_inputs(mod, values):
    items = {i.name: i.identifier for i in mod.node_group.interface.items_tree if getattr(i, "in_out", "") == "INPUT"}
    for k, v in values.items():
        it = getattr(mod.properties.inputs, items[k])
        if isinstance(v, str) and v.startswith("@"):
            it.type, it.attribute_name = "ATTRIBUTE", v[1:]
        else:
            it.value = v


def _num(s):
    try:
        return int(s)
    except ValueError:
        try:
            return float(s)
        except ValueError:
            return {"true": True, "false": False}.get(s.lower(), s)


def run(rigid=False, active=None, passive=None, shape="CONVEX_HULL", density=500.0, friction=0.5,
        bounce=0.1, cloth=None, preset="cotton", pin=None, colliders=None, gn_cloth=None, set=None,  # noqa: A002
        frames=None, bake=False, to_keys=False, **_):
    bx.object_mode()
    sc = bpy.context.scene
    if frames:
        sc.frame_start, sc.frame_end = frames
    out = {"ok": True}
    if rigid:
        if sc.rigidbody_world is None:
            with bpy.context.temp_override(scene=sc):
                bpy.ops.rigidbody.world_add()
        rbw = sc.rigidbody_world
        if rbw.collection is None:
            rbw.collection = bpy.data.collections.new("RigidBodyWorld")
        rbw.point_cache.frame_start, rbw.point_cache.frame_end = sc.frame_start, sc.frame_end
        rbw.substeps_per_frame, rbw.solver_iterations = 10, 10
        rec = {}
        for kind, names in (("ACTIVE", active or []), ("PASSIVE", passive or [])):
            for ob in bx.objects(names):
                if ob.rigid_body is None:
                    with _ctx(ob):
                        bpy.ops.rigidbody.object_add(type=kind)
                rb = ob.rigid_body
                rb.type = kind
                rb.collision_shape = "MESH" if kind == "PASSIVE" and shape == "CONVEX_HULL" and len(
                    ob.data.polygons) > 6 else shape
                rb.friction, rb.restitution = friction, bounce
                rb.use_margin, rb.collision_margin = True, 0.001
                if kind == "ACTIVE":
                    rb.mass = max(_volume(ob) * density, 0.01)
                rec[ob.name] = {"type": kind, "shape": rb.collision_shape, "mass": round(rb.mass, 3)}
        out["rigid"] = rec
    if cloth:
        ob = bpy.data.objects[cloth]
        m = next((m for m in ob.modifiers if m.type == "CLOTH"), None) or ob.modifiers.new("Cloth", "CLOTH")
        for k, v in CLOTH[preset].items():
            setattr(m.settings, k, v)
        m.collision_settings.use_collision = True
        m.collision_settings.use_self_collision = True
        m.collision_settings.distance_min = 0.005
        if pin:
            m.settings.vertex_group_mass = pin
        m.point_cache.frame_start, m.point_cache.frame_end = sc.frame_start, sc.frame_end
        out["cloth"] = {"object": ob.name, "preset": preset, "pin": pin}
    if gn_cloth:
        ob = bpy.data.objects[gn_cloth]
        ng = _asset_group("Cloth Dynamics")
        mod = next((m for m in ob.modifiers if m.type == "NODES" and m.node_group == ng), None) \
            or ob.modifiers.new("Cloth Dynamics", "NODES")
        mod.node_group = ng
        vals = {k: _num(v) for k, v in (kv.split("=", 1) for kv in set or [])}
        if pin:
            vals["Pin Group"] = f"@{pin}"
        if colliders:
            col = bpy.data.collections.get("Effectors") or bpy.data.collections.new("Effectors")
            if col.name not in sc.collection.children:
                sc.collection.children.link(col)
            vals["Effectors Collection"] = col
        _set_inputs(mod, vals)
        out["gn_cloth"] = {"object": ob.name, "group": ng.name, "inputs": {k: str(v) for k, v in vals.items()}}
    if colliders:
        cg = _asset_group("Collider") if gn_cloth else None
        for c in bx.objects(colliders):
            if gn_cloth:
                if not any(m.type == "NODES" and m.node_group == cg for m in c.modifiers):
                    c.modifiers.new("Collider", "NODES").node_group = cg
                col = bpy.data.collections["Effectors"]
                if c.name not in col.objects:
                    col.objects.link(c)
            if (cloth or not gn_cloth) and not any(m.type == "COLLISION" for m in c.modifiers):
                c.modifiers.new("Collision", "COLLISION")
        out["colliders"] = colliders
    if bake:
        # step through frames in order: works for point caches AND GN simulation zones headless
        keyed = [bpy.data.objects[n] for n, r in out.get("rigid", {}).items() if r["type"] == "ACTIVE"]             if rigid and to_keys else []
        mats = {o: [] for o in keyed}
        for f in range(sc.frame_start, sc.frame_end + 1):
            sc.frame_set(f)
            for o in keyed:
                mats[o].append((f, o.matrix_world.copy()))
        if keyed:  # rigidbody.bake_to_keyframes needs a UI context; do it by hand
            for o, samples in mats.items():
                with _ctx(o):
                    bpy.ops.rigidbody.object_remove()
                o.rotation_mode = "QUATERNION"
                for f, m in samples:
                    o.matrix_world = m
                    o.keyframe_insert("location", frame=f)
                    o.keyframe_insert("rotation_quaternion", frame=f)
            out["baked_to_keyframes"] = [o.name for o in keyed]
        res = {}
        for n in list(out.get("rigid", {})) + [x for x in (cloth, gn_cloth) if x]:
            ob = bpy.data.objects[n]
            ev = ob.evaluated_get(bpy.context.evaluated_depsgraph_get())
            zs = [(ev.matrix_world @ v.co).z for v in ev.data.vertices] if ev.type == "MESH" else [0]
            res[n] = {"loc": bx.r(tuple(ev.matrix_world.translation), 3), "min_z": round(min(zs), 3)}
        out["final_frame"] = sc.frame_end
        out["result"] = res
    return out


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--rigid", action="store_true")
    p.add_argument("--active", nargs="*", default=None)
    p.add_argument("--passive", nargs="*", default=None)
    p.add_argument("--shape", default="CONVEX_HULL", choices=["CONVEX_HULL", "MESH", "BOX", "SPHERE", "CAPSULE",
                                                             "CYLINDER", "CONE", "COMPOUND"])
    p.add_argument("--density", type=float, default=500.0, help="kg/m3 (wood 500, concrete 2400, steel 7850)")
    p.add_argument("--friction", type=float, default=0.5)
    p.add_argument("--bounce", type=float, default=0.1)
    p.add_argument("--cloth", default=None)
    p.add_argument("--preset", default="cotton", choices=list(CLOTH))
    p.add_argument("--pin", default=None, help="vertex group (pinned = weight 1)")
    p.add_argument("--colliders", nargs="*", default=None)
    p.add_argument("--gn-cloth", default=None)
    p.add_argument("--set", nargs="*", default=None, help="GN cloth inputs Name=value")
    p.add_argument("--frames", nargs=2, type=int, default=None)
    p.add_argument("--bake", action="store_true")
    p.add_argument("--to-keys", action="store_true", help="rigid bodies -> keyframes (for export)")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


