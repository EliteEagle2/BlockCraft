# Shader Pack Guide (format 1)

A Blockcraft shader pack changes how the Shaders picture looks: the sky, the haze over distant land, the clouds and their
shade, the colors of the finished picture and the glow around bright light. It can't add passes or change how the
world's blocks are drawn (format 1 fills fixed slots only). Blockcraft Shaders, the built-in pack, is written in this
same format.

You pick a pack on the Shaders screen (**Shaders...** in Video Settings). With Shaders set to OFF no pack is read, and
on Fast, which draws no effects, a pack draws nothing.

## 1. Where packs go

- A pack is a folder or a `.zip` in the `shaderpacks` folder of the game folder (`%APPDATA%\.blockcraft\shaderpacks` for
  an installed game). The game makes the folder, with a short `README.txt` and this guide as `GUIDE.txt`, the first time
  you open the pack list or press **Open folder**. `README.txt` is written once (your edits stay); `GUIDE.txt` is the
  game's and is written again whenever the game's guide changes.
- In a zip, `shaderpack.json` sits at the top, or inside one top folder (zipping a folder makes that).
- The pack's id is its folder or zip name (`my_pack`, `My Pack.zip`). It is what options.txt (`blockcraft.shaderPack`) and
  `shaderpack-options.json` remember. `blockcraft_shaders` is Blockcraft Shaders' own id and can't be used.
- Names starting with a dot (`.git`) and a zip's `__MACOSX/` are skipped.

## 2. shaderpack.json

```json
{
  "format": 1,
  "name": "My Pack",
  "description": "Warm evenings and soft clouds.",
  "author": "Me",
  "license": "CC-BY-4.0",
  "icon": "pack.png",
  "features": ["volumetricClouds", "skyScattering"],
  "slots": { "sky": "sky.glsl", "clouds": "clouds/clouds.glsl" },
  "pages": [ { "id": "clouds", "label": "Clouds" } ],
  "options": [ { "id": "soft", "type": "switch", "default": true, "label": "Soft edges", "page": "clouds" } ]
}
```

| Field | Needed | What it is |
|---|---|---|
| `format` | yes | `1`. A pack with a newer format isn't loaded (the game says so). |
| `name` | yes | The name on the list (at most 200 characters, like every text). |
| `description`, `author`, `license` | no | Shown with the pack. (`licence` is read too.) |
| `icon` | no | A `.png` in the pack; a missing one shows the default icon. |
| `features` | no | The Shaders switches the pack draws: `softShadows`, `waterWaves`, `wavingPlants`, `godRays`, `volumetricClouds`, `skyScattering`. A switch a pack doesn't list shows "Not used by this pack". |
| `slots` | yes | Slot name to a file in the pack (section 3). It may be empty: a pack can be options only. |
| `pages`, `options`, `profiles`, `defaultProfile` | no | The pack's Shader Options page (section 4). |

The file may have comments, a trailing comma and a byte order mark. Every problem is named in the log and on the list's
red line; a pack with any problem isn't used.

## 3. Slots

A slot file is GLSL 330 core **without** a `#version` line. The game puts in front of it: `#version 330 core`, its own
defines, `BC_PASS` or `BC_COMPOSITE`, the slot's `BC_SLOT_<NAME>`, the pack's option defines (`BC_OPT_<ID>`) and the
shared header `bc_common.glsl`. A slot a pack leaves out uses Blockcraft Shaders' file.

A slot file has up to two parts:

```glsl
#ifdef BC_PASS
void main() { ... }            // the slot's own pass (sky, haze, clouds, cloudShadow)
#endif
#ifdef BC_COMPOSITE
vec3 bcGrade(vec3 c) { ... }   // functions the game calls from its own programs
#endif
```

