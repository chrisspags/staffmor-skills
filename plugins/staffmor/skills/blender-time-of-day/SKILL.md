---
name: blender-time-of-day
description: "Time of day and atmosphere in Blender 5.3 - measured sky + sun for dawn, morning, noon, golden hour, sunset, blue hour, overcast, night/moonlight with stars and city glow, exposure balance, height fog from visibility, god rays, Cycles vs EEVEE volumes, compositor grade, stylized moods (cyberpunk neon, horror, underwater, desert). Use for any day/night, sunset, foggy or mood lighting scene. Use it to use Blender Time Of Day for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Blender Time Of Day

Time of day and atmosphere in Blender 5.3 - measured sky + sun for dawn, morning, noon, golden hour, sunset, blue hour, overcast, night/moonlight with stars and city glow, exposure balance, height fog from visibility, god rays, Cycles vs EEVEE volumes, compositor grade, stylized moods (cyberpunk neon, horror, underwater, desert). Use for any day/night, sunset, foggy or mood lighting scene.

## Source and licence (provenance, not authority)
- Source key: el4cteo/blender-time-of-day
- Source commit: b1b21dfb73bc40b874ebf2aa12645931bfed3523
- Source URL: https://github.com/EL4CTEO/blender-skills/blob/b1b21dfb73bc40b874ebf2aa12645931bfed3523/skills/blender-time-of-day/SKILL.md
- SKILL.md sha256: f85d1ca60f764cdab11845679fda5cb22190ea1353bf09a03256fb8b8ca6d7f9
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

----- carried file: SKILL.md (sha256 f85d1ca60f764cdab11845679fda5cb22190ea1353bf09a03256fb8b8ca6d7f9) -----
---
name: blender-time-of-day
description: Time of day and atmosphere in Blender 5.3 - measured sky + sun for dawn, morning, noon, golden hour, sunset, blue hour, overcast, night/moonlight with stars and city glow, exposure balance, height fog from visibility, god rays, Cycles vs EEVEE volumes, compositor grade, stylized moods (cyberpunk neon, horror, underwater, desert). Use for any day/night, sunset, foggy or mood lighting scene.
license: MIT
metadata:
  author: blender-agent-skills
  version: "1.2.0"
---

# Time of Day & Atmosphere

The execution model is in `blender-core`. Studio and product lighting are in `blender-lighting-lookdev`, render settings in `blender-rendering`, and rain, snow, wetness and lightning in `blender-weather-fx`.

## One call
```
scripts/scene_mood.py -- --time golden                       # sun 6 deg, warm, long shadows
scripts/scene_mood.py -- --time night --fog-visibility 250   # moonlight + stars + haze
scripts/scene_mood.py -- --time noon --overcast 0.8          # soft grey day
scripts/scene_mood.py -- --mood cyberpunk                    # moonless, neon rim pair, fog, bloom
scripts/scene_mood.py -- --time morning --fog-visibility 120 --fog-height 4   # valley fog
```
Times: `noon morning afternoon golden sunrise sunset blue_hour night moonless`. Moods: `cyberpunk horror underwater desert` (each sets defaults that explicit flags override). Override the sun with `--elevation DEG` (negative = below the horizon) and `--heading DEG` (0 = +Y, 90 = +X). If you leave out `--heading`, the sun sits 135° from the camera's view direction, which gives side/back light that shows form. Front light looks flat.

The script builds `ENV_World`, the `ENV_Mood` collection (sun or moon, fog box, accent lights) and, for moods, `ENV_Grade` (a compositor tree). Your objects are untouched, and re-running replaces everything it made. It returns the key light's strength, color and elevation, the exposure, and any warnings.

## How it stays physically right
- **Sky**: `ShaderNodeTexSky` `MULTIPLE_SCATTERING` (5.0+; `SINGLE_SCATTERING` is the legacy "Nishita") with `sun_disc=False` (5.3: an enabled sun disc also **lights** the scene, adding a second sun on top of the lamp). A **Sun lamp** is the sun, because it gives sharp shadows in both engines. The lamp's color and its strength relative to the sky come from a table **measured from Blender 5.2's own sky model** (re-checked on 5.3: within 0.1%) at each elevation (sunset sun ≈ `[1.0, 0.22, 0]`, noon ≈ `[1.0, 0.86, 0.68]`). That keeps the sky and the sun consistent.
- **Scale**: noon gives a sun of ≈ 4 W/m² with a grey card at 0.18 under AgX at exposure 0.
- **Exposure balance**: each preset meters a grey card between the ground and a wall facing the sun, then scales the *environment* lights so the card lands at the preset's brightness (noon 1.0, golden 0.85, sunset 0.7, blue hour 0.35, night 0.2, moonless 0.1). Your practical lights keep their usual wattage and read correctly against it.
- **Physical alternative**: `--use-exposure` puts the difference in `view_settings.exposure` instead. The result returns `practical_scale`: multiply your lamp wattages by it to keep the same look.
- **Night**: the moon is a Sun lamp at 0.3 W/m² before scaling (35°, cool `[0.72, 0.82, 1.0]`; moonlight is physically ~4100 K, and it reads blue because of the Purkinje shift). The night dome is a zenith gradient, a city glow at the horizon (sodium orange; magenta for cyberpunk), and stars visible to camera rays only.
- **Fog**: a box volume around the scene and the camera. Density = **3.912 / visibility** (Koschmieder: visibility in meters → extinction per meter). Add `--fog-height` for an exponential ground fog. Exposure compensates for light lost in fog by up to 4 EV, so fog stays dense instead of just dark. The background seen by the camera is blended toward the fog color.

