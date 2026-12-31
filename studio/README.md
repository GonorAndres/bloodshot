# Studio: the Visual Motion Architect harness

This folder is the working brain of the **motion-architect** agent (a Hermes profile that
drives this fork). It turns Bloodshot from "an engine that can make films" into a studio
that deliberately explores styles and formats, keeps score of what works, and improves
itself every session.

| File | Why it exists |
|---|---|
| [ARCHITECT.md](ARCHITECT.md) | The role, the three-layer design method, the per-film flow and the rules |
| [STYLES.md](STYLES.md) | Style lanes: visual grammars with their Bloodshot recipe |
| [PURPOSES.md](PURPOSES.md) | Formats: what a title, ident, product film, etc. must do |
| [LOOP.md](LOOP.md) | The improvement loop: retros, sweeps, who reviews with what model |
| [COMPUTE.md](COMPUTE.md) | Local vs Colab: what runs on this box, what runs on a GPU via the `colab-gpu` skill |
| [experiments.md](experiments.md) | Registry of style × purpose cells: pending / done / rejected |
| [lessons/](lessons/) | One short post-mortem per completed study |
| [loop/](loop/) | State and proposals written by the automated loop |

Nothing here changes the repository rules in [AGENTS.md](../AGENTS.md): all executable
work is Blood, and `./scripts/bloodshot check` stays the gate.
