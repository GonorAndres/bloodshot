# Compute: this machine vs Colab

This checkout lives on a small Linux box (2 cores, 7 GB RAM). It is a **thinking and
look-dev machine**: authoring, `verify` on the CPU, stills, contact strips, one-second
probes, QA of decoded output. It is not a render farm.

Everything heavy runs on Google Colab through the `colab-gpu` skill (GonorAndres/gonor-skills
→ `skills/colab-gpu/`, attached to the `motion-architect` profile). It opens a machine on the
owner's Google AI Pro plan, runs the job, brings the results back, and the machine closes
itself.

## What goes where

| Work | Where |
|---|---|
| Authoring `.blood`, `verify`, `--stills`, `sheet`, `qa`, decode checks | this machine |
| A study: 1–3 s, 1080p — stills and a short local probe | this machine |
| Full film render, 60 fps, long ranges, the whole batch | Colab (`film` kind) |
| Anything CUDA-only | Colab (`test` kind first, then the batch) |

Rule of thumb from the skill: if this box can finish it in about 5 minutes, do it here.
Otherwise use Colab — opening a machine and moving files costs 2–3 minutes.

## The Colab loop

```sh
G=~/gonor/gonor-skills/skills/colab-gpu/scripts/gpu.sh
$G state                      # look first: what is open, units left, who has the turn
NAME=studio $G open film      # T4 with extra memory first, then L4
NAME=studio $G start '...' result.png   # long work; results come back and the machine closes
NAME=studio $G wait           # follow it (call again while it says it is still running)
```

- The machine closes itself after 20 min without work (60 if results are waiting), or 6 h /
  15 units at most. Still close it yourself when done: `NAME=studio $G close`, then check
  `$G state`.
- Never touch a machine with a name that isn't yours, never buy units, never run your own
  wait loop — the skill's rules are copied from `skills/colab-gpu/SKILL.md`, read them
  before opening anything.
- Push the branch first; Colab clones the fork (`GonorAndres/bloodshot`) and builds there.
  Bring back only the artifacts you need (mp4, png, QA JSON).
- If the account's turn is taken by other work (`open` says so), work locally: `verify` and
  stills don't need a card.
