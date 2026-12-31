# Style lanes

A lane is a **visual grammar**, not a look preset: palette, grade, light, material, camera,
motion, type and sound chosen together. Each card lists the Bloodshot owners to start from
(read their `///` contracts and the matching reference in `skills/bloodshot/references/`).
Write the six-line style sheet from the card before opening a `.blood` file.

Grades are `CinemaGrade` presets (`studio_neutral`, `apple_dark`, `crimson_halation`,
`editorial_print`) unless noted: `stage.set_cinema_grade(...)`, `CanvasSpec { deep: true }`.

---

## S1 · Studio Neutral — "the product is the truth"
- **Promise:** calibrated, honest, expensive-looking. Nothing stylised, everything deliberate.
- **Sheet:** neutral grey/white sweep · AgX `studio_neutral` · softbox key + bounce fill + thin rim
  · OpenPBR with real roughness variation · 50–85 mm macro, shallow DOF, slow dolly · motion only
  from the object or the light · type: one small caption line, never decorative · sound: silence
  or a single low tick on contact.
- **Bloodshot start:** `Scene3D.softbox` / `Scene3D.aimed_silk`, `Camera3D.photograph`,
  `Material3D` (+ `weather` maps), `Stage.set_cinema_grade(studio_neutral)`, `Trace3D` with
  `bounces ≥ 8`. See `references/lighting.md`, `materials.md`, `camera.md`.
- **Best for:** P4 product film, P2 ident, P10 explainer proof shots, packaging.

## S2 · Apple Dark — "gloss in the void"
- **Promise:** dark stage, glass and rim light, one hero object catching a clean key.
- **Sheet:** near-black void · `apple_dark` · one large soft key high side, hard rim, negative
  fill · glass/anodised metal · 35–50 mm, gentle parallax · eased glides with a held ending
  · type: tight tracking, white, one weight · sound: one deep impact + short reverb tail.
- **Bloodshot start:** `CinemaGrade.apple_dark`, `Stage.surface(.glass)`, `Stage.shader`
  (`OpticalBeam`), `CameraRig`, `Ease.snap/whip`. See `references/graphics.md`, `grade.md`.
- **Best for:** P2 launch ident, P4 product reveal, P9 ambient loop.

## S3 · Crimson Halation — "analog night"
- **Promise:** night, practicals, red bloom on highlights; the frame feels shot, not built.
- **Sheet:** deep teal shadows + amber practicals · `crimson_halation` · backlit wet street /
  neon sign · hair and skin under warm practicals · 35 mm at f/1.4, handheld breathing
  · small weight shifts, one whip · type: condensed caps, off-centre · sound: city bed you
  barely hear, one clear cue.
- **Bloodshot start:** `CinemaGrade.crimson_halation`, `Trace3D.fog`, emissive strips as
  practicals, `Material3D` wet mask, `Camera3D` with DOF, shutter 180°. See
  `references/lighting.md`, `grade.md`.
- **Best for:** P6 short film, P7 music video segment, P1 title sequence.

## S4 · Editorial Print — "type is the picture"
- **Promise:** the confidence of a magazine spread: paper, type and one object at the right size.
- **Sheet:** off-white paper with visible tooth · `editorial_print` · flat soft daylight, no
  specular · matte ink/paper/cloth materials · locked frame with slow push · hard cuts on
  beats, type set with intent (tracking, one accent colour) · sound: dry, no sweetening.
- **Bloodshot start:** `CinemaGrade.editorial_print`, `Stage.surface(.sculpted/.brushed)`,
  `SfText`/`TypeStyle.tracking`, `TextReveal`, `Scene.cuts`. See `references/graphics.md`,
  `type-effects.md`.
- **Best for:** P1 title, P8 data/story graphic, P3 end card, editorial explainer.

## S5 · Ceramic Atelier — "slow craft"
- **Promise:** daylight on clay, linen and stone; hands have been here.
- **Sheet:** warm sand/off-white gradient · `studio_neutral` with soft contrast · window light
  through a scrim, long soft shadows · glazed ceramic, linen, raw stone (procedural PBR)
  · 85–100 mm macro, shallow DOF, locked tripod · only the object turns, once, slowly
  · type: thin serif caption · sound: quiet room tone allowed (if the brief says so).
- **Bloodshot start:** `Scene3D.aimed_silk` + `bake_physical_sky`, `Material3D.weather`
  mottle, `Geometry` lathe/sweep, `Camera3D.f_stop`. See `references/materials.md`,
  `geometry.md`.
- **Best for:** P5 craft film, P4 macro product, P9 ambient loop.

## S6 · Brutalist Concrete — "monument, geometry, one sun"
- **Promise:** scale without people: hard edges, deep shadow, a single sun that moves.
- **Sheet:** concrete grey + sky · AgX `studio_neutral` pushed contrast · one hard sun,
  strong bounce from a big card · concrete/steel, triplanar weathering · 28–40 mm, long
  straight pans · slow dolly or a clean whip between two frames · type: grid-locked grotesk
  · sound: low drone, one metallic hit.