## Fog and volumetrics
| Look | `--fog-visibility` (m) |
|---|---|
| Clear air / distant haze | 5000–20000 |
| Haze, desert dust | 1000–3000 |
| Mist | 500–1000 |
| Fog | 100–500 |
| Dense fog, horror | 20–60 |
| Underwater (clear → murky) | 30 → 8 |
- **God rays** need four things: a strong key (sun/spot), occluders (windows, trees, a gobo), forward scattering (`--fog-anisotropy 0.6–0.85`), and EEVEE `use_volumetric_shadows` (the script turns it on).
- **Cycles 5.x** renders volumes with **null scattering** by default (unbiased, no step size). `scene.cycles.volume_biased=True` brings back ray marching (`volume_step_rate`). Height fog is a heterogeneous volume and is noisier, so give it more samples or denoise.
- **EEVEE** volumes are froxels: `volumetric_tile_size` 4 → 2 for detail, and `volumetric_end` must cover the fog (the script sets it). Very dense fog close to the camera bands, so prefer Cycles for it.
- Cheap distant haze without volumes: the Mist pass (`view_layer.use_pass_mist`, `world.mist_settings.start/depth`) mixed in the compositor.
- Deeper detail is in [references/fog-volumetrics.md](references/fog-volumetrics.md).

## Rules
- Decide the light direction first (side/back), then the time. Low sun (golden, sunset) = long shadows and warm key against a cool sky fill, which is the most flattering combination.
- Night is not "a blue tint": keep **contrast** (hard moon shadows, pools of warm practicals, dark silhouettes), lower saturation, and add practical sources. See [references/night-and-moods.md](references/night-and-moods.md).
- Practicals use real color temperatures (`light.use_temperature=True`, `light.temperature`): sodium 2000 K, tungsten 2700 K, warm LED 3000 K, neutral LED 4000 K, neon as emissive tubes. Watts and conversions are in [references/light-values.md](references/light-values.md).
- Keep the view transform AgX (the script sets it, along with a mood look like `AgX - Punchy`). `--keep-view` preserves yours.
- Verify every mood with a render, not the viewport: fog, stars and bloom only show in rendered output. Use `blender-rendering` `render_batch.py --preset preview`.

## Gotchas
- Below the horizon the sky texture shows a dark "ground". Extend the ground plane or terrain to the horizon, or keep the horizon out of frame.
- The bloom/glare threshold is **scene-linear, before** the view exposure. With `--use-exposure` the script scales the threshold for you.
- The script won't overwrite a compositor tree that isn't `ENV_Grade`; it reports that instead.
- `SunLight.use_nodes` and light node trees are deprecated in 5.x (removal planned for 6.0). Use light color and `temperature` instead.
- The sky texture's `sun_direction` only applies to the legacy Preetham/Hosek models. `sun_rotation` 0 places the sun toward +Y and 90° toward +X (measured).
- Changing the render engine doesn't need a re-run. The script sets both the EEVEE and Cycles volume settings.


----- carried file: references/fog-volumetrics.md (sha256 8371b4b7517363b97e8b023611a5ea8351c913d60205a09805bb47f76d62320c) -----
# Fog and volumetrics (5.2)

## Density from visibility
Meteorological visibility V (m) is where contrast drops to 2%. Extinction σ = 3.912 / V (Koschmieder), in units of 1/m (Blender units = meters). For Principled Volume with a white `Color`, `Density` ≈ σ.

| V (m) | σ (Density) | Look |
|---|---|---|
| 10000 | 0.0004 | clear air, distant mountains fade |
| 2000 | 0.002 | haze |
| 500 | 0.008 | mist |
| 150 | 0.026 | fog |
| 40 | 0.098 | dense fog |
| 15 | 0.26 | can't see across the street |

**Height fog**: `density(z) = σ · exp(−(z − ground) / H)`, H = 1–3 m (ground fog) or 5–20 m (valley/city). `scene_mood.py --fog-height H` builds it with Geometry Position → Math nodes.

## Phase function (forward scattering = glow around lights and god rays)
- Principled Volume `Anisotropy` 0.5–0.7 for fog and haze, 0.85 for water. 0 = isotropic, a flat look.
- Volume Scatter in 5.x has `phase`: `HENYEY_GREENSTEIN`, `FOURNIER_FORAND`, `DRAINE`, `RAYLEIGH`, `MIE`. `MIE` + `Diameter` (µm; fog droplets ~10–20) is the most physical choice for fog in Cycles. `RAYLEIGH` suits clear-air blue scattering. Principled Volume `Anisotropy` is the safe choice when a file must render in both engines.

## Cycles
- 5.0+: **null scattering** is the default (unbiased, handles mixed dense/thin volumes, no step size). `cycles.volume_biased = True` restores ray marching (`volume_step_rate`, `volume_max_steps`), which is sometimes faster for simple homogeneous fog.
- `cycles.volume_bounces` 0 = single scattering (fast, darker). 1–2 for dense, bright fog.
- Noise: volumes converge slowly. Use 256+ spp with adaptive sampling, the OIDN denoiser, and a **separate fog pass**: put the fog box in its own view layer, set the other objects to holdout, and composite. Fog denoises much better alone.
- `use_volume_guiding` (path guiding, CPU) helps dense lit fog.

## EEVEE (5.x)
- Froxel grid: `eevee.volumetric_tile_size` "2"/"4"/"8", `volumetric_samples` 64–128, and `volumetric_start/end`: the range must enclose the fog, and a tight range gives more precision.
- `use_volumetric_shadows` (+ `volumetric_shadow_samples`) is required for god rays.
- `volumetric_ray_depth` (accurate volume intersection) raises the count of overlapping volume surfaces you can stack before artifacts appear.
- World volumes are infinite in EEVEE; use a box for local fog. Thin slabs and very dense fog band, so use cards or Cycles for those.

## God rays checklist
Strong directional key → occluder with gaps (window frame, trees, slatted blinds) → fog σ 0.01–0.05 with anisotropy 0.6–0.8 → camera looking toward the light. Cycles gives crisp shafts. In EEVEE, enable volumetric shadows and use tile size 2.

