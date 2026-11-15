---
name: blender-scene-setup
description: "Set up and audit Blender scenes the way studios do - units and real-world scale, collection layout, naming conventions (SM_/SK_/T_/M_), origins, linking vs appending, library overrides, asset libraries and catalogs, collection exporters, orphan/path cleanup. Use when starting a project, organizing a .blend, or before handoff/export. Use it to use Blender Scene Setup for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Scene Setup

Set up and audit Blender scenes the way studios do - units and real-world scale, collection layout, naming conventions (SM_/SK_/T_/M_), origins, linking vs appending, library overrides, asset libraries and catalogs, collection exporters, orphan/path cleanup. Use when starting a project, organizing a .blend, or before handoff/export.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-scene-setup
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-scene-setup/SKILL.md
- SKILL.md sha256: fbfc9b4fb42fd3434d4112700eeda86049908cd65e5f9d939f043e5358d69a25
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

----- carried file: SKILL.md (sha256 fbfc9b4fb42fd3434d4112700eeda86049908cd65e5f9d939f043e5358d69a25) -----
---
name: blender-scene-setup
description: Set up and audit Blender scenes the way studios do - units and real-world scale, collection layout, naming conventions (SM_/SK_/T_/M_), origins, linking vs appending, library overrides, asset libraries and catalogs, collection exporters, orphan/path cleanup. Use when starting a project, organizing a .blend, or before handoff/export.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Scene Setup & Hygiene

The execution model and verification steps are in `blender-core`.

## Procedure
1. Run `scripts/scene_audit.py` (add `--fix purge scale paths` only on files you own). It reports units, unapplied/negative scale, default names, objects in the scene root, missing images, orphans and far-off origins.
2. Set units: Metric, Unit Scale **1.0**, Length meters. Keep 1.0 even for Unreal/Roblox, because exporters handle the conversion (see `blender-export-pipelines`).
3. Build the collection layout (below). Every object must be in a named collection, never the scene root.
4. Name everything with the conventions below. Rename after every duplicate or join so no `.001` suffixes remain.
5. Set origins: props at the bottom-center (they sit on the ground at Z=0), characters at world origin between the feet, doors/hinges at the pivot.
6. Apply rotation and scale on meshes (Ctrl+A). Keep location unless the asset should export at the origin.
7. Re-run the audit. It's done when `issues` is empty or every remaining issue is intentional and explained.

## Collection layout (one asset per .blend, or one collection per asset)
```
ASSET_Crate
├── Crate_high      # sculpt / subdiv source (exclude from export)
├── Crate_low       # game mesh(es) SM_Crate, SM_Crate_LOD1..
├── Crate_bake      # cages, bake helpers
├── Crate_collision # UCX_SM_Crate_00 (UE) / Crate-col (Godot)
└── Crate_ref       # reference images/blockout (hide_render)
```
Use **Collection Exporters** (4.2+) to define the export once per collection, then re-export with one call:
```python
with bpy.context.temp_override(collection=col):
    bpy.ops.collection.exporter_add(name="IO_FH_gltf2")
ex = col.exporters[-1]; ex.export_properties.filepath = "//export/SM_Crate.glb"
with bpy.context.temp_override(collection=col):
    bpy.ops.collection.exporter_export(index=len(col.exporters) - 1)
```
`bpy.ops.wm.collection_export_all()` re-runs every collection exporter. 5.3: glTF exporters set the origin with `collection_center_mode` (`WORLD_ORIGIN`, `CENTER_MASS`, `OBJECT_POSITION`, `INSTANCE_OFFSET`). Collections also get one **importer** (USD only, `collection.importer_add` / `importer_import`) whose settings are saved in the .blend.

