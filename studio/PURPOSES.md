# Purposes (formats)

A purpose is a contract: length, what carries the idea, how it ends, what delivery requires.
Pick one together with one style lane in [STYLES.md](STYLES.md). The ids (P1…P10) are stable;
the registry in [experiments.md](experiments.md) combines them with styles (`s4-p1`).

Each card answers: **must do**, **length & beats**, **Bloodshot hooks**, **delivery**.

---

## P1 · Title sequence — 15–30 s
- **Must do:** state the title, set the world, escalate rhythm to one arrival; ends on a held frame.
- **Beats:** 4–6 on one `BeatGrid`; each beat a distinct image or type event, not a variation.
- **Hooks:** `BeatGrid`, `Scene.cuts`/`whips`, `TextReveal`, `CinemaGrade`, `MixGraph` cue per cut.
- **Delivery:** 1920×1080 60 fps H.264 `--preset print`; audio mastered once; flash-safe.

## P2 · Ident / bumper — 3–6 s
- **Must do:** one idea lands and ends on the mark. A loopable hold is a plus.
- **Beats:** 2–3: setup, hit, hold (or loop back to frame 0).
- **Hooks:** `Ease.snap`, one `Score` hit, `--loop` lint if it loops.
- **Delivery:** loop-safe when marked; ≤2 flashes/s; no audio required.

## P3 · Title / end card — 2–5 s
- **Must do:** one line of type, perfectly set, on the right background; nothing competes.
- **Beats:** in, hold, out (or hard cut).
- **Hooks:** `SfText`/`TypeStyle.tracking`, `TextReveal`, `Stage.shader` grain or paper texture.
- **Delivery:** 1080p or 1080×1920 vertical variant; legible at thumbnail size.

## P4 · Product / hero film — 10–30 s
- **Must do:** make one object desirable: silhouette, material, a detail only macro shows; end on the hero angle.
- **Beats:** 3–5: hero reveal, macro insert, motion beat, detail, lockup.
- **Hooks:** `Scene3D` light rigs (`aimed_silk`, `softbox`), `Camera3D.photograph`,
  `Material3D` OpenPBR + masks, `--crop`/`--pick` to inspect details.
- **Delivery:** 1080p60; `--set` params make-before-you-buy variants cheap.

## P5 · Craft / brand story — 20–60 s
- **Must do:** a point of view; the material and the light tell the story before any copy.
- **Beats:** 4–6 long-ish beats (2–4 s), one deliberate turn; silence is allowed.
- **Hooks:** `bake_physical_sky`, procedural materials, `Take`/simulation, `Score` sparse.
- **Delivery:** 1080p60; loudness target from `references/sound.md`; picture QA + audio QA.

## P6 · Short film scene — 30–120 s
- **Must do:** a character or camera changes something in one continuous situation.
- **Beats:** a scene has an action, a reaction, a consequence; blocking on a `BeatGrid`.
- **Hooks:** `Rig`/acting/lip-sync (`references/acting.md`), `CameraRig`, `Scene.cuts`,
  `Stage.layer_begin` for movement, sound mix with dialogue bus only if there is dialogue.
- **Delivery:** 1080p30/60; watch every beat at delivery speed before calling it done.

## P7 · Music video segment — 15–30 s
- **Must do:** picture obeys the track; one visual hook repeats and mutates with the music.
- **Beats:** cut on the musical grid; at least one build and one release.
- **Hooks:** `BeatGrid` shared with `Score`, `Ease.whip`, `ShutterMode` streaks, strobe-safe.
- **Delivery:** audio from `Score` or delivered bed; loopable variant optional.

## P8 · Data / story graphic — 10–20 s
- **Must do:** turn numbers or a timeline into motion that teaches one fact; readable labels.
- **Beats:** question, reveal, scale, payoff.
- **Hooks:** `ShapePath`, `TypeStyle`, `Stage.shader` (HatchSpan, OpticalBeam), `BeatGrid`.
- **Delivery:** 1080p30 or 60; check contrast (WCAG 2.3.1 in `references/qa.md`); never distort scale.

## P9 · Ambient / social loop — 4–8 s
- **Must do:** a seamless loop: last frame flows into first, no dead moment.
- **Beats:** continuous motion around a cycle; no intro/outro.
- **Hooks:** `--loop` lint, `Score.bounce_loop` if audio, deterministic pure frame function.
- **Delivery:** 1080×1080 or 1080×1920; `--loop` check passes; ≤2 flashes/s.

## P10 · Explainer / technical demo — 20–60 s
- **Must do:** "how it works" or "this exists": one idea per beat, labels that can be read,
  a neutral look that makes the point the subject.
- **Beats:** problem, mechanism, proof, takeaway (or feature 1/2/3).
- **Hooks:** `studio_neutral` (S1/S7), `Stage.shader` callouts, `SfText`, `Stage.surface`,
  `./scripts/bloodshot verify` output as the honest proof.
- **Delivery:** 1080p30/60; vertical cut for social; silence unless the brief asks for sound.

---

### Choosing a cell

The registry already marks a few `pending` cells (e.g. `s4-p1`, `s1-p2`, `s11-p10`). Prefer a
pending cell where **style adds the most to the format**; don't repeat a finished cell unless
you are testing a new style sheet line.