## Cheap alternatives
- **Mist pass**: `view_layer.use_pass_mist`, `world.mist_settings` (`start`, `depth`, `falloff`). Mix the fog color in the compositor using the mist as the factor. No volume cost, but no light shafts.
- **Fog cards**: camera-facing planes with a soft alpha-noise emission/transparent material, for background layers. They intersect geometry visibly, so keep them clear of objects.


----- carried file: references/light-values.md (sha256 21569a5d3c92271f6e219ee77cf3982c9cde59d4d1f3090528086d608030a3a8) -----
# Light values (measured in Blender 5.2.2)

## Sun by elevation (Multiple Scattering sky, altitude 100 m, default air/aerosol/ozone)
Sun color = normalized direct-normal irradiance. "Sun W/m²" is the lamp strength `scene_mood.py` uses before exposure balancing (sky strength 0.0285). "Sky share" = sky irradiance on a horizontal plane ÷ direct irradiance on a horizontal plane.

| Elevation | Name | Sun color (RGB) | Sun W/m² | Sky share |
|---|---|---|---|---|
| 60° | noon | 1.00 0.86 0.68 | 4.0 | 0.12 |
| 35° | afternoon | 1.00 0.83 0.61 | 3.7 | 0.16 |
| 20° | morning | 1.00 0.78 0.49 | 3.2 | 0.26 |
| 6° | golden | 1.00 0.55 0.16 | 1.4 | 0.98 |
| 1° | sunrise/sunset | 1.00 0.22 0.00 | 0.19 | 17 |
| −4° | blue hour | (no direct sun) | 0 | sky only, strongly blue |
| < −12° | night | (sky ≈ black) | 0 | use the night dome + moon |

The sky goes from dominating at the horizon to about 12% of the light at noon. This is why golden hour shadows are blue and noon shadows are deep.

## Lamp units (measured: white Lambert plane, Cycles)
| Lamp | Irradiance at distance r |
|---|---|
| Sun, strength S | E = S (W/m²) |
| Point / spot, power P | E = P / (4π r²) |
| Area (small, on axis), power P | E = P / (π r²) |
A grey card reads 0.18 when E ≈ π (≈ 3.14) at exposure 0.

## Color temperature of real sources
| Source | Kelvin |
|---|---|
| Candle / fire | 1800–1900 |
| High-pressure sodium street lamp | 2000–2200 |
| Tungsten bulb | 2700 |
| Warm LED / halogen | 3000 |
| Neutral LED street lamp / fluorescent | 4000–4500 |
| Moonlight (physical) | ~4100 (render it cooler: Purkinje shift) |
| Noon sun | 5500–5800 |
| Overcast sky | 6500–7500 |
| Blue-hour sky | 9000–12000 |
In 5.x: `light.use_temperature = True; light.temperature = 2700`. `light.color` still multiplies the temperature color.

## Practical wattages (exposure 0, the scene_mood balance)
| Source | Blender light |
|---|---|
| Table lamp / 60 W bulb | point 30–60 W, radius 0.05 m |
| Street lamp | spot 200–600 W, 2000–4000 K, spot size 100–140° |
| Window glow (interior lit) | area light in the window or emission 2–10 |
| Neon tube | emission strength 5–30 on a tube mesh + a weak area light for the spill |
| Car headlight | spot 300–800 W, blend 0.3, 5000 K |
With `--use-exposure`, multiply by the returned `practical_scale`.

## Sky texture parameters
- `altitude` (m): higher = darker, bluer sky with less haze. `air_density` scales Rayleigh (blue). `aerosol_density` scales Mie (haze, whiter sky, a bigger glow around the sun). `ozone_density` deepens twilight blue.
- Hazy or polluted day: `aerosol_density` 2–5. Crisp mountain air: `altitude` 2000+, `aerosol_density` 0.3.
- Both scattering models are very bright by default (physical units), so keep them balanced with a sun lamp or exposure. Never crank the strength to 1 and leave it.


----- carried file: references/night-and-moods.md (sha256 662299d09b341c70488a1e934ce07437610c2ad0dddc92bed93b348e94a76442) -----
# Night, blue hour and stylized moods

## Night that reads as night
1. **Contrast, not darkness**: one hard key (moon, high sun lamp angle ≈ 0.5°, crisp shadows) plus pools of warm practicals, with backgrounds falling to silhouette. A uniformly dim, blue image reads as underexposed day.
2. **Color split**: cool ambient/moon (`[0.72, 0.82, 1.0]` or 7000–9000 K) against warm practicals (2000–3000 K). The complementary contrast sells it.
3. **Lower saturation**: compositor Hue/Saturation 0.7–0.85. The eye loses color vision at night (Purkinje shift).
4. **Night sky**: night HDRIs often contain light pollution that ruins rural scenes, so use the procedural dome (`--city-glow 0` for wilderness). The moon disc is not rendered: put a textured plane far away, or use an HDRI with a moon, if it must be visible.
5. **Practicals first in a moonless scene**: windows, street lamps and signs carry the image. Add a little fog (`--fog-visibility 200–500`) so lights bloom and cast visible cones.
6. **Camera**: a real night exposure means a longer shutter (more motion blur), a wider aperture (shallower depth of field) and grain. Keep `render.motion_blur_shutter` at 0.5 or above for moving elements.
7. **Workflow**: turn lights on one at a time. A night scene with ten lights often works with three. Use light groups / light linking (`blender-lighting-lookdev`) to balance them without moving them.

## Blue hour (sun 4–6° below the horizon)
- Sky-only lighting: soft and deep blue, with no shadows. The best moment is when the practicals balance the sky, not overpower it: the script's balance keeps 50 W lamps visible but not blown out.
- Windows and street lights on, a warm/cool split, a long exposure look (smooth water, light trails).

## Golden hour / sunset
- Sun 0–8°: warm key (measured `[1, 0.55, 0.16]` at 6°), long shadows, blue shadow fill from the sky.
- Backlight or rim the subject and let the sun flare (compositor Glare `Fog Glow` or `Streaks`, threshold 1).
- Haze adds depth: `--fog-visibility 2000–5000` with `--fog-color 1 0.85 0.7`.

