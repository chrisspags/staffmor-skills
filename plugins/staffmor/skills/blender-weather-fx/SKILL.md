---
name: blender-weather-fx
description: "Weather effects in Blender 5.3 - looping Geometry Nodes rain, snow, dust, ash and embers with ground hits and splashes, wet surfaces, puddles with animated ripples, wall streaks, snow cover (shader + real snow geometry), storm lightning with multi-stroke flashes and bolts, engine-ready weather masks. Use for rain, storm, snow, wet street, puddle, dust or ember scenes. Use it to use Blender Weather Fx for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Weather Fx

Weather effects in Blender 5.3 - looping Geometry Nodes rain, snow, dust, ash and embers with ground hits and splashes, wet surfaces, puddles with animated ripples, wall streaks, snow cover (shader + real snow geometry), storm lightning with multi-stroke flashes and bolts, engine-ready weather masks. Use for rain, storm, snow, wet street, puddle, dust or ember scenes.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-weather-fx
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-weather-fx/SKILL.md
- SKILL.md sha256: 7fa1633e5cfa5f183a6d5a451f9b021a305c53e5d14071708a503ecdac687dc7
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

----- carried file: SKILL.md (sha256 7fa1633e5cfa5f183a6d5a451f9b021a305c53e5d14071708a503ecdac687dc7) -----
---
name: blender-weather-fx
description: Weather effects in Blender 5.3 - looping Geometry Nodes rain, snow, dust, ash and embers with ground hits and splashes, wet surfaces, puddles with animated ripples, wall streaks, snow cover (shader + real snow geometry), storm lightning with multi-stroke flashes and bolts, engine-ready weather masks. Use for rain, storm, snow, wet street, puddle, dust or ember scenes.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Weather FX

The execution model is in `blender-core`. Sky, sun/moon, fog and mood come from `blender-time-of-day`, so run `scene_mood.py` first, then add weather. Rendering settings are in `blender-rendering`.

## One call each
```
scripts/precipitation.py -- --type rain --intensity heavy --ground Street Roofs --wind 2 0
scripts/surface_weather.py -- --objects Street Car Walls --wetness 0.7 --puddles 0.4 --ripples 1 --streaks 0.5
scripts/lightning.py -- --flashes 2 --strokes 3
scripts/precipitation.py -- --type snow --intensity moderate --ground Terrain
scripts/surface_weather.py -- --objects Terrain Roofs --snow 0.8 --snow-depth 0.06
scripts/surface_weather.py -- --objects Street Car Walls --remove     # exact restore
```
A rainy night: `scene_mood.py --time night --fog-visibility 250` → rain → wetness + puddles → lightning. Rain and puddles at night are what sell a wet scene: wet surfaces reflect every practical light.

## precipitation.py (rain, snow, dust, ash, embers)
- Builds a GN modifier on `ENV_Weather_<Type>`. Its box covers what the camera sees across the frame range: world-fixed, so moving cameras don't drag the rain. With no camera, it covers a 18 m box. The floor is the lowest top of `--ground`.
- **Seamless loop with no simulation**: each particle lives N whole times per loop (`Lives`), so the last frame + 1 equals the first frame exactly. It renders any frame on its own and works headless.
- **Real speeds**: rain 7 m/s (9 at heavy/storm), snow 1, ash 0.6, dust 0.15, embers rise at 1.5, combined with `--wind X Y` (m/s).
- **Ground**: a raycast against the `--ground` objects stops particles at the first hit (roofs, awnings, streets). Rain spawns splash crowns lasting 80 ms at each hit, aligned to the surface normal.
- **Streaks, not motion blur**: rain is a 3-sided streak of length = speed × ½ frame (a 180° shutter), aligned to the travel direction. Motion blur off is cheaper and looks the same.
- Particles closer than 1.5 m to the camera are hidden (`Near Clear`), because huge blobs ruin shots. The viewport shows 10% (`Viewport Fraction`), renders show 100%.
- Density per intensity (particles/m³): rain 5/15/40/80, snow 10/30/80/160. Override with `--density`. The count is capped by `--max-count` (400k), and the result warns when it caps.
- All values remain modifier inputs (Count, Speed, Wind, Lives, Particle Size, Streak Length, Sway, Ground, Splash...), so tweak them there instead of re-running.

## surface_weather.py (wet, puddles, ripples, streaks, snow)
- Puts one `ENV_Weather` shader group in front of each Principled BSDF and records the originals on the material. `--remove` restores links and values exactly.
- **Wet** (Lagarde model): porous albedo darkens (up to 55% × `--porosity`), roughness drops, and a water film is added as **Coat**. Use porosity 0.6–0.9 for asphalt, concrete, wood and fabric, and 0.1–0.2 for metal, glass and plastic.
- **Puddles**: domain-warped world-space noise on up-facing faces. Coverage ≈ `--puddles`, feature size `--scale` (m, default 3). Inside a puddle: full coat, mirror coat roughness 0.02, and a flattened base normal, because water fills the cracks.
- **Ripples**: expanding rings, one per ~17 cm cell, driven by a `frame` driver (a simple expression, so it works without auto-run scripts). They only show inside puddles.
- **Streaks**: vertical noise on walls adds coat runs.
- **Snow**: up-facing coverage with a noisy edge, albedo 0.9, roughness 0.6 and a fine bump. `--snow-depth` adds real thickness with the `ENV_SnowCover` GN modifier: up-facing faces are subdivided and extruded upward by a noise height that is never zero, so there's no z-fighting. It uses the `ENV_M_Snow` material with subsurface.
- `--vertex-mask` writes the `ENV_Weather` color attribute (R puddles, G snow, B walls) for engine shaders.

## lightning.py
- A strike is 3 return strokes ~50 ms apart (at least 2 frames apart, so the flicker reads at 24 fps), each a peak followed by a 2-frame decay. `--strokes`, `--flashes` or `--frames` set the timing. The flash is a cool `ENV_Storm_Flash` sun (12° soft) keyed against the scene's key light (×2.5).
- `ENV_Storm_Bolt` is a branching emissive curve (midpoint displacement plus 4 branches), keyed with the flash. By default it is 300 m away, in frame and off-center. The world background strength flashes too (`--no-sky` to skip).
- Keys use LINEAR interpolation (flashes must snap, not ease).

## Rules
- **Rain is visible only when backlit or side-lit** against a darker background: put a practical or bright sky behind it. Front-lit rain disappears.
- Combine layers: fog (atmosphere) + rain streaks (mid) + splashes/ripples (ground) + wet reflections. Any one alone looks fake.
- Real scale is mandatory: speeds, densities and puddle sizes are in meters (`blender-scene-setup`).
- Check with a render at the final resolution. Rain density and streak visibility don't show in the viewport (10% count, no fog).
- Run `blender-asset-qa` on the snow geometry if the asset will be exported.

## Games and real-time
Weather is an engine system (Unreal Niagara, Unity VFX Graph, Roblox ParticleEmitter). From Blender, export the **masks**: the vertex color attribute (`--vertex-mask`) or baked textures (`blender-texture-baking` self-bake of the wet material), plus snow cover meshes. Details are in [references/realtime-engines.md](references/realtime-engines.md). Physical values and the look library are in [references/weather-values.md](references/weather-values.md).

## Gotchas
- GN particles are instances, so `object.data` stays empty. Read results through the evaluated depsgraph (`depsgraph.object_instances`).
- Background (`-b`) evaluation counts as the viewport for the `Is Viewport` node, so a headless test sees 10% of the count. Renders get 100%.
- Ground objects are linked into the `ENV_Weather_<Type>_Ground` collection (linked, not moved).
- `surface_weather` changes shared materials: every object using that material gets wet. Duplicate materials first to limit it.
- Coat appears in both engines. EEVEE needs raytracing on (`eevee.use_raytracing`) for good puddle reflections.


----- carried file: references/realtime-engines.md (sha256 c7584f496ba56c115ab809034cbabee41afa008236553c9436f814c7341d78ec) -----
# Weather for games and real-time

