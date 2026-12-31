# The improvement loop

The studio gets better because every pass leaves something behind: a lesson, a score, a
sharper style card. Three nested loops, each cheaper than the one above it.

## Loop A — inside a film (same session)
`verify` → stills at the proof frame → one targeted fix. Max 3 fixes per line of the style
sheet; if the frame still fails, change the line, not the threshold.

## Loop B — after each study (same session, cheap model)
1. Score the five lenses in [ARCHITECT.md](ARCHITECT.md).
2. Write `lessons/<cell>.md` (≤ 10 lines: what the cell promised, what the proof frame did,
   what broke, the one change for next time).
3. Update `experiments.md` (status, score, link to the lesson).
4. If a style card was wrong or thin, fix it in `STYLES.md` in the same commit.

## Loop C — daily sweep (DeepSeek, cheap)
Runs every evening in the `motion-architect` Hermes profile on `deepseek-v4.1-flash`
(opencode-go). No code edits. Reads `experiments.md`, `lessons/`, `studio/loop/STATE.md`
and `git log --since=1.day`. Writes:
- appends new proposed cells to the bottom of `experiments.md` with status `proposed`
  (never edits, reorders or deletes existing rows);
- `studio/loop/PROPOSALS.md` (append-only): up to 3 concrete proposals, each with the cell,
  the predicted failing lens, and the smallest doc diff that would fix it;
- `studio/loop/STATE.md` → replaced with a 12-line snapshot (what moved, what's stuck,
  which lane a model should look at next).

## Loop D — weekly critique (Opus 5.6, strong)
Runs Sunday 18:00 in the same profile on `claude-opus-5-6` (anthropic). It is the only loop
allowed to restructure doctrine:
1. Reads proposals + lessons + registry; accepts/rejects each with a one-line reason.
2. Merges accepted changes into `STYLES.md`, `PURPOSES.md`, `ARCHITECT.md` (keep ids and
   file shape stable; delete stale claims rather than appending).
3. Picks the next 3 cells and sets them `pending` in `experiments.md`.
4. Appends the decision to `studio/loop/LOG.md`.

## Model allocation

| Work | Model | Provider |
|---|---|---|
| Studies, builds, verify/still loops, retros | `deepseek-v4.1-flash` | opencode-go |
| Daily sweep, registry hygiene | `deepseek-v4.1-flash` | opencode-go |
| Hard calls in a study (stuck >2 passes) | `deepseek-v4-pro` | opencode-go |
| Architecture, weekly critique, final taste | `claude-opus-5-6` | anthropic |
| Second opinion when two lanes tie | `glm-5.4`, `qwen3.8-max`, `kimi-k3` | opencode-go |

The strong model is for judgment, not for grinding: if Opus is writing boilerplate, a
cheaper loop should have done it. Keep Opus to ~1–2 calls a week until the $100 lasts;
check spend before a big render.

## Running it

```sh
motion-architect cron list                     # see the two loop jobs
hermes -p motion-architect cron run <id>       # force one pass now
hermes -p motion-architect chat                # work with the architect
```

Today the loop writes to disk only (`--deliver local`); the files live under
`~/.hermes/profiles/motion-architect/cron/output/` and the repo's `studio/loop/`.
Adopt proposals deliberately, in a commit, until the loop has earned trust.

## What "improving" means (the only metrics that count)

- first-pass `verify` CLEAN rate goes up;
- render retries per finished study go down;
- more cells score ≥ 4 on all five lenses;
- style cards get shorter and more specific, never longer and vaguer;
- the next study needs fewer lines of special-case code than the last.
