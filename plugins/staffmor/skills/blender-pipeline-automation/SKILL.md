---
name: blender-pipeline-automation
description: "Automate Blender 5.3 at scale - headless CLI flags, batch convert/inventory/run-any-skill-script over folders of .blend/.fbx/.glb/.obj/.usd, sharding, bpy pip module, library linking, path management, render-farm and CI patterns. Use for batch jobs, format conversion, library maintenance and pipeline tooling. Use it to use Blender Pipeline Automation for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Pipeline Automation

Automate Blender 5.3 at scale - headless CLI flags, batch convert/inventory/run-any-skill-script over folders of .blend/.fbx/.glb/.obj/.usd, sharding, bpy pip module, library linking, path management, render-farm and CI patterns. Use for batch jobs, format conversion, library maintenance and pipeline tooling.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-pipeline-automation
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-pipeline-automation/SKILL.md
- SKILL.md sha256: 1b59d80395ebb270347c64f3e148f873a782c2ff68c64e2239720517c15e8abb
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

----- carried file: SKILL.md (sha256 1b59d80395ebb270347c64f3e148f873a782c2ff68c64e2239720517c15e8abb) -----
---
name: blender-pipeline-automation
description: Automate Blender 5.3 at scale - headless CLI flags, batch convert/inventory/run-any-skill-script over folders of .blend/.fbx/.glb/.obj/.usd, sharding, bpy pip module, library linking, path management, render-farm and CI patterns. Use for batch jobs, format conversion, library maintenance and pipeline tooling.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Pipeline Automation

The execution model is in `blender-core` (`run_in_blender.py` finds Blender and prints only the JSON results).

## Batch one-liners
```
blender -b -P scripts/batch_process.py -- --in "assets/**/*.fbx" --op convert --to glb --out export/
blender -b -P scripts/batch_process.py -- --in library/ --op report                      # inventory JSON lines
blender -b -P scripts/batch_process.py -- --in "src/*.blend" --op script \
    --script ../blender-asset-qa/scripts/qa_check.py --kwargs '{"profile":"game"}'       # QA a whole library
blender -b -P scripts/batch_process.py -- --in src/ --op script --script ../blender-game-optimization/scripts/make_lods.py \
    --kwargs '{"rename":true}' --save-to processed/                                      # LODs for every file
```
Each file is streamed as one JSON line with `ok`, timing and results. Failures don't stop the batch, and the summary lists them. **Parallel**: start N processes with `--shard 0/N` … `--shard N-1/N` (Blender uses one core for Python, so processes scale with CPU/GPU count).

## Headless CLI essentials
| Flag | Meaning |
|---|---|
| `-b` | background, no UI. Put it **first** |
| `file.blend` | open before running scripts. Order matters: args run left to right |
| `-P script.py` / `--python-expr "..."` | run Python |
| `--python-exit-code 1` | non-zero exit if the script raises (CI) |
| `--factory-startup` | ignore user prefs/add-ons (reproducible). Bundled add-ons still load |
| `--addons rigify,io_scene_fbx` | enable specific add-ons |
| `-E CYCLES -o //out/#### -F PNG -s 1 -e 10 -a` / `-f 5` | render (`blender-rendering`) |
| `--command extension build/validate/install-file` | extension tooling (`blender-addon-development`) |
| `-- --my args` | everything after `--` goes to the script (`sys.argv[sys.argv.index("--")+1:]`) |
| `--log "*"`, `--debug-python` | debugging. 5.0 changed the log format, so don't regex progress lines |
Environment variables: `BLENDER_USER_SCRIPTS`, `BLENDER_USER_EXTENSIONS`, `BLENDER_SYSTEM_PYTHON`. Use `OCIO` for custom color configs.

## bpy as a Python module
`pip install bpy==5.3.*` (or `5.2.*` for the LTS) (Python 3.13, matching the Blender release) gives `import bpy` in plain Python, which is handy for pytest/CI/web services. It has no UI and no GPU module by default, and it's large (~300 MB). Version-lock it with the Blender you target. The `bpy` wheel and the CLI behave the same for data API work.