In engines, weather is a runtime system: particles, post-processing and material parameters. Blender's job is to deliver **meshes and masks** that the engine shaders read. Never export rain or snow instances as geometry.

## What to export from Blender
| Asset | How |
|---|---|
| Wetness/puddle/snow mask per vertex | `surface_weather.py --vertex-mask` → color attribute `ENV_Weather` (R puddles, G snow, B walls). Make it the active color attribute (`mesh.color_attributes.active_color_name = "ENV_Weather"`) |
| Mask textures | bake the wet material with `blender-texture-baking` (self-bake: basecolor/roughness), or bake the mask into a channel of a packed texture |
| Snow cover mesh | apply `ENV_SnowCover` (or export it as a separate LOD-able mesh), then `blender-asset-qa` + `blender-game-optimization` |
| Puddle decals | planes with a water material, slightly above the ground (≥ 2 mm, never coplanar: z-fighting) |
| Rain splash / ripple flipbooks | render a top-down ripple with `surface_weather` on a plane (orthographic camera), then pack the frames into an atlas |

Exporter flags (5.2): glTF `export_vertex_color="ACTIVE"` (or `"NAME"` + `export_vertex_color_name="ENV_Weather"`); FBX `colors_type="LINEAR"` for masks (sRGB would gamma-shift the values) with `prioritize_active_color=True`.

## Engine side (what reads the masks)
- **Unreal**: a wetness material function (darken albedo, lower roughness, puddle normal flatten), driven by a Material Parameter Collection `Wetness` × vertex color R. Rain = Niagara GPU sprites with depth-buffer collision, plus ripple decals.
- **Unity (URP/HDRP)**: a Shader Graph wet layer using vertex color, or HDRP decals for puddles. Rain = VFX Graph (GPU) with depth collision. Snow = a vertex color G blend to a snow layer.
- **Godot 4**: a ShaderMaterial reading `COLOR`, with GPUParticles3D + a particle collision heightfield.
- **Roblox**: no custom shaders. Use MaterialVariant / SurfaceAppearance swaps for wet and snowy versions, ParticleEmitter (`Speed`, `Acceleration`, `Drag`) for rain and snow, and Atmosphere (`Density`, `Haze`, `Glare`) for fog. Keep particle `Rate` low on mobile.

## Budgets
- Rain on mobile: around a few hundred camera-attached sprites. PC/console: thousands of GPU particles. Never use per-drop geometry.
- Masks: vertex colors cost nothing extra if the mesh already has colors. A mask texture shares an existing packed channel (for example the A of ORM).
- Fog: engine height fog (Unreal Exponential Height Fog, Unity Fog, Roblox Atmosphere). Match its density to `scene_mood` visibility: extinction ≈ 3.912 / visibility (m).


----- carried file: references/weather-values.md (sha256 c8be7c985f3d28833b075e71257dd5130d8487ce0b63716a9f237f76592295c3) -----
# Weather values and look library

## Rain
| Quantity | Value |
|---|---|
| Terminal velocity by drop diameter | 0.5 mm ≈ 2 m/s · 1 mm ≈ 4 · 2 mm ≈ 6.5 · 5 mm ≈ 9 m/s (Gunn & Kinzer) |
| Rain rate classes | light < 2.5 mm/h · moderate 2.5–7.6 · heavy > 7.6 (AMS) |
| On camera | a streak = speed × exposure time: 7 m/s × 1/48 s ≈ 15 cm at 24 fps with a 180° shutter |
| Splash | crown 2–4 cm, lives ~50–100 ms; secondary droplets bounce 5–10 cm |
| Water | IOR 1.33, roughness 0–0.05 still, 0.05–0.15 rippled |
- Visible density is far lower than physical density (thousands of tiny drops per m³). `precipitation.py` uses 5–80/m³ of *visible* streaks; storms read better with fog and wind than with more particles.
- Wind tilts the rain: 2–5 m/s for a slant, 10+ for a storm. Gusts: keyframe the modifier's `Wind` input.
- Rain is lit by what's behind it. Rim and backlight it (street lamps, headlights, a bright sky). Against a bright sky it reads dark; against a dark background it reads bright.

## Wet surfaces (after Lagarde, "Water drop" series)
- Porous materials (asphalt, concrete, brick, wood, fabric) darken by 20–50% as water fills the pores. Non-porous ones (metal, glass, plastic, car paint) don't darken, they only gain a water film.
- Wet roughness drops sharply. Puddles are mirrors (water film ≈ 0.02) and hide the underlying normal detail (`surface_weather.py` flattens the base normal under puddles).
- Puddles collect in low, flat areas: up-facing faces and cavities. To place them yourself, paint a vertex color or mask and feed it to the group's `Puddles` input.
- Drying edges: a thin darker rim around puddles (the wet halo) sells it. Widen the mask edge if needed.

## Snow
| Quantity | Value |
|---|---|
| Fall speed | flakes 0.5–1.5 m/s, graupel 1–3 m/s |
| Flake size | 2–10 mm (big wet flakes up to 2–5 cm in calm air) |
| Albedo | fresh 0.8–0.9 · old/settled 0.6–0.8 · melting/dirty 0.4–0.6 |
| Look | strong subsurface (blue-shifted radius), roughness 0.5–0.7, sparkle = tiny glossy flakes |
- Snow settles on surfaces facing up, thins at edges, and is absent under overhangs. The shader handles facing; occlusion needs a painted mask or a raycast/AO bake.
- Real thickness (`--snow-depth`) matters on roofs, ledges and the ground. Thin dustings stay shader-only.

## Dust, ash, embers
- Dust: tiny (0.5–1 mm), slow, floating (sway). Visible only in beams of light, so pair it with fog + god rays.
- Ash: flat flakes, slow tumbling fall, dark grey; post-fire or volcanic mood.
- Embers: emissive orange (strength 10–50), rising and swaying, short-lived. Pair with bloom (`scene_mood.py` grade) and a warm point light near the fire.

## Lightning
- A flash is 3–4 return strokes ~40–60 ms apart, 0.2–0.5 s total; the bolt channel shows a bright core with glow.
- Cloud-to-ground bolts start at the cloud base (1–3 km up). Branches fork downward.
- The flash lights the scene from the strike direction with cool white light (≈ 8000 K), stronger than the moon.
- Use 1–3 flashes per shot. Constant flashing reads as a strobe, not a storm.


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


----- carried file: scripts/lightning.py (sha256 68177d83b754e8140ea8807962c8d3c984667c32332ed6a258c15d271750854e) -----
"""Storm lightning: keyed multi-stroke flashes (a real strike is 3-4 return strokes ~40-60 ms apart),
a cloud-lit flash light, an optional branching emissive bolt and a sky flash on the world.

Everything is ENV_Storm_*; re-running replaces it. Times are in frames of the current scene fps.
Usage:
  blender -b f.blend -P lightning.py -- [--flashes 2] [--frames 30 80] [--strokes 3]
      [--at X Y] [--distance 300] [--height 450] [--strength 1.0] [--no-bolt] [--no-sky]
      [--seed 0] [--save out.blend]
  MCP: import lightning; print(lightning.run(flashes=2, strength=1.5))
"""
import math
import os
import random
import sys

import bpy
from mathutils import Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

PREFIX = "ENV_Storm_"


def _clear():
    for o in [o for o in bpy.data.objects if o.name.startswith(PREFIX)]:
        data = o.data
        bpy.data.objects.remove(o)
        for coll in (bpy.data.lights, bpy.data.curves):
            if data is not None and data.name in coll and coll[data.name].users == 0:
                coll.remove(coll[data.name])
                break
    m = bpy.data.materials.get(PREFIX + "Bolt")
    if m:
        bpy.data.materials.remove(m)


def _bolt_points(rng, top, bottom, depth=7, jag=0.12):
    """Midpoint displacement between top and bottom; returns a list of Vectors."""
    pts = [top, bottom]
    for lvl in range(depth):
        out = [pts[0]]
        for a, b in zip(pts, pts[1:]):
            seg = (b - a).length
            mid = (a + b) / 2 + Vector((rng.gauss(0, 1), rng.gauss(0, 1), rng.gauss(0, 0.3))) * seg * jag
            out += [mid, b]
        pts = out
    return pts