## Moods (`--mood`)
| Mood | Time and key | Atmosphere | Grade |
|---|---|---|---|
| cyberpunk | moonless; magenta + cyan area rim pair | fog 150 m, 10 m height, magenta city glow | AgX - Punchy, bloom 0.6, saturation 1.1 |
| horror | night; low moon 12°, sickly cyan | fog 35 m hugging the ground (1.5 m) | AgX - High Contrast, saturation 0.55, darker |
| underwater | sun 70° through water | uniform volume 30 m, teal scatter, absorption tint | AgX - Base Contrast, saturation 0.9 |
| desert | sun 45°, hot | warm haze 3000 m | AgX - Medium High Contrast, warm white point |

### Finishing each mood
- **cyberpunk**: wet streets are half the look (`blender-weather-fx` `surface_weather.py --wetness 0.7 --puddles 0.5`). Add emissive neon signs (strength 10–30) with light-linked spill, and rain for drama.
- **horror**: one motivated source (a flickering bulb: keyframe the energy with noise), deep vignettes, fog between the camera and the subject, a desaturated green-cyan cast. Hide the threat in silhouette.
- **underwater**: caustics need either a gobo/projected texture or Cycles caustics, which are slow. The fast fake is an animated Voronoi caustic pattern (W or Mapping driven by `frame`) added as brightness in the ground's shader, or on a gobo plane in front of a spot light. Add floating particles (`precipitation.py --type dust`), god rays from the surface (anisotropy 0.85), and blur the background.
- **desert**: high sun, short shadows, bleached highlights. Add a heat shimmer in comp (`CompositorNodeDisplace` driven by a small animated noise) and dust particles in the air. Use high albedo sand (0.4–0.6 sRGB).

## Grade order (compositor, 5.x API: options are input sockets)
Render Layers → Glare (`Type` "Bloom" / "Fog Glow", `Threshold` 1, `Strength`) → Color Balance (`Type` "White Point", `Input Temperature`) → Hue/Saturation → (Lens Distortion `Dispersion` 0.01–0.03 for a stylized look) → Group Output. `scene.compositing_node_group` holds the tree.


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


----- carried file: scripts/scene_mood.py (sha256 c82cd0a010ac657df727301a89403cc9f5c599bda84349e2e80ed3c2f6d0b134) -----
"""Time-of-day / mood environment in one call: physically measured sky + matching sun or moon lamp,
night sky with stars and city glow, height fog sized from meteorological visibility, exposure
balance, optional stylized mood (accent lights, AgX look, compositor grade).

Everything lives in the ENV_Mood collection / ENV_World / ENV_Grade; re-running replaces it.
Sun color and sun/sky ratio come from Blender 5.2's Multiple Scattering sky, measured per elevation.
Usage:
  blender -b f.blend -P scene_mood.py -- [--time noon|morning|afternoon|golden|sunrise|sunset|
      blue_hour|night|moonless] [--mood none|cyberpunk|horror|underwater|desert]
      [--elevation DEG] [--heading DEG] [--overcast 0-1] [--fog-visibility M] [--fog-height M]
      [--fog-color R G B] [--fog-anisotropy 0.6] [--no-grade] [--use-exposure] [--keep-view]
      [--moon-elevation 35] [--city-glow 0-1] [--stars 0-1] [--save out.blend]
  MCP: import scene_mood; print(scene_mood.run(time="golden", fog_visibility=300))
"""
import math
import os
import sys

import bpy
from mathutils import Vector

sys.path.insert(0, os.path.dirname(__file__))
import _bpyx as bx  # noqa: E402

PREFIX, COLL, WORLD, GRADE = "ENV_", "ENV_Mood", "ENV_World", "ENV_Grade"
K_SKY = 0.0285  # sky model -> scene units: noon sun ~4 W/m2, grey card ~0.18 at exposure 0
LUM = (0.2126, 0.7152, 0.0722)

# Measured in Blender 5.2.2 (Multiple Scattering, altitude 100 m, default densities):
# elevation deg -> horizontal sky irradiance RGB (sun disc off), direct-normal sun irradiance RGB.
SKY_TABLE = [
    (-12, (0.00052, 0.00434, 0.02001), (0, 0, 0)),
    (-9, (0.00134, 0.01087, 0.05), (0, 0, 0)),
    (-6, (0.0056, 0.02903, 0.12731), (0, 0, 0)),
    (-4, (0.04899, 0.08454, 0.27704), (0, 0, 0)),
    (-2, (0.37054, 0.38863, 0.76517), (0, 0, 0)),
    (0, (1.22718, 1.29752, 1.90794), (4.0847, 0.5232, 0.0)),
    (1, (1.72506, 1.96472, 2.74431), (17.8917, 3.9918, 0.0)),
    (2, (2.18728, 2.69088, 3.72502), (33.7886, 10.5753, 0.0666)),
    (4, (2.97495, 4.12061, 5.93637), (61.1676, 27.8893, 4.5117)),
    (6, (3.61373, 5.3837, 8.18156), (81.6948, 45.2236, 12.9207)),
    (10, (4.57352, 7.33074, 11.97798), (108.1851, 72.2033, 32.4792)),
    (15, (5.4053, 8.96377, 15.17675), (126.7271, 93.6768, 53.019)),
    (20, (6.01476, 10.11608, 17.36756), (137.6212, 107.1634, 68.0404)),
    (30, (6.90652, 11.77815, 20.50427), (149.517, 122.6031, 87.2194)),
    (45, (7.84406, 13.52765, 23.82461), (157.6205, 133.5704, 102.1744)),
    (60, (8.48658, 14.73384, 26.12468), (161.3662, 138.7539, 109.6074)),
    (90, (9.00377, 15.70996, 27.99332), (163.7695, 142.0494, 114.3969)),
]