## Naming conventions (Unreal-style, accepted by all engines)
| Type | Pattern | Example |
|---|---|---|
| Static mesh | `SM_<Name>[_LOD#]` | `SM_Crate_LOD1` |
| Skeletal mesh / rig | `SK_<Name>` / `RIG_<Name>` (armature object `Armature` or `root`) | `SK_Hero` |
| Material | `M_<Name>` / instance `MI_<Name>` | `M_Wood_Oak` |
| Texture | `T_<Name>_<Suffix>`: `_BC` base color, `_N` normal, `_ORM` (R=AO G=Rough B=Metal), `_E` emissive, `_M` mask | `T_Crate_ORM` |
| Collision | UE `UCX_<Mesh>_##`, Godot suffix `-col`/`-colonly`/`-convcolonly` | `UCX_SM_Crate_00` |
| Bones/sides | `.L`/`.R` suffix (Blender mirror tools depend on it) | `upper_arm.L` |
| Actions | `<Rig>_<Clip>` | `Hero_Run` |
Use ASCII only, no spaces, and PascalCase or snake_case consistently across the project.

## Real-world scale reference (meters)
Door 2.0–2.1 × 0.9 · ceiling 2.4–2.7 · table 0.75 · chair seat 0.45 · counter 0.9 · stair rise 0.18 / tread 0.28 · adult human 1.7–1.8 (eyes 1.6) · car 4.5 × 1.8 × 1.5. Roblox: 1 stud ≈ 0.28 m; default character ≈ 5 studs tall. Wrong scale breaks physics, lighting falloff, DOF and texel density, so check `ob.dimensions` first.

## Linking, appending, overrides
- **Append** (`libraries.load(link=False)`) makes a local copy. Use it for one-off reuse.
- **Link** (`link=True`) is read-only, updates from the source and is what pipelines use. To edit a linked collection, add a library override: `ob.override_hierarchy_create(scene, view_layer, do_fully_editable=False)`. Only overridable properties (transforms, pose, and anything marked overridable) can change.
- Keep library paths relative (`//`). Check `bpy.data.libraries` for broken paths.

## Asset libraries
- Mark: `ob.asset_mark(); ob.asset_generate_preview()`. Metadata goes in `ob.asset_data` (`author`, `description`, `license`, `tags.new("wood")`, `catalog_id`).
- Catalogs live in `blender_assets.cats.txt` at the library root, one line per catalog: `UUID:Path/Sub:Simple Name`.
- Register a library with `prefs.filepaths.asset_libraries.new(name=..., directory=...)`. 5.2+: remote libraries via `use_remote_url` + `remote_url`. In 5.2 `active_asset_library` indices are offset by 2 ("All", "Essentials").
- Import method per library: `LINK`, `APPEND`, `APPEND_REUSE` (default; reuses already-appended data).

## Hygiene rules
- Purge orphans before shipping (`bpy.data.orphans_purge(do_recursive=True)`). Use fake users only on purpose.
- Image paths: relative (`file.make_paths_relative`), or pack for single-file delivery (`file.pack_all`).
- Never ship multi-user mesh data that has an unapplied per-object scale. Instances are fine, but bake scale before export.
- Hide helpers with `hide_render=True` **and** exclude them from export collections; viewport hiding alone isn't enough.
- One active scene per file for delivery. Extra scenes confuse exporters (`use_active_scene`).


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


----- carried file: scripts/scene_audit.py (sha256 a7baf10fb5a25acaf87d1024e5ec5fb89aee43b7ebff0f8598c4667cef64ae5b) -----
"""Audit scene hygiene: units, transforms, naming, collections, materials, images, orphans.

Optional safe fixes: purge orphans, apply rot/scale on single-user meshes, make paths relative.
Usage:
  blender -b f.blend -P scene_audit.py -- [--objects A B] [--fix purge scale paths] [--save out.blend]
  MCP: import scene_audit; print(scene_audit.run(fix=["purge"]))
"""
import os
import re
import sys

import bpy
from mathutils import Matrix, Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

DEFAULT_NAME = re.compile(r"^(Cube|Plane|Sphere|Cylinder|Cone|Torus|Suzanne|Circle|Icosphere|"
                          r"Mesh|Empty|Armature|Camera|Light|Material|Object|BezierCurve|Text)"
                          r"(\.\d{3})?$")
EPS = 1e-4