def _curve(name, polylines, radii, mat, col):
    cu = bpy.data.curves.new(name, "CURVE")
    cu.dimensions = "3D"
    cu.bevel_depth, cu.bevel_resolution = 1.0, 0
    for pts, r in zip(polylines, radii):
        sp = cu.splines.new("POLY")
        sp.points.add(len(pts) - 1)
        for i, p in enumerate(pts):
            taper = 1.0 - 0.6 * i / max(len(pts) - 1, 1)
            sp.points[i].co = (*p, 1.0)
            sp.points[i].radius = r * taper
    cu.materials.append(mat)
    ob = bpy.data.objects.new(name, cu)
    ob.visible_shadow = False
    col.objects.link(ob)
    return ob


def _envelope(rng, starts, strokes, fps):
    """{frame: intensity 0..1}. Each stroke: peak, 20% next frame, gone after ~3 frames."""
    env = {}
    gap = max(2, round(0.05 * fps))  # ~50 ms between strokes; >= 2 frames so the flicker reads
    for s in starts:
        t = s
        for k in range(strokes):
            peak = 1.0 if k == 0 else rng.uniform(0.5, 0.9)
            for dt, v in ((0, peak), (1, peak * 0.2), (2, peak * 0.05)):
                env[t + dt] = max(env.get(t + dt, 0.0), v)
            t += gap + rng.randint(0, gap)
        env.setdefault(s - 1, 0.0)
        env.setdefault(t + 2, 0.0)
    return dict(sorted(env.items()))