# time: sun elevation (None = night), target grey-card brightness relative to noon
TIMES = {
    "noon": (60, 1.0), "morning": (20, 1.0), "afternoon": (35, 1.0), "golden": (6, 0.85),
    "sunrise": (1, 0.7), "sunset": (1, 0.7), "blue_hour": (-4, 0.35),
    "night": (None, 0.2), "moonless": (None, 0.1),
}
# mood: defaults (explicit arguments win)
MOODS = {
    "none": {},
    "cyberpunk": dict(time="moonless", fog_visibility=150, fog_height=10, fog_color=(0.85, 0.8, 1.0),
                      fog_anisotropy=0.5, city_glow=1.0, glow_color=(0.9, 0.2, 0.6), accents=True,
                      look="AgX - Punchy", saturation=1.1, bloom=0.6, white_point=6500),
    "horror": dict(time="night", moon_elevation=12, moon_color=(0.6, 0.8, 0.85), fog_visibility=35,
                   fog_height=1.5, fog_color=(0.7, 0.78, 0.8), look="AgX - High Contrast",
                   saturation=0.55, bloom=0.15, brightness=0.1, white_point=7500),
    "underwater": dict(time="noon", elevation=70, fog_visibility=30, fog_height=0,
                       fog_color=(0.25, 0.7, 0.75), absorption=(0.1, 0.55, 0.6), fog_anisotropy=0.85,
                       look="AgX - Base Contrast", saturation=0.9, bloom=0.2, brightness=0.4, underwater=True),
    "desert": dict(time="afternoon", elevation=45, fog_visibility=3000, fog_height=0,
                   fog_color=(1.0, 0.82, 0.6), look="AgX - Medium High Contrast", saturation=1.05,
                   bloom=0.1, white_point=5800),
}


def _lerp_table(el):
    el = max(min(el, 90), -12)
    for (e0, s0, d0), (e1, s1, d1) in zip(SKY_TABLE, SKY_TABLE[1:]):
        if e0 <= el <= e1:
            t = (el - e0) / (e1 - e0)
            return ([a + (b - a) * t for a, b in zip(s0, s1)], [a + (b - a) * t for a, b in zip(d0, d1)])
    return list(SKY_TABLE[-1][1]), list(SKY_TABLE[-1][2])


def lum(c):
    return sum(a * b for a, b in zip(c, LUM))


def _sun_dir(el, heading):
    """Direction TO the light. heading 0 = +Y, 90 = +X (matches ShaderNodeTexSky.sun_rotation)."""
    e, h = math.radians(el), math.radians(heading)
    return Vector((math.sin(h) * math.cos(e), math.cos(h) * math.cos(e), math.sin(e)))


def _scene_bounds():
    pts = [o.matrix_world @ Vector(c) for o in bpy.context.scene.objects
           if o.type in {"MESH", "CURVES", "CURVE"} and not o.name.startswith(PREFIX) and o.visible_get()
           for c in o.bound_box]
    if not pts:
        return Vector((-5, -5, 0)), Vector((5, 5, 3))
    lo = Vector((min(p.x for p in pts), min(p.y for p in pts), min(p.z for p in pts)))
    hi = Vector((max(p.x for p in pts), max(p.y for p in pts), max(p.z for p in pts)))
    return lo, hi


def _clear():
    for o in [o for o in bpy.data.objects if o.name.startswith(PREFIX + "Mood_")]:
        data = o.data
        bpy.data.objects.remove(o)
        if data is not None and data.users == 0:
            for coll in (bpy.data.lights, bpy.data.meshes):
                if data.name in coll and coll[data.name] == data:
                    coll.remove(data)
                    break
    for m in [m for m in bpy.data.materials if m.name.startswith(PREFIX + "Mood_")]:
        bpy.data.materials.remove(m)


def _coll():
    col = bpy.data.collections.get(COLL)
    if col is None:
        col = bpy.data.collections.new(COLL)
    if col.name not in bpy.context.scene.collection.children:
        bpy.context.scene.collection.children.link(col)
    return col


def _light(col, name, kind, energy, color, direction=None, loc=None, target=None, **kw):
    ld = bpy.data.lights.new(PREFIX + "Mood_" + name, kind)
    ld.energy, ld.color = energy, color
    for k, v in kw.items():
        setattr(ld, k, v)
    ob = bpy.data.objects.new(PREFIX + "Mood_" + name, ld)
    if direction is not None:  # sun: local -Z points away from the light direction
        ob.rotation_euler = (-direction).to_track_quat("-Z", "Y").to_euler()
    if loc is not None:
        ob.location = loc
        if target is not None:
            ob.rotation_euler = (target - Vector(loc)).to_track_quat("-Z", "Y").to_euler()
    col.objects.link(ob)
    return ob


def _norm(c):
    m = max(c) or 1.0
    return tuple(max(x / m, 0.0) for x in c)


def _math(nt, op, a=None, b=None):
    n = nt.nodes.new("ShaderNodeMath")
    n.operation = op
    for i, v in enumerate((a, b)):
        if v is None:
            continue
        if isinstance(v, (int, float)):
            n.inputs[i].default_value = v
        else:
            nt.links.new(v, n.inputs[i])
    return n.outputs[0]


def _mix_rgb(nt, fac, a, b, blend="MIX"):
    m = nt.nodes.new("ShaderNodeMix")
    m.data_type, m.blend_type = "RGBA", blend
    for sock, v in ((m.inputs[0], fac), (m.inputs[6], a), (m.inputs[7], b)):
        if isinstance(v, (int, float)):
            sock.default_value = v
        elif isinstance(v, tuple):
            sock.default_value = (*v[:3], 1.0)
        else:
            nt.links.new(v, sock)
    return m.outputs[2]


