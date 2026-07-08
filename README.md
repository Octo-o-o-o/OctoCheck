# OctoCheck

**A battle-tested Claude Code skill for end-to-end product health checks: panoramic review → multi-round falsification → blockers/redundancy/simplification → actionable roadmap → adversarial review → implementation handoff.**

[中文文档 / Chinese README](README.zh-CN.md)

## What is this?

OctoCheck turns "please review my whole project" into a disciplined seven-phase pipeline. It was distilled from a real engagement: a 7-round, multi-day deep check of a mature Electron desktop product (14 modules, ~150k LOC) that produced 26 verified documents, a 5-phase implementation package, and survived two independent adversarial reviews.

Unlike a one-shot code audit, OctoCheck is **product-level** (user journeys, claims-vs-reality, IA health) and **evidence-driven** (every claim carries `file:line` or command output; four evidence types are required before conclusions become final: static code, static falsification, build/runtime artifacts, and **organizational decision records**).

## Why it exists

Three failure modes plague AI-driven project reviews, and this skill is built to defeat each one:

1. **Explorer agents hallucinate UI from i18n keys and stale comments.** → A dedicated falsification round attacks every high-impact claim with a "prove it wrong" mandate. (In our reference run, ~100 verdicts caught 12 corrections and 2 refutations that would have poisoned the roadmap.)
2. **Plans say "reuse the existing channel" when no channel exists.** → The "mechanism exists ≠ channel ready" iron rule: every "reuse X" requires evidence of both producer and consumer.
3. **Implementation sessions inherit vague specs and over-report success.** → Specs are written to weaker-model granularity, double-track adversarially reviewed (Claude + a second model with **bounded** serial tasks), and handed off with a coordinate-verification-first prompt plus honest-reporting requirements.

## The seven phases

| Phase | What happens | Output |
| --- | --- | --- |
| 1. Recon & fan-out | Self-recon (registries, claims layer, code-size/git-heat signals) + 10-14 parallel explorer agents with a unified dossier template | `00-PLAN`, structure & journey docs, `modules/*.md`, J-numbered friction list |
| 2. Falsification | 3-4 falsifier agents attack contradictions, 🔴 claims, absolute statements; you adjudicate to code level | `verification-log` with corrections written back in place |
| 3. Cross-evidence | Meta-reflection (6 gap dimensions) → build-artifact checks, runtime UI walkthrough, **real-device walkthrough** (Electron main process via `_electron.launch`; mobile via adb/hdc/devicectl), scale measurement | supplementary verification docs, RD findings |
| 4. Three questions | Blocker-hunter agent (placeholder traps, upgrade-path failures, data loss) + redundancy inventory agent (baseline-diffed) + **radical simplification proposal you write yourself** | facts doc + judgment doc (D0-D3 graded, with counter-arguments) |
| 5. Roadmap & specs | Ordering principles first, stage-based roadmap with coverage reconciliation and red-team self-defense, then implementation-grade specs | roadmap + impl specs |
| 6. Adversarial review | Claude track (mechanism-assumption killer) + second-model track (**bounded, serial** tasks — unbounded ones stall for hours) | all findings dispatched, C-level zeroed |
| 7. Handoff | Self-contained IMPL-PROMPT: coordinate verification first, red lines as decidable assertions, vertical-slice phases, checkpoints, honest-reporting readback | one-line launch command for a fresh session |

## Install

```bash
# As a personal Claude Code skill (available in all projects)
git clone https://github.com/Octo-o-o-o/OctoCheck ~/.claude/skills/octocheck
```

Then in Claude Code, either let it auto-trigger ("do a complete health check of this project", "find everything that's broken, redundant or removable") or invoke `/octocheck` directly.

## Layout

```
OctoCheck/
├── SKILL.md                          # Master controller (7-phase pipeline + iron rules)
└── references/
    ├── 01-recon-and-fanout.md        # Phase 1 playbook + explorer agent prompt template
    ├── 02-falsification.md           # Phase 2 playbook + falsifier prompt + dead-code disproof checklist
    ├── 03-runtime-verification.md    # Build/runtime/real-device recipes (Electron CDP, adb/hdc/devicectl)
    ├── 04-three-questions.md         # Blockers / redundancy / radical simplification playbooks
    ├── 05-roadmap-and-specs.md       # Ordering principles + spec-writing error checklist
    ├── 06-adversarial-review.md      # Double-track review, bounded-task iron rule
    ├── 07-impl-handoff.md            # IMPL-PROMPT structure and polish checklist
    └── pitfalls.md                   # 25 field-tested pitfalls with mitigations
```

## Design notes

- **Progressive disclosure**: SKILL.md stays lean; phase playbooks load only when that phase runs.
- **Written for weaker models too**: verbatim prompt templates, ❌/✅ pitfall pairs, decidable acceptance criteria, numbered traceability (J/S/H/RD/D/G) across every document.
- **Honesty as a hard constraint**: unverified = `⚠️ unverified`; scope not covered = declared; agent self-reports are never trusted without evidence.

## License

MIT — see [LICENSE](LICENSE).