## Library patterns
- **Append/link**: `bpy.data.libraries.load(path, link=...)` (see `blender-core/references/bpy-patterns.md`). 5.2: `data_from.libraries` exposes nested library paths when loading.
- **Write a subset**: `bpy.data.libraries.write(path, {datablocks}, fake_user=True, path_remap="RELATIVE_ALL")` builds asset/library files from a session.
- **Find files**: `bpy.data.file_path_foreach(...)` (5.2 flags: `EXPAND_TOKENS` for UDIMs, `EXPAND_SEQUENCES`, `EXPAND_CACHES`), and `bpy.utils.blend_paths(absolute=True)` lists every external path.
- **Remap/relocate**: `bpy.ops.file.find_missing_files(directory=...)`, `make_paths_relative`, `pack_all`. Libraries: `lib.filepath = new; lib.reload()`.
- **Iterate every ID**: `bpy.data.all_ids` (5.2; order isn't stable in 5.3, so sort by name if output must be deterministic), and `bpy.data.orphans_purge(do_recursive=True)` for cleanup.

## Robustness rules
- One task per process where possible. Long Blender sessions leak (images, undo). `batch_process.py` reuses the process but resets with `read_factory_settings(use_empty=True)` / `open_mainfile`.
- Never write into the source folder by default. Use separate `--out`/`--save-to`, and write with `copy=True`.
- Make scripts idempotent: re-running replaces their own outputs (named prefixes, `exist_ok`).
- Log JSON, not prose: one object per file/job, so agents and CI can parse it cheaply.
- Pin the Blender version (5.2 LTS, or 5.3) for a project. Record `bpy.app.version_string` + hash (`bpy.app.build_hash`) in the outputs.
- Paths: `bpy.path.abspath("//x")` is relative to the **opened** .blend. In headless batches use absolute paths, or set them after `open_mainfile`.
- GPU in containers: Cycles CUDA/OptiX needs the NVIDIA container runtime. Otherwise use CPU. EEVEE needs a GPU/EGL even headless.

## CI recipe (GitHub Actions)
Download the Linux tarball (`https://download.blender.org/release/Blender5.3/blender-5.3.0-linux-x64.tar.xz`), cache it, then `blender -b --factory-startup --python-exit-code 1 -P tests/run_all.py`. This repo's `.github/workflows/ci.yml` is a working example.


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


----- carried file: scripts/batch_process.py (sha256 baedf17711a939981f3796879e1f32be3203c197c41d9dc3fad8a104b82bfe8e) -----
"""Batch over many files in one Blender process: convert formats, inventory report, or run any
skill script's run(**kwargs) per file and save. Sharding for parallel processes.

Inputs: .blend .fbx .glb .gltf .obj .stl .ply .usd .usda .usdc .usdz .abc (folder, glob, or list)
Usage:
  blender -b -P batch_process.py -- --in "assets/**/*.fbx" --op convert --to glb --out export/
  blender -b -P batch_process.py -- --in assets/ --op report
  blender -b -P batch_process.py -- --in "src/*.blend" --op script --script skills/blender-asset-qa/scripts/qa_check.py
      --kwargs '{"profile":"game"}' [--save-to out/]
  parallel: run N processes with --shard 0/4, 1/4, 2/4, 3/4
  MCP (careful: replaces the open file): import batch_process; batch_process.run(inp="C:/assets", op="report")
Prints one JSON line per file (@@JSON@@ when run via run_in_blender.py) and a summary.
"""
import glob
import importlib.util
import json
import os
import sys
import time

import bpy

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

IMPORTERS = {
    ".fbx": lambda p: bpy.ops.import_scene.fbx(filepath=p),
    ".glb": lambda p: bpy.ops.import_scene.gltf(filepath=p),
    ".gltf": lambda p: bpy.ops.import_scene.gltf(filepath=p),
    ".obj": lambda p: bpy.ops.wm.obj_import(filepath=p),
    ".stl": lambda p: bpy.ops.wm.stl_import(filepath=p),
    ".ply": lambda p: bpy.ops.wm.ply_import(filepath=p),
    ".abc": lambda p: bpy.ops.wm.alembic_import(filepath=p),
    **{e: (lambda p: bpy.ops.wm.usd_import(filepath=p)) for e in (".usd", ".usda", ".usdc", ".usdz")},
}
EXPORTERS = {
    "glb": lambda p, kw: bpy.ops.export_scene.gltf(filepath=p, export_format="GLB", **kw),
    "fbx": lambda p, kw: bpy.ops.export_scene.fbx(filepath=p, **({"add_leaf_bones": False} | kw)),
    "obj": lambda p, kw: bpy.ops.wm.obj_export(filepath=p, **kw),
    "stl": lambda p, kw: bpy.ops.wm.stl_export(filepath=p, **kw),
    "usd": lambda p, kw: bpy.ops.wm.usd_export(filepath=p, **kw),
    "usdz": lambda p, kw: bpy.ops.wm.usd_export(filepath=p, **kw),
    "blend": lambda p, kw: bpy.ops.wm.save_as_mainfile(filepath=p, copy=True),
}


def gather(inp):
    items = inp if isinstance(inp, (list, tuple)) else [inp]
    files = []
    for it in items:
        it = bpy.path.abspath(it)
        if os.path.isdir(it):
            files += [os.path.join(r, f) for r, _, fs in os.walk(it) for f in fs]
        else:
            files += glob.glob(it, recursive=True)
    exts = set(IMPORTERS) | {".blend"}
    return sorted({f for f in files if os.path.splitext(f)[1].lower() in exts})


def load(path):
    ext = os.path.splitext(path)[1].lower()
    if ext == ".blend":
        bpy.ops.wm.open_mainfile(filepath=path, load_ui=False)
    else:
        bpy.ops.wm.read_factory_settings(use_empty=True)
        IMPORTERS[ext](path)


def inventory():
    dg = bpy.context.evaluated_depsgraph_get()
    tris, mats, dims = 0, set(), None
    for ob in bpy.context.scene.objects:
        if ob.type == "MESH":
            eo = ob.evaluated_get(dg)
            me = eo.to_mesh()
            me.calc_loop_triangles()
            tris += len(me.loop_triangles)
            eo.to_mesh_clear()
            mats |= {s.material.name for s in ob.material_slots if s.material}
    missing = [i.name for i in bpy.data.images if i.source == "FILE" and not i.packed_file
               and not os.path.exists(bpy.path.abspath(i.filepath))]
    kinds = {}
    for ob in bpy.context.scene.objects:
        kinds[ob.type] = kinds.get(ob.type, 0) + 1
    return {"objects": kinds, "tris": tris, "materials": len(mats), "images": len(bpy.data.images),
            "missing_images": missing[:10], "actions": len(bpy.data.actions)}


def _module(path):
    sys.path.insert(0, os.path.dirname(os.path.abspath(path)))
    spec = importlib.util.spec_from_file_location("batch_target", path)
    mod = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    return mod


def run(inp=None, op="report", to="glb", out="", script=None, kwargs=None, save_to=None, shard=None,
        set=None, stream=False, **_):  # noqa: A002
    files = gather(inp)
    if shard:
        i, n = (int(x) for x in shard.split("/"))
        files = files[i::n]
    out_dir = os.path.abspath(bpy.path.abspath(out)) if out else None
    if out_dir:
        os.makedirs(out_dir, exist_ok=True)
    kw = json.loads(kwargs) if isinstance(kwargs, str) else (kwargs or {})
    exp_kw = dict(x.split("=", 1) for x in set or [])
    exp_kw = {k: {"true": True, "false": False}.get(v.lower(), v) for k, v in exp_kw.items()}
    mod = _module(script) if op == "script" else None
    results, t0 = [], time.time()
    for f in files:
        rec = {"file": f}
        t = time.time()
        try:
            load(f)
            if op == "report":
                rec.update(inventory())
            elif op == "convert":
                name = os.path.splitext(os.path.basename(f))[0] + "." + ("usdz" if to == "usdz" else to)
                dst = os.path.join(out_dir or os.path.dirname(f), name)
                res = EXPORTERS[to](dst, exp_kw)
                rec.update(out=dst, ok=res == {"FINISHED"} and os.path.exists(dst))
            elif op == "script":
                rec["result"] = mod.run(**kw)
                if save_to:
                    os.makedirs(bpy.path.abspath(save_to), exist_ok=True)
                    dst = os.path.join(bpy.path.abspath(save_to), os.path.splitext(os.path.basename(f))[0] + ".blend")
                    bpy.ops.wm.save_as_mainfile(filepath=dst, copy=True)
                    rec["saved"] = dst
            rec.setdefault("ok", True)
        except Exception as e:
            rec.update(ok=False, error=f"{type(e).__name__}: {e}")
        rec["sec"] = round(time.time() - t, 2)
        results.append(rec)
        if stream:  # CLI: one JSON line per file as it finishes
            bx.emit(rec)
    return {"ok": all(r.get("ok") for r in results), "op": op, "files": len(files),
            "failed": [r["file"] for r in results if not r.get("ok")], "sec": round(time.time() - t0, 1),
            "results": "streamed" if stream else results}


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--in", dest="inp", nargs="+", required=True)
    p.add_argument("--op", default="report", choices=["report", "convert", "script"])
    p.add_argument("--to", default="glb", choices=list(EXPORTERS))
    p.add_argument("--out", default="")
    p.add_argument("--script", default=None)
    p.add_argument("--kwargs", default=None, help="JSON dict passed to the script's run()")
    p.add_argument("--save-to", default=None)
    p.add_argument("--shard", default=None, help="i/n")
    p.add_argument("--set", nargs="*", default=None, help="exporter kwargs key=value")
    p.set_defaults(stream=True)
    bx.cli(run, p)


