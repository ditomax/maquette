# maquette

**From idea to clickable model — seven markdown skills, one command.**

Version: see `VERSION` · September 2026 · https://github.com/ditomax/maquette

**Disclaimer:** the skill suite is a set of guidelines — whoever runs it is responsible for inputs, outputs and decisions. See [`DISCLAIMER.md`](DISCLAIMER.md).

For users, `START.md` is enough — three steps, no installation. Conversation and output files follow the user's language; headings in the templates stay in English.

## For agents

If you are reading this from a link and have no local copy yet:

1. Get one — `git clone https://github.com/ditomax/maquette` or unzip the latest release from https://github.com/ditomax/maquette/releases — into a project folder **on the user's computer** that the user chooses and can see and open (default: `./maquette` next to their other work) — never only into your own sandbox or a temporary copy the user cannot see; if you cannot write there, tell the user which step to do themselves. That download is the only network access; the "no network" rule in `AGENTS.md` applies from then on.
2. Work from inside that folder and read its `AGENTS.md`. Do not act as the Director from this README — the rules live in `RULES.md` and `skills/`.
3. Layout: standalone (this folder as is) unless the user has a project with a `planning/` folder — then the suite belongs at `planning/suite/maquette/` and `planning/AGENTS.md` is the entry point, not this file. That `planning/` form is produced by [skill-suite-setup](https://github.com/ditomax/skill-suite-setup) (see *The suite*), never assembled by hand.
4. A clone gives updates via `git pull`; the user's work in `maquettes/` is ignored by git, so nothing of it is ever committed to a clone. `hooks/` and `guard.py` are for skillset developers — ignore them.

## What is a maquette?

A maquette (French, "ma-KET") is the model architects build before they build: small, tangible, made of cardboard — not the building, but exact enough to walk around it, check proportions and decide with the client whether and how to proceed. Here the maquette is the clickable prototype of a software idea: not a product, but a model on which you grasp the idea and decide about the real build. It is valuable precisely because it is cheap and provisional.

## How it works

The user types **start** and afterwards only **next**, **redo** or **stop**. A Director skill reads the maquette folder, says where things stand, and calls the next of six stages:

| Stage | "Team member" | Result | Minutes (workshop) |
| --- | --- | --- | --- |
| 1 sparring | sparring partner | `10-seed.md` — idea sharpened, scope, three directions, one chosen, demo walked through screen by screen | 15 |
| 2 plan-board | review board | `20-plan.md` — requirements grilled along the walk-through, edge cases decided, slices, approval | 20 |
| 3 design-3 | designer | `30-design.md` + three HTML variants + comparison page | 15 |
| 4 build | build team | `40-build.md` + `vcode/` — slice by slice | 60 |
| 5 harden | quality checker | `50-harden.md` — findings, fixes within budget, demo-readiness | 20 |
| 6 brief | chronicler | `60-brief.md` — demo script, can/cannot, retrofit seed | 10 |

Finished results look like `examples/10-seed.md` and `examples/60-brief.md` (fictitious company). Every stage reads exactly one input file and writes exactly one result file. All results live in **one folder per maquette**, carry frontmatter and follow write rules that stop agents from overwriting each other (see `RULES.md`). The folder is the state — there is nothing outside it.

maquette is the middle of the three-part suite — **idea → maquette → build** — and talks to its neighbours through two files (see *Contracts*).

## The suite

| Repo | What it does |
| --- | --- |
| [idea](https://github.com/ditomax/idea) | vague wish → ranked shortlist (`10-shortlist.md`, contract H1) — or, for a fixed project, a prioritised requirement register (`10-register.md`, contract register/1) |
| [maquette](https://github.com/ditomax/maquette) — this repo | one shortlist entry or one register → clickable model and brief (`60-brief.md`, contract H2) |
| [build](https://github.com/ditomax/build) | brief → product, with concept documents as the source of truth |
| [skill-suite-setup](https://github.com/ditomax/skill-suite-setup) | puts the three into one project folder (`planning/`) with a profile and a single entry point that knows which skillset is up; builds customer-specific versions |

Each skillset works on its own. Anyone who wants more than one of them, or a customer-specific version, gets the `planning/` form from [skill-suite-setup](https://github.com/ditomax/skill-suite-setup) instead of standalone folders side by side.

**Secrets stay out.** A prototype reads any key it needs from a git-ignored `vcode/.env`; with git, maquette checks the repository's ignore rules and offers a pre-commit guard with gitleaks (shared with build, `templates/repo-hygiene.md`).

## Contracts

- **In — H1.** `10-shortlist.md` (contract `H1`) from the idea skillset (idea-collect, idea-evaluate): the Director proposes the entry the committee chose for the next maquette (or lists the entries), the user confirms or picks exactly one, and stage 1 prefills from it.
- **In — register/1.** `10-register.md` from idea's focus track (idea-focus-review): one fixed project, so no pick. Stage 1 prefills from the register (demo focus, K.o. conditions as guardrails, open questions); the plan and the brief carry a **coverage table** — every requirement `R-<n>` is shown, faked, not shown (later) or out, with a reason; requirements the maquette discovers get their own numbers `R-M<n>`. Nothing drops silently. A newer register version is noticed and taken over as a delta.
- **Out — H2.** `60-brief.md` (contract `H2`) — the handover to the build skillset, which turns the clickable model into a product. Since H2/3 it carries the register with its final coverage, so build can trace every requirement.
- Both seams are optional: without a shortlist or register, stage 1 starts from an idea in prose, an idea card or a concept sketch; without build, the brief is still the honest record of what the maquette proved.

**Compatibility.** In: `10-register.md` contract `register/1` from idea ≥ 0.3.0; `10-shortlist.md` contract `H1/2` from idea ≥ 0.2.0 (Maquette order, umbrella variants), `H1/1` from idea ≥ 0.1.0. Out: `60-brief.md` contract `H2/3`, read by build ≥ 0.2.0 (H2/2 plus the register with its coverage; maquette ≤ 0.6 wrote `H2/2`, which build 0.2 still reads). Version triples tested together: [skill-suite-setup/compat.md](https://github.com/ditomax/skill-suite-setup/blob/main/compat.md). Changes: `CHANGELOG.md`.

## Structure

```
maquette/
  START.md             three steps for the human
  AGENTS.md            entry point for Codex — turns the agent into the Director
  CLAUDE.md            the same for Claude
  VERSION
  README.md            this file
  RULES.md             shared rules for all stages — frontmatter, write rules, conversation rules
  QUESTIONS.md         every question the skillset asks, with stable IDs — the tailoring surface for profiles
  CHANGELOG.md         what changed per version
  hooks/               pre-commit guard for development clones (see Release)
  ATTRIBUTION.md       adopted ideas and their origin
  LICENSES/            third-party license texts
  profile/             optional customer-specific constraints (empty = core defaults)
  examples/            fictitious finished results — a seed and a brief (Example GmbH)
  maquettes/           the users' work, one subfolder per maquette (not in the repo)
  templates/           one template per result file (binding content definition)
  checklists/          ui-ux.md — flow efficiency, states and three accessibility basics (plan-board, design-3, harden)
  skills/
    maquette/          Director
    maquette-sparring/
    maquette-plan-board/
    maquette-design-3/
    maquette-build/
    maquette-harden/
    maquette-brief/
```

## Inside a project

The workspace above is the standalone form. Inside a project folder the same suite is copied to `planning/suite/maquette/` (read-only), the maquettes live in `planning/maquette/`, the profile in `planning/profile/`, and the shortlist or register in `planning/idea/` (`10-shortlist.md`, `10-register.md`). Product code lives outside `planning/`; the prototype code stays in each maquette's `vcode/`, frozen after the brief. The Director recognises the layout by the `planning/` folder — nothing to configure.

## Distribution and installation

This folder is the **workspace** — repo and ZIP share the same structure. Users download the ZIP of a release, unzip it, open the folder in their AI app and type "start" (instructions in `START.md`). `AGENTS.md` (Codex) and `CLAUDE.md` (Claude) are read automatically when the folder opens and turn the agent into the Director — nothing to install, no symlinks, no global skill folders.

Developers who want the skills globally can additionally:

```
ln -s "$PWD/skills/"maquette* ~/.codex/skills/      # or ~/.claude/skills/
```

**Chat tools without folder access** (plain ChatGPT, Le Chat, Perplexity): not supported here — unlike idea's collect stage, every maquette stage (sparring through build) needs folder access.

No dependencies, no setup script, no network access, no telemetry. `maquettes/` is excluded from the repo via `.gitignore` — users' work never lands in the public repository.

## Profiles

Customer-specific variants (restricted topics, IT constraints, standards, corporate design, the customer's own review process, questions skipped or added) do not fork this repo. They live in a `profile/` folder the Director reads at start; a profile may restrict, never loosen. The format is specified in [skill-suite-setup/PROFILE.md](https://github.com/ditomax/skill-suite-setup/blob/main/PROFILE.md); a minimal example is in `profile/README.md`. `QUESTIONS.md` lists every question the skillset asks, with stable IDs — read it before a session, and use the IDs in a profile to skip or add questions.

## Modes

- **workshop** (default): half a day, goal is a demo. Forcing questions Q1–Q4, grilling 10 minutes, slices S1–S3, fix budget 10 (with git) / 5 (without).
- **discovery**: two to three days, goal is a robust prototype plus a complete retrofit seed. Q1–Q6, grilling 30 minutes, all slices, double fix budget.

## Language

All skill text, template headings, frontmatter keys and status values are English. The conversation follows the user's language (German → informal "du"). The result files are written in the language recorded as `language` in `00-maquette.md`, resolved by the Director at start; the template's section headings stay English so completeness can be checked.

## Git

Optional, in the standalone form and inside a project alike. Skills never create a repository; if one exists, a commit marks a frozen state (a stage `done`, a slice, a fix) and nothing else — the policy is in `RULES.md` §6. Without a repository nothing is committed and the fix budget is the smaller one (see *Modes*).

## Release

Development clones activate the customer-data guard once: `git config core.hooksPath hooks` (the hook calls `guard.py` from the sibling `skill-suite-setup` repo and blocks commits that carry customer markers). Release ZIPs are built with `skill-suite-setup/release.py`, which ships only git-tracked, allowlisted, guard-clean files.

Repository: https://github.com/ditomax/maquette — releases at https://github.com/ditomax/maquette/releases.

New version: bump `VERSION`, tag `vX.Y.Z`, GitHub release with the folder attached as `maquette-vX.Y.Z.zip`. Users update by downloading the new folder and copying their `maquettes/` (and `profile/`) across.

## Origin

The stages combine our own skills (idea-work, ki-ideenfindung, konzeptskizze, Concept Authoring Manifest, CLAUDE.local.md) with ideas from gstack (Garry Tan, MIT): forcing questions and premise challenge, review board with roles, three divergent design variants, confidence-calibrated review, one commit per fix with revert on regression. Method was adopted, not code.

## License

gstack is © 2026 Garry Tan under the MIT License; the full text is in `LICENSES/gstack-MIT.txt` and in `ATTRIBUTION.md`, which also lists exactly which method went into which stage. maquette itself is © 2026 Dietmar Millinger and also released under the MIT License (`LICENSE`).