def _world(p, mult):
    """Build ENV_World. Returns horizontal ambient irradiance (luminance, scene units)."""
    w = bpy.data.worlds.get(WORLD) or bpy.data.worlds.new(WORLD)
    w.use_nodes = True
    nt = w.node_tree
    nt.nodes.clear()
    out = nt.nodes.new("ShaderNodeOutputWorld")
    bg = nt.nodes.new("ShaderNodeBackground")
    nt.links.new(bg.outputs[0], out.inputs["Surface"])
    bpy.context.scene.world = w
    ambient = 0.0
    if p["underwater"]:
        col = tuple(c * 0.02 * mult for c in p["fog_color"])
        bg.inputs["Color"].default_value = (*col, 1)
        return math.pi * lum(col)
    if p["elevation"] is not None and p["elevation"] > -12:
        sky = nt.nodes.new("ShaderNodeTexSky")
        bx.set_enum(sky, "sky_type", "MULTIPLE_SCATTERING")
        sky.sun_disc = False  # the sun lamp is the sun (sharp shadows in both engines)
        sky.sun_elevation = math.radians(p["elevation"])
        sky.sun_rotation = math.radians(p["heading"])
        sky_h, _ = _lerp_table(p["elevation"])
        color = sky.outputs["Color"]
        if p["overcast"] > 0:
            oc = p["overcast_rgb"]
            color = _mix_rgb(nt, p["overcast"], color, oc)
            sky_h = [a + (b * math.pi - a) * p["overcast"] for a, b in zip(sky_h, oc)]
        nt.links.new(color, bg.inputs["Color"])
        bg.inputs["Strength"].default_value = K_SKY * mult
        ambient = K_SKY * mult * lum(sky_h)
    else:  # night dome: zenith -> horizon glow, stars for camera rays only
        zen = tuple(c * mult for c in (0.0040, 0.0065, 0.0140))
        tc = nt.nodes.new("ShaderNodeTexCoord")
        sep = nt.nodes.new("ShaderNodeSeparateXYZ")
        nt.links.new(tc.outputs["Generated"], sep.inputs[0])
        z = _math(nt, "MAXIMUM", sep.outputs["Z"], 0.0)
        glow = _math(nt, "EXPONENT", _math(nt, "MULTIPLY", z, -7.0))
        gc = tuple(c * zen[1] * 6 * p["city_glow"] / max(p["glow_color"]) for c in p["glow_color"])
        dome = _mix_rgb(nt, glow, zen, gc)
        if p["stars"] > 0:
            vor = nt.nodes.new("ShaderNodeTexVoronoi")
            vor.inputs["Scale"].default_value = 350.0
            nt.links.new(tc.outputs["Generated"], vor.inputs["Vector"])
            core = _math(nt, "LESS_THAN", vor.outputs["Distance"], 0.045)
            bright = _math(nt, "GREATER_THAN", _math(nt, "POWER", vor.outputs["Color"], 1.0), 1 - 0.35 * p["stars"])
            above = _math(nt, "GREATER_THAN", sep.outputs["Z"], 0.05)
            star = _math(nt, "MULTIPLY", _math(nt, "MULTIPLY", core, bright), above)
            star = _math(nt, "MULTIPLY", star, 1.0 - 0.8 * p["city_glow"])
            lp = nt.nodes.new("ShaderNodeLightPath")
            star = _math(nt, "MULTIPLY", star, lp.outputs["Is Camera Ray"])
            dome = _mix_rgb(nt, star, dome, (2.5, 2.6, 3.0))
        nt.links.new(dome, bg.inputs["Color"])
        ambient = math.pi * lum(zen) * (1 + 0.5 * p["city_glow"])
    if p["fog_visibility"]:  # camera sees the far background through fog
        lp = nt.nodes.new("ShaderNodeLightPath")
        far = 1 - math.exp(-3.912 / p["fog_visibility"] * p["fog_far"])
        fac = _math(nt, "MULTIPLY", lp.outputs["Is Camera Ray"], far)
        link = bg.inputs["Color"].links[0] if bg.inputs["Color"].is_linked else None
        src = link.from_socket if link else tuple(bg.inputs["Color"].default_value)[:3]
        fc = tuple(c * ambient / math.pi / max(bg.inputs["Strength"].default_value, 1e-6) for c in p["fog_color"])
        nt.links.new(_mix_rgb(nt, fac, src, fc), bg.inputs["Color"])
    return ambient


def _fog_box(lo, hi, cam):
    pts = [lo, hi] + ([cam.matrix_world.translation] if cam else [])
    a = Vector((min(v.x for v in pts), min(v.y for v in pts), min(v.z for v in pts)))
    b = Vector((max(v.x for v in pts), max(v.y for v in pts), max(v.z for v in pts)))
    pad = max((b - a).length * 0.25, 2.0)
    return a - Vector((pad, pad, min(pad, 1.0))), b + Vector((pad, pad, pad))


def _transmittance(p, lo, hi, top, el):
    """Fraction of key/sky light reaching subject height through the fog (for exposure metering)."""
    if not p["fog_visibility"]:
        return 1.0
    sigma, z = 3.912 / p["fog_visibility"], lo.z + 0.25 * (hi.z - lo.z)
    s = max(math.sin(math.radians(el)), 0.1)
    if p["fog_height"]:
        h = p["fog_height"]
        depth = sigma * h * (math.exp(-(z - lo.z) / h) - math.exp(-(top - lo.z) / h))
    else:
        depth = sigma * max(top - z, 0.0)
    return max(math.exp(-depth / s), 1 / 16)  # meter at most 4 EV up: fog should still read dense