def run(flashes=2, frames=None, strokes=3, at=None, distance=300.0, height=450.0, strength=1.0,
        bolt=True, sky=True, seed=0, **_):
    bx.object_mode()
    rng = random.Random(seed)
    sc = bpy.context.scene
    fps = sc.render.fps / sc.render.fps_base
    if frames:
        starts = [int(f) for f in frames]
    else:
        span = max(sc.frame_end - sc.frame_start - 12, 1)
        starts = sorted(sc.frame_start + 4 + int(span * (i + rng.uniform(0.2, 0.8)) / flashes) for i in range(flashes))
    env = _envelope(rng, starts, strokes, fps)
    _clear()
    col = bpy.data.collections.get("ENV_Weather") or bpy.data.collections.new("ENV_Weather")
    if col.name not in sc.collection.children:
        sc.collection.children.link(col)
    cam = sc.camera
    if at:
        strike = Vector((at[0], at[1], 0.0))
    elif cam:  # in view, far behind the subject, slightly off-center
        fwd = cam.matrix_world.to_quaternion() @ Vector((0, 0, -1))
        side = cam.matrix_world.to_quaternion() @ Vector((1, 0, 0))
        fwd.z = side.z = 0
        strike = cam.matrix_world.translation + fwd.normalized() * distance + side.normalized() * distance * 0.25
        strike.z = 0.0
    else:
        strike = Vector((0, distance, 0))
    # flash light: diffuse cloud light from the strike direction
    key = next((o for o in bpy.data.objects if o.name in ("ENV_Mood_Sun", "ENV_Mood_Moon")), None)
    base = max(key.data.energy * 2.5 if key else 2.0, 1.0) * strength
    ld = bpy.data.lights.new(PREFIX + "Flash", "SUN")
    ld.color, ld.angle = (0.78, 0.84, 1.0), math.radians(12)
    lo = bpy.data.objects.new(PREFIX + "Flash", ld)
    to_strike = (strike + Vector((0, 0, height * 0.6))).normalized()
    lo.rotation_euler = (-to_strike).to_track_quat("-Z", "Y").to_euler()
    col.objects.link(lo)
    prefs = bpy.context.preferences.edit
    keep = prefs.keyframe_new_interpolation_type
    prefs.keyframe_new_interpolation_type = "LINEAR"
    try:
        for f, v in env.items():
            ld.energy = base * v
            ld.keyframe_insert("energy", frame=f)
        res = {"ok": True, "flash_frames": starts, "keys": len(env), "light": lo.name,
               "peak_strength": round(base, 3), "strike": bx.r(list(strike), 1)}
        if bolt:
            mat = bpy.data.materials.new(PREFIX + "Bolt")
            nt = mat.node_tree
            nt.nodes.clear()
            em = nt.nodes.new("ShaderNodeEmission")
            em.inputs["Color"].default_value = (0.8, 0.86, 1.0, 1)
            out = nt.nodes.new("ShaderNodeOutputMaterial")
            nt.links.new(em.outputs[0], out.inputs["Surface"])
            top = strike + Vector((rng.uniform(-0.2, 0.2) * height, rng.uniform(-0.2, 0.2) * height, height))
            main = _bolt_points(rng, top, strike)
            lines, radii = [main], [height * 0.0012]
            for _b in range(4):
                i = rng.randint(len(main) // 8, len(main) // 2)
                a = main[i]
                end = a + Vector((rng.uniform(-1, 1) * height * 0.25, rng.uniform(-1, 1) * height * 0.25,
                                  -rng.uniform(0.15, 0.4) * height))
                lines.append(_bolt_points(rng, a, end, depth=5))
                radii.append(radii[0] * 0.45)
            bo = _curve(PREFIX + "Bolt", lines, radii, mat, col)
            strength_sock = em.inputs["Strength"]
            for f, v in env.items():
                strength_sock.default_value = 400.0 * v * strength
                strength_sock.keyframe_insert("default_value", frame=f)
            res["bolt"] = bo.name
        w = sc.world
        if sky and w and w.node_tree:
            bg = bx.node(w.node_tree, "BACKGROUND")
            if bg is not None and not bg.inputs["Strength"].is_linked:
                s0 = bg.inputs["Strength"].default_value
                for f, v in env.items():
                    bg.inputs["Strength"].default_value = s0 * (1 + 3 * v * strength)
                    bg.inputs["Strength"].keyframe_insert("default_value", frame=f)
                bg.inputs["Strength"].default_value = s0
                res["sky_flash"] = w.name
    finally:
        prefs.keyframe_new_interpolation_type = keep
    return res


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--flashes", type=int, default=2)
    p.add_argument("--frames", type=int, nargs="*", default=None)
    p.add_argument("--strokes", type=int, default=3)
    p.add_argument("--at", type=float, nargs=2, default=None)
    p.add_argument("--distance", type=float, default=300.0)
    p.add_argument("--height", type=float, default=450.0)
    p.add_argument("--strength", type=float, default=1.0)
    p.add_argument("--no-bolt", dest="bolt", action="store_false")
    p.add_argument("--no-sky", dest="sky", action="store_false")
    p.add_argument("--seed", type=int, default=0)
    p.add_argument("--save", default=None)
    bx.cli(run, p)


----- carried file: scripts/precipitation.py (sha256 063fde91806f683b01172a1478c946a6bf8fd7b7f451f76111017766873f047b) -----
"""Rain, snow, dust, ash or embers as a seamlessly looping Geometry Nodes system (no simulation:
deterministic, headless-safe, any frame renders on its own).

Particles live in a world-fixed box that covers what the camera sees (sampled over the frame
range), fall at real speeds along the wind, stop on --ground objects (raycast) and, for rain,
spawn splash crowns at the impact point. All values stay editable on the ENV_Weather_<type>
object's modifier.
Usage:
  blender -b f.blend -P precipitation.py -- --type rain|snow|dust|ash|embers
      [--intensity light|moderate|heavy|storm] [--density N_per_m3] [--wind X Y]
      [--ground Street Roof ...] [--distance 18] [--loop-frames 96] [--seed 0] [--no-splash]
      [--max-count 400000] [--save out.blend]
  MCP: import precipitation; print(precipitation.run(type="rain", intensity="heavy", ground=["Street"]))
"""
import math
import os
import sys

import bpy
from mathutils import Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

PREFIX = "ENV_Weather_"
# per type: fall speed m/s (terminal velocity), particle size m, sway m, gravity sign,
# target lifetime s, visible density per m3 by intensity (light, moderate, heavy, storm)
TYPES = {
    "rain": dict(speed=7.0, size=0.0012, sway=0.0, sign=-1, life=1.0, density=(5, 15, 40, 80)),
    "snow": dict(speed=1.0, size=0.006, sway=0.25, sign=-1, life=4.0, density=(10, 30, 80, 160)),
    "dust": dict(speed=0.15, size=0.0008, sway=0.6, sign=-1, life=6.0, density=(10, 30, 80, 150)),
    "ash": dict(speed=0.6, size=0.004, sway=0.4, sign=-1, life=4.0, density=(5, 15, 40, 80)),
    "embers": dict(speed=1.5, size=0.004, sway=0.5, sign=1, life=3.0, density=(1, 3, 8, 15)),
}
INTENSITY = {"light": 0, "moderate": 1, "heavy": 2, "storm": 3}


class _T:
    """Minimal node-graph helper: n(type, inputs..., **props) -> node; sockets by enabled name."""

    def __init__(self, nt):
        self.nt = nt

    @staticmethod
    def sock(coll, key):
        if isinstance(key, int):
            return [s for s in coll if s.enabled][key]
        s = next((s for s in coll if s.enabled and (s.name == key or s.identifier == key)), None)
        if s is None:
            raise KeyError(f"{key} not in {[s.name for s in coll if s.enabled]}")
        return s

    def n(self, type_, ins=None, **props):
        node = self.nt.nodes.new(type_)
        for k, v in props.items():
            setattr(node, k, v)
        for k, v in (ins or {}).items():
            s = self.sock(node.inputs, k)
            if isinstance(v, bpy.types.NodeSocket):
                self.nt.links.new(v, s)
            else:
                s.default_value = v
        return node

    def out(self, node, key=0):
        return self.sock(node.outputs, key)

    def math(self, op, a, b=0.0, c=None):
        ins = {0: a, 1: b} if c is None else {0: a, 1: b, 2: c}
        node = self.nt.nodes.new("ShaderNodeMath")
        node.operation = op
        for i, v in ins.items():
            s = node.inputs[i]
            if isinstance(v, bpy.types.NodeSocket):
                self.nt.links.new(v, s)
            else:
                s.default_value = v
        return node.outputs[0]

    def vmath(self, op, a, b=None, scale=None):
        node = self.nt.nodes.new("ShaderNodeVectorMath")
        node.operation = op
        for s, v in ((node.inputs[0], a), (node.inputs[1], b), (node.inputs[3], scale)):
            if v is None:
                continue
            if isinstance(v, bpy.types.NodeSocket):
                self.nt.links.new(v, s)
            else:
                s.default_value = v
        return node.outputs["Value" if op in ("LENGTH", "DOT_PRODUCT", "DISTANCE") else "Vector"]


def _iface(nt, name, kind, default=None, io="INPUT", **kw):
    s = nt.interface.new_socket(name, in_out=io, socket_type=f"NodeSocket{kind}")
    if default is not None:
        s.default_value = default
    for k, v in kw.items():
        setattr(s, k, v)
    return s


def build_tree(name, kind):
    nt = bpy.data.node_groups.get(name) or bpy.data.node_groups.new(name, "GeometryNodeTree")
    nt.nodes.clear()
    nt.interface.clear()
    nt.is_modifier = True
    _iface(nt, "Geometry", "Geometry")
    for nm, k, d, extra in (
            ("Count", "Int", 10000, {"min_value": 0}), ("Size", "Vector", (20, 20, 10), {}),
            ("Speed", "Float", 7.0, {"min_value": 0.001}), ("Wind", "Vector", (0, 0, 0), {}),
            ("Gravity Sign", "Float", -1.0, {}), ("Lives", "Int", 2, {"min_value": 1, "max_value": 64}),
            ("Loop Frames", "Int", 96, {"min_value": 1}), ("Start Frame", "Int", 1, {}),
            ("FPS", "Float", 24.0, {}), ("Particle Size", "Float", 0.001, {}),
            ("Streak Length", "Float", 0.15, {}), ("Sway", "Float", 0.0, {}), ("Seed", "Int", 0, {}),
            ("Ground", "Collection", None, {}), ("Splash", "Bool", True, {}),
            ("Splash Time", "Float", 0.08, {}), ("Material", "Material", None, {}),
            ("Camera", "Object", None, {}), ("Near Clear", "Float", 1.5, {}),
            ("Viewport Fraction", "Float", 0.1, {"min_value": 0.0, "max_value": 1.0})):
        _iface(nt, nm, k, d, **extra)
    _iface(nt, "Geometry", "Geometry", io="OUTPUT")
    t = _T(nt)
    gi = t.n("NodeGroupInput")
    go = t.n("NodeGroupOutput")
    I = lambda k: t.out(gi, k)  # noqa: E731
    idx = t.out(t.n("GeometryNodeInputIndex"))
    two_pi = 2 * math.pi

    # Lifetime loop: each particle lives `Lives` times per loop. Life k of a loop always reuses the
    # same random start, so frame Start+Loop == frame Start exactly, at the true speed.
    tm = t.n("GeometryNodeInputSceneTime")
    loop_t = t.math("DIVIDE", t.math("SUBTRACT", t.out(tm, "Frame"), I("Start Frame")), I("Loop Frames"))
    phase0 = t.out(t.n("FunctionNodeRandomValue", {"Min": 0.0, "Max": 1.0, "ID": idx, "Seed": I("Seed")},
                       data_type="FLOAT"))
    tl = t.math("MULTIPLY_ADD", loop_t, I("Lives"), phase0)
    life = t.math("FLOORED_MODULO", t.math("FLOOR", tl), I("Lives"))
    f = t.math("FRACT", tl)
    lid = t.math("MULTIPLY_ADD", idx, 64.0, life)  # per-life random stream

    def rnd(off, lo=0.0, hi=1.0):
        seed = t.math("ADD", I("Seed"), float(off))
        return t.out(t.n("FunctionNodeRandomValue", {"Min": lo, "Max": hi, "ID": lid, "Seed": seed},
                         data_type="FLOAT"))

    size = t.n("ShaderNodeSeparateXYZ", {0: I("Size")})
    sx, sy, sz = t.out(size, "X"), t.out(size, "Y"), t.out(size, "Z")
    sign = I("Gravity Sign")
    # direction of travel: wind/speed horizontally, gravity sign vertically
    wdir = t.vmath("SCALE", I("Wind"), scale=t.math("DIVIDE", 1.0, I("Speed")))
    direc = t.vmath("NORMALIZE", t.vmath("ADD", wdir, t.out(t.n("ShaderNodeCombineXYZ", {"Z": sign}))))
    speed = t.vmath("LENGTH", t.vmath("ADD", I("Wind"), t.out(t.n("ShaderNodeCombineXYZ", {"Z": I("Speed")}))))
    life_s = t.math("DIVIDE", t.math("DIVIDE", I("Loop Frames"), I("FPS")), I("Lives"))
    length = t.math("MULTIPLY", speed, life_s)  # distance covered in one life
    start = t.out(t.n("ShaderNodeCombineXYZ", {
        "X": t.math("MULTIPLY", t.math("SUBTRACT", rnd(1), 0.5), sx),
        "Y": t.math("MULTIPLY", t.math("SUBTRACT", rnd(2), 0.5), sy),
        "Z": t.math("MULTIPLY", rnd(3), sz)}))
    # ground: first hit along this life's path (collection geometry relative to this object)
    coll = t.n("GeometryNodeCollectionInfo", {"Collection": I("Ground")}, transform_space="RELATIVE")
    real = t.n("GeometryNodeRealizeInstances", {"Geometry": t.out(coll)})
    ray = t.n("GeometryNodeRaycast", {"Target Geometry": t.out(real), "Source Position": start,
                                      "Ray Direction": direc, "Ray Length": length}, data_type="FLOAT")
    hit = t.math("MULTIPLY", t.out(ray, "Is Hit"), t.math("LESS_THAN", sign, 0.0))
    hit_d = t.out(t.n("GeometryNodeSwitch", {"Switch": t.math("GREATER_THAN", hit, 0.5),
                                             "False": length, "True": t.out(ray, "Hit Distance")},
                      input_type="FLOAT"))
    travel = t.math("MULTIPLY", f, length)
    pos = t.vmath("ADD", start, t.vmath("SCALE", direc, scale=travel))
    # sway (snow/dust/ash/embers): two sines per life
    swx = t.math("SINE", t.math("MULTIPLY", t.math("MULTIPLY_ADD", f, 2.0, rnd(5)), two_pi))
    swy = t.math("COSINE", t.math("MULTIPLY", t.math("MULTIPLY_ADD", f, 1.5, rnd(6)), two_pi))
    sway = t.vmath("SCALE", t.out(t.n("ShaderNodeCombineXYZ", {"X": swx, "Y": swy})), scale=I("Sway"))
    pos = t.vmath("ADD", pos, sway)
    alive = t.math("LESS_THAN", travel, hit_d)
    # keep a clear zone around the camera: particles closer than ~1.5 m render as huge blobs
    cam = t.n("GeometryNodeObjectInfo", {"Object": I("Camera")}, transform_space="RELATIVE")
    near = t.math("GREATER_THAN", t.vmath("DISTANCE", pos, t.out(cam, "Location")), I("Near Clear"))
    alive = t.math("MULTIPLY", alive, near)
    # fade in/out over the first/last 10% of a life: no popping
    fade = t.math("MINIMUM", t.math("MINIMUM", t.math("MULTIPLY", f, 10.0),
                                    t.math("MULTIPLY", t.math("SUBTRACT", 1.0, f), 10.0)), 1.0)

    # full count in renders, a fraction in the viewport (keeps scenes interactive)
    vp_count = t.math("MULTIPLY", I("Count"), I("Viewport Fraction"))
    count = t.out(t.n("GeometryNodeSwitch", {"Switch": t.out(t.n("GeometryNodeIsViewport")),
                                             "False": I("Count"), "True": vp_count}, input_type="INT"))
    pts = t.n("GeometryNodePoints", {"Count": count, "Position": pos})
    # particle mesh: rain = thin 3-sided streak along travel, others = small blobs/flakes
    if kind == "rain":
        drop = t.n("GeometryNodeMeshCone", {"Vertices": 3, "Radius Top": 0.0,
                                            "Radius Bottom": I("Particle Size"), "Depth": I("Streak Length")},
                   fill_type="NONE")
        rot = t.out(t.n("FunctionNodeAlignRotationToVector", {"Vector": direc}, axis="Z"))
        scale = t.out(t.n("ShaderNodeCombineXYZ", {"X": fade, "Y": fade, "Z": t.math("MULTIPLY", fade, rnd(7, 0.7, 1.3))}))
    else:
        if kind == "ash":
            drop = t.n("GeometryNodeMeshGrid", {"Size X": I("Particle Size"), "Size Y": I("Particle Size"),
                                                "Vertices X": 2, "Vertices Y": 2})
        else:
            drop = t.n("GeometryNodeMeshIcoSphere", {"Radius": I("Particle Size"), "Subdivisions": 1})
        eul = t.n("FunctionNodeRandomValue", {"ID": idx, "Seed": I("Seed"), "Min": (0, 0, 0),
                                              "Max": (6.283, 6.283, 6.283)}, data_type="FLOAT_VECTOR")
        rot = t.out(t.n("FunctionNodeEulerToRotation", {"Euler": t.out(eul)}))
        s = t.math("MULTIPLY", fade, rnd(7, 0.5, 1.5))
        scale = t.out(t.n("ShaderNodeCombineXYZ", {"X": s, "Y": s, "Z": s}))
    mat_drop = t.n("GeometryNodeSetMaterial", {"Geometry": t.out(drop), "Material": I("Material")})
    inst = t.n("GeometryNodeInstanceOnPoints", {"Points": t.out(pts), "Selection": alive,
                                                "Instance": t.out(mat_drop), "Rotation": rot, "Scale": scale})
    result = t.out(inst)
    if kind == "rain":  # splash crown at the impact point right after the hit
        win = t.math("DIVIDE", I("Splash Time"), life_s)  # splash duration as a fraction of a life
        since = t.math("SUBTRACT", f, t.math("DIVIDE", hit_d, length))
        on = t.math("MULTIPLY", t.math("MULTIPLY", hit, t.math("LESS_THAN", since, win)),
                    t.math("MULTIPLY", t.math("GREATER_THAN", since, 0.0), I("Splash")))
        grow = t.math("DIVIDE", since, win)
        hit_pos = t.out(ray, "Hit Position")
        spts = t.n("GeometryNodePoints", {"Count": count, "Position": hit_pos})
        crown = t.n("GeometryNodeMeshCone", {"Vertices": 8, "Radius Top": 0.03, "Radius Bottom": 0.006,
                                             "Depth": 0.02}, fill_type="NONE")
        cmat = t.n("GeometryNodeSetMaterial", {"Geometry": t.out(crown), "Material": I("Material")})
        up = t.out(t.n("FunctionNodeAlignRotationToVector", {"Vector": t.out(ray, "Hit Normal")}, axis="Z"))
        g = t.math("MULTIPLY_ADD", grow, 0.8, 0.2)
        cs = t.out(t.n("ShaderNodeCombineXYZ", {"X": g, "Y": g, "Z": t.math("SUBTRACT", 1.0, grow)}))
        sinst = t.n("GeometryNodeInstanceOnPoints", {"Points": t.out(spts), "Selection": on,
                                                     "Instance": t.out(cmat), "Rotation": up, "Scale": cs})
        join = t.n("GeometryNodeJoinGeometry")
        nt.links.new(t.out(sinst), join.inputs[0])
        nt.links.new(result, join.inputs[0])
        result = t.out(join)
    nt.links.new(result, go.inputs[0])
    return nt


def _material(kind):
    name = PREFIX + "M_" + kind.capitalize()
    mat = bpy.data.materials.get(name) or bpy.data.materials.new(name)
    b = bx.node(mat.node_tree, "BSDF_PRINCIPLED")
    vals = {
        "rain": {"Base Color": (0.8, 0.85, 0.9, 1), "Roughness": 0.05, "IOR": 1.33,
                 "Transmission Weight": 0.8, "Alpha": 0.35},
        "snow": {"Base Color": (0.9, 0.92, 0.95, 1), "Roughness": 0.6, "Subsurface Weight": 0.3},
        "dust": {"Base Color": (0.55, 0.47, 0.38, 1), "Roughness": 1.0, "Alpha": 0.6},
        "ash": {"Base Color": (0.08, 0.08, 0.08, 1), "Roughness": 1.0},
        "embers": {"Base Color": (0.05, 0.02, 0.0, 1), "Emission Color": (1.0, 0.32, 0.04, 1),
                   "Emission Strength": 25.0},
    }[kind]
    for k, v in vals.items():
        b.inputs[k].default_value = v
    return mat


def _camera_box(cam, distance, lo_z, frames):
    """World AABB of the camera's near frustum (0..distance) over the frame range."""
    sc = bpy.context.scene
    keep = sc.frame_current
    pts = []
    step = max(1, (frames[1] - frames[0]) // 8)
    half = math.atan(cam.data.sensor_width / 2 / cam.data.lens)  # sensor fit AUTO: larger axis
    for fr in range(frames[0], frames[1] + 1, step):
        sc.frame_set(fr)
        m = cam.matrix_world
        for d in (0.0, distance * 0.5, distance):
            w = d * math.tan(min(half, math.radians(60)))
            for sx in (-1, 1):
                for sy in (-1, 1):
                    pts.append(m @ Vector((sx * w, sy * w, -d)))
    sc.frame_set(keep)
    a = Vector((min(p.x for p in pts), min(p.y for p in pts), lo_z))
    top = min(max(max(p.z for p in pts) + 2.0, lo_z + 6), lo_z + 15)  # rain above ~15 m reads as haze
    b = Vector((max(p.x for p in pts), max(p.y for p in pts), top))
    return a, b


def run(type="rain", intensity="moderate", density=None, wind=(0.0, 0.0), ground=None, distance=18.0,  # noqa: A002
        loop_frames=None, seed=0, splash=True, max_count=400000, **_):
    if type not in TYPES:
        raise ValueError(f"type must be one of {sorted(TYPES)}")
    bx.object_mode()
    spec = TYPES[type]
    sc = bpy.context.scene
    fps = sc.render.fps / sc.render.fps_base
    frames = (sc.frame_start, sc.frame_end)
    loop = int(loop_frames or (frames[1] - frames[0] + 1))
    grounds = bx.objects(ground) if ground else []
    # box floor = the lowest ground *top*, so particles missing the ground stop at its level
    lo_z = min((max((o.matrix_world @ Vector(c)).z for c in o.bound_box) for o in grounds), default=0.0)
    cam = sc.camera
    if cam:
        a, b = _camera_box(cam, distance, lo_z, frames)
    else:
        a, b = Vector((-distance / 2, -distance / 2, lo_z)), Vector((distance / 2, distance / 2, lo_z + 10))
    size = b - a
    dens = density if density is not None else spec["density"][INTENSITY[intensity]]
    count = int(size.x * size.y * size.z * dens)
    res = {"ok": True, "type": type}
    if count > max_count:
        res["warning"] = f"count {count} capped to {max_count}: reduce --distance or --density"
        count = max_count
    speed = spec["speed"] * (1.25 if intensity in ("heavy", "storm") and type == "rain" else 1.0)
    w = Vector((*wind, 0.0))
    lives = max(1, min(64, round(loop / fps / spec["life"])))
    eff_speed = math.hypot(speed, w.length)
    shutter = 0.5 / fps  # 180-degree shutter: what a camera smears a drop into
    name = PREFIX + type.capitalize()
    nt = build_tree(name, "rain" if type == "rain" else type)
    ob = bpy.data.objects.get(name)
    if ob is None:
        ob = bpy.data.objects.new(name, bpy.data.meshes.new(name))
        col = bpy.data.collections.get("ENV_Weather") or bpy.data.collections.new("ENV_Weather")
        if col.name not in sc.collection.children:
            sc.collection.children.link(col)
        col.objects.link(ob)
    ob.location = (a.x + size.x / 2, a.y + size.y / 2, a.z)
    for m in [m for m in ob.modifiers if m.type == "NODES"]:
        ob.modifiers.remove(m)
    mod = ob.modifiers.new(name, "NODES")
    mod.node_group = nt
    gcol = None
    if grounds:
        gcol = bpy.data.collections.get(name + "_Ground") or bpy.data.collections.new(name + "_Ground")
        for o in list(gcol.objects):
            gcol.objects.unlink(o)
        for o in grounds:
            gcol.objects.link(o)
    vals = {"Count": count, "Size": tuple(size), "Speed": speed, "Wind": tuple(w),
            "Gravity Sign": float(spec["sign"]), "Lives": lives, "Loop Frames": loop,
            "Start Frame": frames[0], "FPS": fps, "Particle Size": spec["size"],
            "Streak Length": max(eff_speed * shutter, 0.02), "Sway": spec["sway"], "Seed": seed,
            "Ground": gcol, "Splash": bool(splash and type == "rain"),
            "Splash Time": 0.08, "Material": _material(type), "Camera": cam}
    ids = {i.name: i.identifier for i in nt.interface.items_tree if getattr(i, "in_out", "") == "INPUT"}
    for k, v in vals.items():
        getattr(mod.properties.inputs, ids[k]).value = v
    res.update({"object": ob.name, "count": count, "box_m": bx.r(list(size), 2),
                "speed_ms": round(eff_speed, 2), "life_s": round(loop / fps / lives, 2), "loop_frames": loop,
                "ground": [o.name for o in grounds]})
    if type == "rain":
        res["streak_m"] = round(vals["Streak Length"], 3)
        res["note"] = "rain reads only when backlit: put a light or bright sky behind it"
    return res


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--type", default="rain", choices=sorted(TYPES))
    p.add_argument("--intensity", default="moderate", choices=list(INTENSITY))
    p.add_argument("--density", type=float, default=None)
    p.add_argument("--wind", type=float, nargs=2, default=(0.0, 0.0))
    p.add_argument("--ground", nargs="*", default=None)
    p.add_argument("--distance", type=float, default=18.0)
    p.add_argument("--loop-frames", type=int, default=None)
    p.add_argument("--seed", type=int, default=0)
    p.add_argument("--no-splash", dest="splash", action="store_false")
    p.add_argument("--max-count", type=int, default=400000)
    p.add_argument("--save", default=None)
    bx.cli(run, p)


----- carried file: scripts/surface_weather.py (sha256 9ab45b1e6b668d25956296595e4d617dbf553af2af1bd0523bf0cccb40baea77) -----
"""Reversible weather layer on existing materials: wetness (porous darkening + water film coat),
puddles with flattened normals and animated rain ripples, rain streaks on walls, snow cover; plus
optional real snow geometry (GN shell) and a vertex-color mask for game engines.

Inserts one ENV_Weather group node in front of every Principled BSDF of the target objects'
materials; the original links/values are stored on the material and --remove restores them exactly.
Masks are world-space, so puddles and snow line up across objects. Works in Cycles and EEVEE.
Usage:
  blender -b f.blend -P surface_weather.py -- --objects Street Car [--wetness 0.6] [--puddles 0.4]
      [--ripples 1] [--streaks 0.5] [--snow 0.7] [--snow-depth 0.06] [--porosity 0.6]
      [--scale 3.0] [--vertex-mask] [--save out.blend]
  blender -b f.blend -P surface_weather.py -- --objects Street Car --remove
  MCP: import surface_weather as sw; print(sw.run(objects=["Street"], wetness=0.7, puddles=0.4))
"""
import json
import math
import os
import sys

import bpy
from mathutils import Vector, noise

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

GROUP, SNOW_GN, SNOW_MAT, TAG, KEY = "ENV_Weather", "ENV_SnowCover", "ENV_M_Snow", "ENV_W_", "env_weather"
WRAPPED = ("Base Color", "Roughness", "Normal", "Coat Weight", "Coat Roughness", "Coat Normal")
PARAMS = ("Wetness", "Puddles", "Ripples", "Streaks", "Snow", "Porosity", "Scale")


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
        sock = {"FLOAT": (0, 2, 3, 0), "VECTOR": (0, 4, 5, 1), "RGBA": (0, 6, 7, 2)}[kind]
        self.set(m.inputs[sock[0]], fac)
        self.set(m.inputs[sock[1]], a)
        self.set(m.inputs[sock[2]], b)
        return m.outputs[sock[3]]

    def noise(self, vec, scale, detail=3.0, rough=0.55):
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
                        ("Normal", "Vector", None), ("Coat Weight", "Float", 0.0),
                        ("Coat Roughness", "Float", 0.03), ("Wetness", "Float", 0.0),
                        ("Puddles", "Float", 0.0), ("Ripples", "Float", 0.0), ("Streaks", "Float", 0.0),
                        ("Snow", "Float", 0.0), ("Porosity", "Float", 0.6), ("Scale", "Float", 1.5)):
        s = ng.interface.new_socket(nm, in_out="INPUT", socket_type=f"NodeSocket{kind}")
        if d is not None:
            s.default_value = d
    for nm, kind in (("Base Color", "Color"), ("Roughness", "Float"), ("Normal", "Vector"),
                     ("Coat Weight", "Float"), ("Coat Roughness", "Float"), ("Coat Normal", "Vector")):
        ng.interface.new_socket(nm, in_out="OUTPUT", socket_type=f"NodeSocket{kind}")
    g = _G(ng)
    gi, go = g.n("NodeGroupInput"), g.n("NodeGroupOutput")
    I = gi.outputs  # noqa: E741
    geo = g.n("ShaderNodeNewGeometry")
    pos, nrm = geo.outputs["Position"], geo.outputs["Normal"]
    sep_n = g.n("ShaderNodeSeparateXYZ")
    g.link(nrm, sep_n.inputs[0])
    up = sep_n.outputs["Z"]
    sep_p = g.n("ShaderNodeSeparateXYZ")
    g.link(pos, sep_p.inputs[0])
    flat = g.n("ShaderNodeCombineXYZ")  # world XY: puddles/ripples ignore height
    g.link(sep_p.outputs["X"], flat.inputs["X"])
    g.link(sep_p.outputs["Y"], flat.inputs["Y"])
    inv_scale = g.math("DIVIDE", 1.0, I["Scale"])
    # puddles: low-frequency noise on up-facing surfaces; coverage ~ Puddles
    wn = g.n("ShaderNodeTexNoise")  # domain warp: organic puddle edges
    g.link(flat.outputs[0], wn.inputs["Vector"])
    g.link(g.math("MULTIPLY", inv_scale, 0.7), wn.inputs["Scale"])
    warp = g.n("ShaderNodeVectorMath", operation="MULTIPLY_ADD")
    g.link(wn.outputs["Color"], warp.inputs[0])
    amp = g.n("ShaderNodeCombineXYZ")  # warp amplitude ~ 0.3 x feature size
    wa = g.math("MULTIPLY", I["Scale"], 0.3)
    g.link(wa, amp.inputs["X"])
    g.link(wa, amp.inputs["Y"])
    g.link(amp.outputs[0], warp.inputs[1])
    g.link(flat.outputs[0], warp.inputs[2])
    pn = g.noise(warp.outputs[0], inv_scale, 6.0, 0.6)
    thr = g.math("MULTIPLY_ADD", I["Puddles"], -0.24, 0.62)
    puddle = g.math("MULTIPLY", g.mrange(pn, thr, g.math("ADD", thr, 0.04)), g.mrange(up, 0.9, 0.97))
    puddle = g.math("MULTIPLY", puddle, g.math("GREATER_THAN", I["Puddles"], 0.0))
    wet = g.math("ADD", I["Wetness"], puddle, clamp=True)
    # streaks: vertically stretched noise on walls
    side = g.math("SUBTRACT", 1.0, g.math("MULTIPLY", up, up))
    mp = g.n("ShaderNodeMapping")
    g.link(pos, mp.inputs["Vector"])
    mp.inputs["Scale"].default_value = (14.0, 14.0, 0.7)
    streak = g.math("MULTIPLY", g.mrange(g.noise(mp.outputs[0], 1.0, 2.0), 0.5, 0.62),
                    g.math("MULTIPLY", side, I["Streaks"]))
    # ripples: expanding rings, one per Voronoi cell, random phase; time from a frame driver
    t = g.n("ShaderNodeValue", label="ENV time (s)")
    fc = t.outputs[0].driver_add("default_value")
    fps = bpy.context.scene.render.fps / bpy.context.scene.render.fps_base
    fc.driver.expression = f"frame / {fps:g}"
    vor = g.n("ShaderNodeTexVoronoi")
    vor.voronoi_dimensions = "2D"
    g.link(flat.outputs[0], vor.inputs["Vector"])
    vor.inputs["Scale"].default_value = 6.0  # ~17 cm cells
    cr = g.n("ShaderNodeSeparateColor")
    g.link(vor.outputs["Color"], cr.inputs[0])
    phase = g.math("FRACT", g.math("MULTIPLY_ADD", t.outputs[0], 1.6, cr.outputs[0]))
    ring = g.math("SUBTRACT", 1.0, g.math("DIVIDE", g.math("ABSOLUTE", g.math(
        "SUBTRACT", vor.outputs["Distance"], g.math("MULTIPLY", phase, 0.5))), 0.06), clamp=True)
    ring = g.math("MULTIPLY", ring, g.math("SUBTRACT", 1.0, phase))
    rip_h = g.math("MULTIPLY", ring, g.math("MULTIPLY", I["Ripples"], puddle))
    bump_r = g.n("ShaderNodeBump")
    bump_r.inputs["Strength"].default_value = 0.6
    bump_r.inputs["Distance"].default_value = 0.002
    g.link(rip_h, bump_r.inputs["Height"])
    g.link(nrm, bump_r.inputs["Normal"])
    # wet response (Lagarde): porous albedo darkens, roughness drops, a water film = coat
    dark = g.math("SUBTRACT", 1.0, g.math("MULTIPLY", g.math("MULTIPLY", I["Porosity"], wet), 0.55))
    base = g.mix("RGBA", 1.0, I["Base Color"], (0, 0, 0, 1))
    m = base.node
    m.blend_type = "MULTIPLY"
    m.inputs[0].default_value = 1.0
    dvec = g.n("ShaderNodeCombineColor")
    for i in range(3):
        g.link(dark, dvec.inputs[i])
    g.link(dvec.outputs[0], m.inputs[7])
    rough = g.math("MULTIPLY", I["Roughness"], g.math("MULTIPLY_ADD", wet, -0.6, 1.0))
    coat_w = g.math("ADD", g.math("MULTIPLY_ADD", I["Wetness"], 0.6, puddle), streak, clamp=True)
    coat_w = g.math("MAXIMUM", coat_w, I["Coat Weight"])
    coat_r = g.mix("FLOAT", puddle, g.mix("FLOAT", I["Wetness"], I["Coat Roughness"], 0.12), 0.02)
    normal = g.mix("VECTOR", puddle, I["Normal"], nrm)  # water fills the cracks
    # snow: up-facing with noisy edge; overrides everything it covers
    sn = g.noise(pos, 2.0, 6.0, 0.6)
    s_thr = g.math("MULTIPLY_ADD", I["Snow"], -0.8, 1.0)  # coverage 1 -> anything facing up-ish
    snow = g.mrange(g.math("MULTIPLY_ADD", g.math("SUBTRACT", sn, 0.5), 0.5, up), s_thr, g.math("ADD", s_thr, 0.15))
    snow = g.math("MULTIPLY", snow, g.math("GREATER_THAN", I["Snow"], 0.0))
    bump_s = g.n("ShaderNodeBump")
    bump_s.inputs["Strength"].default_value = 0.25
    g.link(g.noise(pos, 40.0, 2.0), bump_s.inputs["Height"])
    g.link(normal, bump_s.inputs["Normal"])
    g.link(g.mix("RGBA", snow, base, (0.88, 0.9, 0.94, 1)), go.inputs["Base Color"])
    g.link(g.mix("FLOAT", snow, rough, 0.6), go.inputs["Roughness"])
    g.link(g.mix("VECTOR", snow, normal, bump_s.outputs[0]), go.inputs["Normal"])
    g.link(g.math("MULTIPLY", coat_w, g.math("SUBTRACT", 1.0, snow)), go.inputs["Coat Weight"])
    g.link(coat_r, go.inputs["Coat Roughness"])
    g.link(bump_r.outputs[0], go.inputs["Coat Normal"])
    return ng


def _src(sock):
    if sock.is_linked:
        lk = sock.links[0]
        return {"node": lk.from_node.name, "out": lk.from_socket.identifier}
    v = sock.default_value
    return {"value": list(v) if hasattr(v, "__len__") else v}


def _apply_mat(mat, ng, vals):
    nt = mat.node_tree
    record = json.loads(mat.get(KEY, "{}"))
    for bsdf in [n for n in nt.nodes if n.type == "BSDF_PRINCIPLED"]:
        gname = TAG + bsdf.name
        gn = nt.nodes.get(gname)
        if gn is None:  # first application: remember the originals
            record[bsdf.name] = {k: _src(bsdf.inputs[k]) for k in WRAPPED}
            gn = nt.nodes.new("ShaderNodeGroup")
            gn.name, gn.label, gn.node_tree = gname, "ENV Weather", ng
            gn.location = bsdf.location.x - 260, bsdf.location.y
        # (re)wire on every run: re-running rebuilds the group, which recreates its sockets and drops links
        for k, src in record[bsdf.name].items():
            if k == "Coat Normal":  # restore-only; the group derives it
                continue
            if "node" in src and src["node"] in nt.nodes:
                nt.links.new(nt.nodes[src["node"]].outputs[src["out"]], gn.inputs[k])
            elif k == "Normal":  # unlinked = shading normal; an unlinked group vector would be (0,0,0)
                geo = nt.nodes.get(TAG + "geo_" + bsdf.name) or nt.nodes.new("ShaderNodeNewGeometry")
                geo.name = TAG + "geo_" + bsdf.name
                geo.location = gn.location.x - 200, gn.location.y - 300
                nt.links.new(geo.outputs["Normal"], gn.inputs["Normal"])
            else:
                gn.inputs[k].default_value = src["value"]
        for k in WRAPPED:
            nt.links.new(gn.outputs[k], bsdf.inputs[k])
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
    for n in [n for n in nt.nodes if n.name.startswith(TAG)]:
        nt.nodes.remove(n)
    if KEY in mat:
        del mat[KEY]


def _snow_tree():
    ng = bpy.data.node_groups.get(SNOW_GN) or bpy.data.node_groups.new(SNOW_GN, "GeometryNodeTree")
    ng.nodes.clear()
    ng.interface.clear()
    ng.is_modifier = True
    for nm, kind, d in (("Geometry", "Geometry", None), ("Coverage", "Float", 0.7), ("Depth", "Float", 0.06),
                        ("Noise Scale", "Float", 1.5), ("Material", "Material", None)):
        s = ng.interface.new_socket(nm, in_out="INPUT", socket_type=f"NodeSocket{kind}")
        if d is not None:
            s.default_value = d
    ng.interface.new_socket("Geometry", in_out="OUTPUT", socket_type="NodeSocketGeometry")
    g = _G(ng)
    gi, go = g.n("NodeGroupInput"), g.n("NodeGroupOutput")
    I = gi.outputs  # noqa: E741
    sep_n = g.n("ShaderNodeSeparateXYZ")
    g.link(g.n("GeometryNodeInputNormal").outputs["Normal"], sep_n.inputs[0])
    sel = g.math("GREATER_THAN", sep_n.outputs["Z"], g.math("MULTIPLY_ADD", I["Coverage"], -0.8, 1.0))
    part = g.n("GeometryNodeSeparateGeometry", domain="FACE")
    g.link(I["Geometry"], part.inputs["Geometry"])
    g.link(sel, part.inputs["Selection"])
    sub = g.n("GeometryNodeSubdivideMesh")
    g.link(part.outputs["Selection"], sub.inputs["Mesh"])
    sub.inputs["Level"].default_value = 2
    nz = g.noise(g.n("GeometryNodeInputPosition").outputs[0], g.math("DIVIDE", 1.0, I["Noise Scale"]))
    h = g.math("MULTIPLY", g.math("MULTIPLY_ADD", nz, 0.8, 0.6), I["Depth"])  # never 0: no z-fighting
    off = g.n("ShaderNodeCombineXYZ")
    g.link(h, off.inputs["Z"])
    ext = g.n("GeometryNodeExtrudeMesh", mode="FACES")
    g.link(sub.outputs[0], ext.inputs["Mesh"])
    g.link(off.outputs[0], ext.inputs["Offset"])
    ext.inputs["Individual"].default_value = False
    smooth = g.n("GeometryNodeSetShadeSmooth")
    g.link(ext.outputs["Mesh"], smooth.inputs["Geometry"])
    sm = g.n("GeometryNodeSetMaterial")
    g.link(smooth.outputs[0], sm.inputs["Geometry"])
    g.link(I["Material"], sm.inputs["Material"])
    join = g.n("GeometryNodeJoinGeometry")
    g.link(sm.outputs[0], join.inputs[0])
    g.link(I["Geometry"], join.inputs[0])
    g.link(join.outputs[0], go.inputs[0])
    return ng


def _snow_material():
    mat = bpy.data.materials.get(SNOW_MAT) or bpy.data.materials.new(SNOW_MAT)
    b = bx.node(mat.node_tree, "BSDF_PRINCIPLED")
    for k, v in {"Base Color": (0.88, 0.9, 0.94, 1), "Roughness": 0.6, "Subsurface Weight": 0.6,
                 "Subsurface Radius": (0.6, 0.8, 1.0), "Subsurface Scale": 0.03}.items():
        b.inputs[k].default_value = v
    return mat


def _vertex_mask(ob, puddles, snow, scale):
    """Color attribute ENV_Weather (R puddle, G snow, B wall/streak) for engine shaders."""
    me = ob.data
    attr = me.color_attributes.get("ENV_Weather") or me.color_attributes.new("ENV_Weather", "FLOAT_COLOR", "POINT")
    mw, nm = ob.matrix_world, ob.matrix_world.to_3x3().inverted().transposed()
    cols = []
    for v in me.vertices:
        p, n = mw @ v.co, (nm @ v.normal).normalized()
        nz = noise.noise(Vector((p.x / scale, p.y / scale, 0.0))) * 0.5 + 0.5
        thr = 0.62 - 0.24 * puddles
        pud = (min(max((nz - thr) / 0.04, 0), 1) * min(max((n.z - 0.9) / 0.07, 0), 1)) if puddles else 0.0
        sthr = 1 - 0.8 * snow
        sn = min(max((n.z - sthr) / 0.15, 0), 1) if snow else 0.0
        cols.extend((pud, sn, 1 - n.z * n.z, 1.0))
    attr.data.foreach_set("color", cols)
    me.color_attributes.active_color_name = attr.name  # exporters write the active color
    return attr.name


def run(objects=None, wetness=0.0, puddles=0.0, ripples=0.0, streaks=0.0, snow=0.0, snow_depth=0.0,
        porosity=0.6, scale=3.0, vertex_mask=False, remove=False, **_):
    bx.object_mode()
    obs = [o for o in bx.objects(objects) if o.type == "MESH"]
    mats = {s.material for o in obs for s in o.material_slots if s.material and s.material.node_tree}
    if remove:
        for m in mats:
            _remove_mat(m)
        for o in obs:
            for md in [md for md in o.modifiers if md.name == SNOW_GN]:
                o.modifiers.remove(md)
            ca = o.data.color_attributes.get("ENV_Weather")
            if ca:
                o.data.color_attributes.remove(ca)
        return {"ok": True, "removed": sorted(m.name for m in mats), "objects": [o.name for o in obs]}
    no_mat = [o.name for o in obs if not any(s.material for s in o.material_slots)]
    ng = build_group()
    vals = dict(Wetness=wetness, Puddles=puddles, Ripples=ripples, Streaks=streaks, Snow=snow,
                Porosity=porosity, Scale=scale)
    for m in mats:
        _apply_mat(m, ng, vals)
    res = {"ok": True, "materials": sorted(m.name for m in mats), "objects": [o.name for o in obs],
           "params": {k: v for k, v in vals.items() if v}}
    if no_mat:
        res["warning"] = f"no material (skipped): {no_mat}"
    if snow_depth > 0:
        sg, smat = _snow_tree(), _snow_material()
        for o in obs:
            md = o.modifiers.get(SNOW_GN) or o.modifiers.new(SNOW_GN, "NODES")
            md.node_group = sg
            ids = {i.name: i.identifier for i in sg.interface.items_tree if getattr(i, "in_out", "") == "INPUT"}
            for k, v in (("Coverage", snow or 0.7), ("Depth", snow_depth), ("Noise Scale", scale), ("Material", smat)):
                getattr(md.properties.inputs, ids[k]).value = v
        res["snow_geometry"] = {"modifier": SNOW_GN, "depth_m": snow_depth}
    if vertex_mask:
        res["vertex_mask"] = [_vertex_mask(o, puddles, snow, scale) for o in obs][:1]
    if ripples and not puddles:
        res["note"] = "ripples only show inside puddles (--puddles > 0)"
    return res


if __name__ == "__main__":
    p = bx.add_common(bx.parser(__doc__))
    for k in ("wetness", "puddles", "ripples", "streaks", "snow", "snow-depth"):
        p.add_argument(f"--{k}", type=float, default=0.0)
    p.add_argument("--porosity", type=float, default=0.6)
    p.add_argument("--scale", type=float, default=3.0)
    p.add_argument("--vertex-mask", action="store_true")
    p.add_argument("--remove", action="store_true")
    bx.cli(run, p)