def _apply_rot_scale(ob):
    if ob.type != "MESH" or ob.data.users > 1:
        return False
    loc, rot, sca = ob.matrix_basis.decompose()
    ob.data.transform(Matrix.LocRotScale(None, rot, sca))
    ob.matrix_basis = Matrix.Translation(loc)
    for c in ob.children:  # keep children in place
        c.matrix_parent_inverse = Matrix.LocRotScale(None, rot, sca) @ c.matrix_parent_inverse
    return True


def run(objects=None, fix=None, **_):
    bx.object_mode()
    fix = set(fix or [])
    sc = bpy.context.scene
    us = sc.unit_settings
    obs = bx.objects(objects, types=None)
    issues = {k: [] for k in ("unapplied_scale", "negative_scale", "rotated", "default_names",
                              "duplicate_suffix", "in_scene_root", "no_material",
                              "empty_material_slots", "multi_user_mesh", "origin_far")}
    for ob in obs:
        if ob.type in {"MESH", "CURVE", "ARMATURE", "FONT", "SURFACE"}:
            s = ob.scale
            if any(abs(v - 1) > EPS for v in s):
                issues["unapplied_scale"].append(ob.name)
            if s.x * s.y * s.z < 0:
                issues["negative_scale"].append(ob.name)
            if ob.type == "MESH" and any(abs(v) > EPS for v in ob.rotation_euler):
                issues["rotated"].append(ob.name)
        if DEFAULT_NAME.match(ob.name):
            issues["default_names"].append(ob.name)
        elif re.search(r"\.\d{3}$", ob.name):
            issues["duplicate_suffix"].append(ob.name)
        if ob.name in sc.collection.objects and ob.type not in {"CAMERA", "LIGHT"}:
            issues["in_scene_root"].append(ob.name)
        if ob.type == "MESH":
            if not ob.material_slots:
                issues["no_material"].append(ob.name)
            elif any(s.material is None for s in ob.material_slots):
                issues["empty_material_slots"].append(ob.name)
            if ob.data.users > 1:
                issues["multi_user_mesh"].append(ob.name)
            if ob.data.vertices:
                # origin farther from the bbox centre than 2x the object's size -> pivot problems
                local_c = sum((Vector(c) for c in ob.bound_box), Vector()) / 8
                if local_c.length * max(ob.scale) > 2 * (max(ob.dimensions) or 1):
                    issues["origin_far"].append(ob.name)

    images = {"missing": [], "packed": 0, "absolute_paths": []}
    for im in bpy.data.images:
        if im.source != "FILE":
            continue
        if im.packed_file:
            images["packed"] += 1
            continue
        if not os.path.exists(bpy.path.abspath(im.filepath)):
            images["missing"].append(im.name)
        elif not im.filepath.startswith("//") and bpy.data.filepath:
            images["absolute_paths"].append(im.name)

    orphans = sum(1 for c in ("meshes", "materials", "images", "node_groups", "actions", "textures")
                  for d in getattr(bpy.data, c) if d.users == 0)
    done = []
    if "purge" in fix:
        n = bpy.data.orphans_purge(do_recursive=True)
        done.append(f"purged {n} orphan blocks")
    if "scale" in fix:
        applied = [ob.name for ob in obs if (ob.name in issues["unapplied_scale"] or
                   ob.name in issues["rotated"]) and _apply_rot_scale(ob)]
        bpy.context.view_layer.update()
        done.append(f"applied rot/scale on {len(applied)} meshes")
    if "paths" in fix and bpy.data.filepath:
        bpy.ops.file.make_paths_relative()
        done.append("paths made relative")

    issues = {k: v for k, v in issues.items() if v}
    return {
        "ok": True,
        "units": {"system": us.system, "scale_length": us.scale_length, "length": us.length_unit,
                  "warn": None if (us.system == "METRIC" and abs(us.scale_length - 1) < EPS)
                  else "non-default units: confirm target engine expects this"},
        "objects": len(obs),
        "issues": issues,
        "images": images,
        "orphans": orphans,
        "linked_libraries": [lib.filepath for lib in bpy.data.libraries],
        "fixed": done,
    }


if __name__ == "__main__":
    p = bx.add_common(bx.parser(__doc__))
    p.add_argument("--fix", nargs="*", choices=["purge", "scale", "paths"], default=[])
    bx.cli(run, p)