def _fog(p, col, lo, a, b):
    """Box volume around scene + camera. Density = extinction from visibility (Koschmieder 3.912/V)."""
    sigma = 3.912 / p["fog_visibility"]
    me = bpy.data.meshes.new(PREFIX + "Mood_Fog")
    vs = [(x, y, z) for x in (a.x, b.x) for y in (a.y, b.y) for z in (a.z, b.z)]
    me.from_pydata(vs, [], [(0, 1, 3, 2), (4, 6, 7, 5), (0, 4, 5, 1), (2, 3, 7, 6), (0, 2, 6, 4), (1, 5, 7, 3)])
    ob = bpy.data.objects.new(PREFIX + "Mood_Fog", me)
    col.objects.link(ob)
    ob.display_type = "BOUNDS"
    mat = bpy.data.materials.new(PREFIX + "Mood_Fog")
    me.materials.append(mat)
    nt = mat.node_tree
    nt.nodes.clear()
    out = nt.nodes.new("ShaderNodeOutputMaterial")
    vol = nt.nodes.new("ShaderNodeVolumePrincipled")
    vol.inputs["Color"].default_value = (*p["fog_color"], 1)
    vol.inputs["Anisotropy"].default_value = p["fog_anisotropy"]
    if p.get("absorption"):
        vol.inputs["Absorption Color"].default_value = (*p["absorption"], 1)
    nt.links.new(vol.outputs[0], out.inputs["Volume"])
    if p["fog_height"]:  # exponential height falloff above the ground
        geo = nt.nodes.new("ShaderNodeNewGeometry")
        sep = nt.nodes.new("ShaderNodeSeparateXYZ")
        nt.links.new(geo.outputs["Position"], sep.inputs[0])
        h = _math(nt, "MAXIMUM", _math(nt, "SUBTRACT", sep.outputs["Z"], lo.z), 0.0)
        dens = _math(nt, "MULTIPLY", _math(nt, "EXPONENT", _math(nt, "DIVIDE", h, -p["fog_height"])), sigma)
        nt.links.new(dens, vol.inputs["Density"])
    else:
        vol.inputs["Density"].default_value = sigma
    return ob, sigma, (b - a).length


def _grade(p, ev_to_threshold):
    sc = bpy.context.scene
    cur = sc.compositing_node_group
    if cur is not None and cur.name != GRADE:
        return "kept existing compositor tree"
    ng = bpy.data.node_groups.get(GRADE) or bpy.data.node_groups.new(GRADE, "CompositorNodeTree")
    ng.nodes.clear()
    ng.interface.clear()
    ng.interface.new_socket("Image", in_out="OUTPUT", socket_type="NodeSocketColor")
    rl = ng.nodes.new("CompositorNodeRLayers")
    img = rl.outputs["Image"]
    if p["bloom"] > 0:
        g = ng.nodes.new("CompositorNodeGlare")
        g.inputs["Type"].default_value = "Bloom"
        g.inputs["Quality"].default_value = "High"
        g.inputs["Threshold"].default_value = ev_to_threshold
        g.inputs["Strength"].default_value = p["bloom"]
        g.inputs["Size"].default_value = 0.6
        ng.links.new(img, g.inputs["Image"])
        img = g.outputs["Image"]
    if p["white_point"] != 6500:
        cb = ng.nodes.new("CompositorNodeColorBalance")
        cb.inputs["Type"].default_value = "White Point"
        cb.inputs["Input Temperature"].default_value = p["white_point"]
        ng.links.new(img, cb.inputs["Image"])
        img = cb.outputs["Image"]
    if p["saturation"] != 1.0:
        hs = ng.nodes.new("CompositorNodeHueSat")
        hs.inputs["Saturation"].default_value = p["saturation"]
        ng.links.new(img, hs.inputs["Image"])
        img = hs.outputs["Image"]
    gout = ng.nodes.new("NodeGroupOutput")
    ng.links.new(img, gout.inputs[0])
    sc.compositing_node_group = ng
    sc.render.use_compositing = True
    return GRADE