| Slot | Kind | What it draws | Writes / defines |
|---|---|---|---|
| `sky` | pass | Sky Scattering's tables, one program per define: `TRANSMITTANCE` (256 x 64), `MULTI_SCATTERING` (32 x 32), `SKY_VIEW` (192 x 108), `SKY_MAP` (512 x 256: the upper half of the sky all the way round, with the clouds in it; reflections read it); and `SKY_DRAW`, the sky drawn into the scene at the start of each Shaders frame, behind everything (with the sun and the moon: in a Shaders frame the game draws no sun or moon sprites, only the stars) | `fragColor` (RGBA16F); `SKY_DRAW` also `fragMask = vec4(0, 0, 0, 1)` |
| `haze` | pass + functions | the aerial-perspective atlas (32 slices of 32 x 32: rgb the light the air adds, a how much of what's behind still shows); and laying it on the picture | `fragColor`; `vec3 bcApplyHaze(vec3 c, vec2 uv)` |
| `clouds` | pass + functions | Volumetric Clouds at half size (rgb light added, a what still shows); and laying them on the picture | `fragColor`; `vec3 bcApplyClouds(vec3 c, vec2 uv)` |
| `cloudShadow` | pass | the cloud shadow map (256 x 256, R8): how much sunlight gets through, seen from the sun | `fragColor.r` |
| `grade` | functions | the tone curve of an HDR frame, before the game's own grade | `vec3 bcGrade(vec3 c)` |
| `bloom` | functions | what of the scene above white feeds the bloom | `vec3 bcOverWhite(vec3 scene, float k)` |
| `water`, `shadowFilter`, `light` | functions | water's look, the shadow filter, the light on the land | reserved: this version doesn't call them yet |

### Inputs (bc_common.glsl)

Every slot: `bcSun` (toward the sun, xyz; w 1 when it is the moon's turn; in a Shaders frame the sun's path leans 28
degrees to the south, so this is the leaned direction), `bcAir` (rain, thunder, sky-storm, daylight, each 0..1), `bcTime`
(the game's ticks, 0..24000: still while the game is paused and never moved by a bed or `/time`; it starts again
every 24000 ticks, so anything that moves with it should come round a whole number of times in 24000 or it jumps once
every 20 minutes), `bcCameraY`, `bcInvViewProj`, `bcSunColor` (the direct light's color, the sun's or the moon's),
`bcSkyColor` (the sky's light on what the sun doesn't reach), `bcMoonLit` (the moon phase's lit share, 0..1), `bcEdge`
(the world's edge: from x to y blocks it should melt into the sky), `bcCloudBottom` (the cloud layer's bottom, world y),
`bcLuma(c)`. A pass also has `vUV` (0..1), `fragColor` (location 0) and `uTexel`.

- sky and haze passes: `uAerial` (slices, slice size), `uTransmittance`, `uMultiScattering`, `uSkyView` (earlier tables;
  the aerial table, `SKY_MAP` and `SKY_DRAW` read the sky-view table).
- `SKY_MAP` also: the clouds' inputs below and `uCloudsIn` (1 when they are bound).
- clouds and cloudShadow passes (and `SKY_MAP`): `uCloudCamera`, `uLayer` (bottom y, thickness, cell size, layout side),
  `uSkyOn`, `uCoverage` (the cloud layout, 1 where a cell holds a cloud; filtered, with mipmaps, so a pack can read it
  blurred), `uNoise` (a 64^3 noise that tiles: red a billowy base, green, blue and alpha cellular detail of rising
  frequency), `uTransmittance`, `uSkyView`.
- clouds pass: `uHistory` (last frame's clouds), `uDepth`, `uPrevViewProj`, `uUpdate` (block side, this frame's pixel,
  history valid), `uHandDepth`, `uFrame` (0..63, for a jitter that moves each frame).
- functions part: `bcCloudsTex`, `bcAerialTex`, `bcAerialLook`, `bcSkyViewTex` (the sky-view table). The game's own
  `uDepth` and `uDepthFx.y` (depths under it are the first-person hand) are there too.

**A sky slot should draw `SKY_DRAW`.** It is the sky the player sees in a Shaders frame. A sky slot that never names
`SKY_DRAW` gets Blockcraft Shaders' own sky drawn instead (from your sky tables), and the log says once: *Shader pack
<id>: its sky slot has no SKY_DRAW part, so Blockcraft Shaders' sky is drawn*. Blockcraft Shaders' `sky.glsl` is
the example; the shortest is `fragColor = vec4(bcSkyColor, 1.0); fragMask = vec4(0.0, 0.0, 0.0, 1.0);`.

**In a Shaders frame** the haze does the distance fog's job (the game's fog is pushed out of reach and its Mist is off),
Fancy's box clouds are hidden while Volumetric Clouds draws, the game's own color grade stands aside for the `grade`
slot, and the wind's gust streaks and the rain's splash sprites aren't drawn.

**Water and the haze.** Water writes no depth, so at a water pixel `bcApplyHaze` finds the bed behind the water, at the
bed's own distance, and only where a bed is drawn. Blockcraft Shaders' open water therefore lays the mist on itself,
toward the sky map's horizon, and covers its pixel whole; the game keeps `bcApplyHaze` off such a pixel. Ice, running
water, water under a roof and the water's fade at the world's edge take `bcApplyHaze` as the land does.

The names in `bc_common.glsl` only change with a new format.

### Includes

`#include "file.glsl"` reads another file of the same pack, next to the including one (`"parts/noise.glsl"` goes down a
folder). Each file is put in once; includes nest at most 8 deep. A path with `..`, a leading `/`, a drive, a backslash or
anything outside printable ASCII is refused.

## 4. Options and the Shader Options page

A pack's options are set by the player on its **Shader Options** page, in both UI themes. Changing a value rebuilds the
pack when the page closes. Values are saved per pack in `shaderpack-options.json` in the game folder.

```json
"pages": [ { "id": "rain", "label": "Rain", "tooltip": "Puddles and splashes." } ],
"options": [
  { "id": "puddles", "type": "switch", "default": true, "label": "Puddles", "page": "rain", "cost": 0.4 },
  { "id": "splash", "type": "slider", "min": 0, "max": 2, "step": 1, "default": 1, "page": "rain", "cost": [0.1, 0.9] },
  { "id": "quality", "type": "choice", "values": ["off", "fast", "fancy"], "default": "fast", "slot": "clouds",
    "cost": [0, 1.5, 3.0] }
],
"profiles": {
  "low": { "puddles": false, "splash": 0, "quality": "off" },
  "medium": {},
  "high": { "splash": 2, "quality": "fancy" },
  "ultra": { "splash": 2, "quality": "fancy" }
},
"defaultProfile": "medium"
```

| Field | What it is |
|---|---|
| `id` | a letter, then letters, digits or `_` (at most 32); unique (case left out) |
| `type` | `switch` (default `true`/`false`), `slider` (`min`, `max`, optional `step`, a number default), `choice` (`values`, the default one of them) |
| `label`, `tooltip` | text, or a key of the pack's own `lang/en_us.json` (and `lang/<language>.json`) |
| `page` | one of `pages`' ids: the sub-page the option sits on (none: the top of the page) |
| `slot` | a slot name: the page shows that slot's measured GPU time as the option's cost, as F3 does |
| `cost` | the estimated GPU milliseconds on the reference card: a switch's on cost (or `[off, on]`), a slider's cost at max (or `[at min, at max]`, a straight line between), a choice's cost per value |

In GLSL each option is a define: a switch `#define BC_OPT_PUDDLES 1` (or 0); a slider `#define BC_OPT_SPLASH 1.0` (always
a float); a choice its index, `#define BC_OPT_QUALITY 1`, plus `#define BC_OPT_QUALITY_FAST` for the chosen value.

**A slider's unit.** The page shows a slider's value as a whole number when it is one. With a key `<label>.value`
in the pack's lang holding `%s` (e.g. `"option.distance.value": "%s blocks"`), the number takes the `%s`'s place:
"128 blocks", "100 %". Without one (or with a plain-text `label`) the bare number shows.

**Profiles.** `low`, `medium`, `high` and `ultra` each set every option (one a profile leaves out keeps its default).
Picking a profile sets them all; changing any option makes the profile Custom, unless the values match a profile again.
With profiles, `defaultProfile` is required and each option's `default` must be its value there (so the defaults are the
default profile). A pack without profiles has no Profile row. The pack's profile "Ultra" is not the Effects preset Ultra.

At most 64 options and 16 pages.

**The Shaders switches** (Volumetric Clouds, Soft Shadows and Sky Scattering in this version) are the game's settings,
not a pack's options, and they live on the Shader Options page too, one place each: Volumetric Clouds on a `clouds` page,
Soft Shadows on `shadows`, Sky Scattering on `sky`. Declare a page with that id and the switch sits there, after your own
options; without one it sits at the top of your page. A switch your `features` don't list shows "Not used by this pack".
Blockcraft Shaders declares these pages.

## 5. Limits

- At most 32 MB and 512 files (counted as they are read; a zip's own sizes aren't trusted); a zip file at most 36 MB with at
  most 4096 entries; at most 4096 files and folders in a pack folder.
- `shaderpack.json` and each `lang/*.json` at most 256 KB.
- The icon a PNG of at most 512 x 512 pixels; a bigger one is left out (the default icon shows).
- Every file but a `.png` is UTF-8 text.
- Nothing in a pack runs but GLSL on the graphics card: no scripts, no file or network access. A link inside a pack
  folder, or a zip entry that would leave the pack, fails the pack.

## 6. When a pack fails

Any of these switches the game to Blockcraft Shaders for the session: a manifest that won't read, a missing slot file, a
newer `format`, a file over the limits or leaving the pack, a compile or link error, a GL error in the pack's first frame.

- The chat says: *Shader pack "<name>" couldn't load, so Blockcraft Shaders is on. Details are in the log.*
- The list shows the first error under the pack.
- Your choice is kept. The pack is marked failed for these exact files, so the next start doesn't try it again; change
  any file, or pick the pack again, to retry.
- If the game closes while a pack is compiling (a driver crash or hang), the next start uses Blockcraft Shaders and says:
  *Blockcraft Shaders was used because the game closed while loading "<name>".*
- A pack that loads but runs under 15 frames a second for 10 seconds asks once: *This shader pack is running slowly.
  Switch to Blockcraft Shaders?* (Yes / Keep). It never switches by itself.

**The log** (`logs/latest.log`) has the full error: the pack, the file and line (`my_pack/sky.glsl:12`) for a manifest or
include problem, or the driver's compile log (`0:41(9): error: ...`) for a compile error. The line numbers of a compile
error count from the top of the put-together program (the header comes first); search for the text of the line.

## 7. Versions

`format` 1 is this guide. A pack with a newer format isn't loaded (the list says so).

## 8. A worked example

A folder `warm_pack` in the `shaderpacks` folder, with two files. It fills the `grade` slot and has one slider on its
Shader Options page.

`warm_pack/shaderpack.json`:

```json
{
  "format": 1,
  "name": "Warm Pack",
  "slots": { "grade": "grade.glsl" },
  "options": [ { "id": "warmth", "type": "slider", "min": 0, "max": 2, "step": 1, "default": 1, "label": "Warmth" } ]
}
```

`warm_pack/grade.glsl`:

```glsl
#ifdef BC_COMPOSITE
vec3 bcGrade(vec3 c) {
    return c * mix(vec3(1.0), vec3(1.05, 1.0, 0.92), BC_OPT_WARMTH);   // 0: no change, 1: a little warmer, 2: warmer
}
#endif
```

Pick "Warm Pack" on the Shaders screen: the picture turns a little warmer. Open **Shader Options...** to change Warmth;
the pack is rebuilt when the page closes.