- **Bloodshot start:** `Mesh3D.beveled`/`creased_normals`, `Trace3D.hdri(daylight)`,
  `Material3D.triplanar_scale`, `Weathering`, `CameraRig`. See `references/geometry.md`,
  `lighting.md`.
- **Best for:** P5 brand story, P1 title backdrop, P9 loop.

## S7 · Ink & Paper — "2D with a hand"
- **Promise:** flat graphic layers, halftone/ink textures, a diagram you'd frame.
- **Sheet:** 2–3 ink colours on paper · `editorial_print` · fully graphic (no 3D light)
  · paper grain, riso misregistration, strokes · locked camera; staggered layer motion
  · `Stage` layers with masks/mattes, `ShapePath`, `TypeStyle` · sound: pen scratch/tick
  per beat, then silence.
- **Bloodshot start:** `Stage.layer_begin/layer_end`, `Stage.place_bleed`, `TextReveal`,
  `ShapePath` — see `references/graphics.md`, `type-effects.md`.
- **Best for:** P10 explainer, P8 data graphic, P1 title, P2 ident.

## S8 · Liquid Chrome — "metal, liquid, strobe"
- **Promise:** HDR chrome and a liquid form catching a studio softbox; one strobe beat.
- **Sheet:** black studio + white reflections · `apple_dark` · long softboxes as big
  rectangles in reflection · liquid metal + thin-film material · 50 mm, fast orbit, shutter
  blur · `Simulation` splash / `Mesh3D` morph on the beat · type: none (or one tiny mark)
  · sound: short metallic swells on the beat.
- **Bloodshot start:** `Material3D` metal + dispersion, `Trace3D.hdri(studio)`, `liquid.md`
  sims, `Ease.whip`. See `references/materials.md`, `liquid.md`.
- **Best for:** P2 ident, P9 loop, P4 product hero.

## S9 · Deep Water — "bioluminescence in the dark"
- **Promise:** darkness that glows: particles, fog, one cold light source.
- **Sheet:** ink blue/black · AgX `studio_neutral` low key · emissive points + volumetric fog
  · murky glass/water · 35 mm, slow drift, floating camera · particles rise with ease
  · type: thin spaced caps · sound: sub pulse, filtered noise.
- **Bloodshot start:** `Medium/Phase/Vol3D`, `Trace3D.fog`, particle emitters
  (`references/simulation.md`), `SphereCloud3D`, `Volume`. See `references/lighting.md`.
- **Best for:** P9 ambient loop, P7 music video, P1 title.

## S10 · Super 8 — "a memory that was shot"
- **Promise:** gate weave, grain, light leak and warm color; documentary intimacy.
- **Sheet:** warm highlights, green-brown shadows · `crimson_halation` softened ·
  available light, one on-camera source · fabric, wood, skin · handheld with imperfect framing
  · slow drift, jump cuts between moments, grain always · type: handwritten-ish caption
  · sound: camera hum + location noise if the brief asks.
- **Bloodshot start:** `Stage.shader` grain/leak overlay, `Camera3D` handheld offset curves,
  `CinemaGrade.crimson_halation`, `BLOODSHOT_SPP` lowering for grain. See `references/grade.md`.
- **Best for:** P6 short film, P7 music video, P9 loop.

## S11 · Swiss Grid — "type, grid, snap"
- **Promise:** international-style clarity: grid, heavy neutrals + one signal colour, snappy.
- **Sheet:** white/black + signal red or yellow · `editorial_print` · flat graphic light
  · paper/flat ink · locked frame; motion is pure timing (cuts, snaps, wipes) · grid-locked
  grotesk, big numerals · sound: click/ticks exactly on the cut.
- **Bloodshot start:** `BeatGrid`, `Ease.snap()`, `TextReveal`, `Stage.layer_*`,
  `Scene.cuts/whips` — `references/direction.md`, `graphics.md`.
- **Best for:** P2 ident/bumper, P8 data story, P1 title, P10 explainer.

## S12 · Fire & Smoke — "one practical element, backlit"
- **Promise:** embers and smoke against black; the only motion is the element itself.
- **Sheet:** black + ember orange · `studio_neutral` high contrast · hard backlight through
  smoke · soot/stone/charred wood · 50 mm macro, locked or tiny push · simulation drives
  the frame, easing is physical · type: none · sound: crackle synced to ember pops.
- **Bloodshot start:** `simulation.md` plume/ember studies, `Trace3D` with a spot through
  fog, `Score` hit sync. See `references/simulation.md`, `sound.md`.
- **Best for:** P7 music video, P4 product (heat/energy), P9 loop.

---

### Adding a lane

A new lane enters `experiments.md` as `pending`, produces one study, and only then earns a
card here. Copy an existing card's shape; keep the six lines; cite the owners you used.