def run(time=None, mood="none", elevation=None, heading=None, overcast=0.0, fog_visibility=None,
        fog_height=None, fog_color=None, fog_anisotropy=None, grade=True, use_exposure=False,
        keep_view=False, moon_elevation=None, city_glow=None, stars=None, **_):
    if mood not in MOODS:
        raise ValueError(f"mood must be one of {sorted(MOODS)}")
    bx.object_mode()
    md = MOODS[mood]
    p = dict(time="noon", elevation=None, heading=None, overcast=0.0, fog_visibility=None, fog_height=0,
             fog_color=(1, 1, 1), fog_anisotropy=0.6, absorption=None, moon_elevation=35,
             moon_color=None, city_glow=0.0, glow_color=(1.0, 0.45, 0.15), stars=1.0, accents=False,
             look=None, saturation=1.0, bloom=0.0, brightness=None, white_point=6500, underwater=False)
    p.update(md)
    for k, v in dict(time=time, elevation=elevation, heading=heading, fog_visibility=fog_visibility,
                     fog_height=fog_height, fog_color=fog_color, fog_anisotropy=fog_anisotropy,
                     moon_elevation=moon_elevation, city_glow=city_glow, stars=stars).items():
        if v is not None:
            p[k] = tuple(v) if isinstance(v, list) else v
    p["overcast"] = max(0.0, min(1.0, overcast or md.get("overcast", 0.0)))
    if p["time"] not in TIMES:
        raise ValueError(f"time must be one of {sorted(TIMES)}")
    t_el, t_bright = TIMES[p["time"]]
    if p["elevation"] is None:
        p["elevation"] = t_el
    night = p["elevation"] is None or p["elevation"] < -12
    if p["time"] in ("night", "moonless"):
        night, p["elevation"] = True, None
    if p["brightness"] is None:
        p["brightness"] = t_bright * (1 - 0.15 * p["overcast"])
    if night and p["time"] in ("night", "moonless") and mood == "none" and city_glow is None:
        p["city_glow"] = 0.3 if p["time"] == "night" else 0.6
    sc = bpy.context.scene
    cam = sc.camera
    lo, hi = _scene_bounds()
    center = (lo + hi) / 2
    extent = max((hi - lo).length, 1.0)
    if p["heading"] is None:  # side/back light reads form; front light flattens
        yaw = 0.0
        if cam:
            f = cam.matrix_world.to_quaternion() @ Vector((0, 0, -1))
            yaw = math.degrees(math.atan2(f.x, f.y))
        p["heading"] = (yaw + 135.0) % 360
    p["fog_far"] = max(extent * 4, 200.0)
    _clear()
    col = _coll()
    res = {"ok": True, "time": p["time"], "mood": mood, "heading": round(p["heading"], 1)}
    warnings = []

    # key light (sun / moon) in sky-model units, before the brightness multiplier
    key_dir, key_e, key_rgb = None, 0.0, (1, 1, 1)
    if not night and p["elevation"] > 0:
        _, dni = _lerp_table(p["elevation"])
        key_dir = _sun_dir(p["elevation"], p["heading"])
        key_e = K_SKY * lum(dni) * (1 - p["overcast"]) ** 1.5
        key_rgb = _norm(dni)
        sun_angle = math.radians(0.545 + 25 * p["overcast"])
    elif night and p["time"] == "night":
        key_dir = _sun_dir(p["moon_elevation"], (p["heading"] + 40) % 360)
        key_e = 0.3
        key_rgb = p["moon_color"] or (0.72, 0.82, 1.0)  # moonlight reads cool (Purkinje shift)
        sun_angle = math.radians(0.52)
    if p["overcast"] > 0 and not night:
        sky_h, dni = _lerp_table(p["elevation"])
        glob = (lum(sky_h) + lum(dni) * max(math.sin(math.radians(p["elevation"])), 0)) * 0.3
        p["overcast_rgb"] = tuple(c * glob / math.pi for c in (0.95, 0.98, 1.04))
    # balance: grey card under the key + ambient should read at `brightness` x 0.18
    amb0 = _world(p, 1.0)
    fa, fb = _fog_box(lo, hi, cam)
    e_key = 0.0
    if key_dir is not None:  # meter between a ground plane and a wall facing the key
        a = math.asin(key_dir.z)
        e_key = key_e * (math.sin(a) + math.cos(a)) / 2
        e_key *= _transmittance(p, lo, hi, fb.z, math.degrees(a))
    e_ref = max(e_key + amb0 * _transmittance(p, lo, hi, fb.z, 45), 1e-6)
    ev = math.log2(p["brightness"] * math.pi / e_ref)
    mult = 1.0 if use_exposure else 2 ** ev
    _world(p, mult)
    if key_dir is not None and key_e > 1e-6:
        _light(col, "Moon" if night else "Sun", "SUN", key_e * mult, key_rgb, direction=key_dir,
               angle=sun_angle)
        res["key"] = {"light": PREFIX + "Mood_" + ("Moon" if night else "Sun"), "strength": round(key_e * mult, 4),
                      "color": bx.r(list(key_rgb), 3), "elevation": round(math.degrees(math.asin(key_dir.z)), 1)}
    if p["accents"]:  # neon rim pair: magenta / cyan from opposite sides
        d = extent * 0.6
        e_target = p["brightness"] * math.pi * 4  # accents out-shine the ambient
        for nm, side, rgb in (("NeonA", -1, (1.0, 0.1, 0.6)), ("NeonB", 1, (0.1, 0.8, 1.0))):
            loc = center + Vector((side * d, d * 0.3, extent * 0.25))
            _light(col, nm, "AREA", e_target * math.pi * d * d, rgb, loc=loc, target=center,
                   size=extent * 0.3, shape="DISK")
        res["accents"] = 2
    vs = sc.view_settings
    if not keep_view:
        bx.set_enum(vs, "view_transform", "AgX")
        vs.look = p["look"] or "None"
    vs.exposure = round(ev, 2) if use_exposure else 0.0
    res["exposure"] = round(ev, 2)
    res["practical_scale"] = round(2 ** -ev if use_exposure else 1.0, 4)
    res["ambient"] = round(amb0 * mult, 4)
    if p["fog_visibility"]:
        fog, sigma, size = _fog(p, col, lo, fa, fb)
        res["fog"] = {"object": fog.name, "density": round(sigma, 5), "visibility_m": p["fog_visibility"],
                      "height_m": p["fog_height"] or None}
        ee = sc.eevee
        ee.use_volumetric_shadows = True
        ee.volumetric_tile_size = "4"
        ee.volumetric_samples = max(ee.volumetric_samples, 96)
        ee.volumetric_end = max(ee.volumetric_end, size)
        sc.cycles.volume_bounces = max(sc.cycles.volume_bounces, 1)
    if grade and (p["bloom"] or p["saturation"] != 1.0 or p["white_point"] != 6500):
        # bloom threshold is scene-linear (before the view exposure): keep it at display white
        res["grade"] = _grade(p, 2 ** -ev if use_exposure else 1.0)
    if night and p["time"] == "moonless" and not p["accents"]:
        warnings.append("moonless: add practical lights (street/window/neon) as the key")
    if sc.render.engine == "BLENDER_EEVEE" and p["fog_visibility"] and p["fog_visibility"] < 15:
        warnings.append("EEVEE: very dense fog bands at tile size 4; use 2 or Cycles")
    if not cam:
        warnings.append("no scene camera: heading defaulted to 135 deg")
    if warnings:
        res["warnings"] = warnings
    return res


if __name__ == "__main__":
    p = bx.parser(__doc__)
    p.add_argument("--time", default=None, choices=sorted(TIMES))
    p.add_argument("--mood", default="none", choices=sorted(MOODS))
    p.add_argument("--elevation", type=float, default=None)
    p.add_argument("--heading", type=float, default=None)
    p.add_argument("--overcast", type=float, default=0.0)
    p.add_argument("--fog-visibility", type=float, default=None)
    p.add_argument("--fog-height", type=float, default=None)
    p.add_argument("--fog-color", type=float, nargs=3, default=None)
    p.add_argument("--fog-anisotropy", type=float, default=None)
    p.add_argument("--moon-elevation", type=float, default=None)
    p.add_argument("--city-glow", type=float, default=None)
    p.add_argument("--stars", type=float, default=None)
    p.add_argument("--no-grade", dest="grade", action="store_false")
    p.add_argument("--use-exposure", action="store_true")
    p.add_argument("--keep-view", action="store_true")
    p.add_argument("--save", default=None)
    bx.cli(run, p)


