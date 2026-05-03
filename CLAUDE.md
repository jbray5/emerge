# Emerge — Project Brief for Claude Code

## What this is

Emerge is an open-source computational protein design platform. It orchestrates
RFdiffusion → ProteinMPNN → Boltz-2 to design and rank de novo protein binders
against therapeutic targets, with first-class visualization (ChimeraX, Blender +
Molecular Nodes, Mol*).

Built by Justin Ray (@jbray5). Public from day one. MIT licensed.

The aesthetic thesis: emergence. Bottom-up coherence. Stunning visuals are not
optional — they are part of the artifact.

## Who is working on this

Justin: VP of Data & Engineering at a healthcare consulting firm, molecular
biology training (master's + 4 years of a PhD in plant pathology / receptor-like
kinases), full-stack Python/React/Postgres, fluent in Claude Code. Direct,
opinionated, structured. No fluff. ROI/leverage > scalability > complexity cost
> control > speed to value.

## Architecture

### Hybrid inference (THE key design decision)

The desktop GTX 1080 (8GB Pascal, no bf16, no FlashAttention) cannot run
RFdiffusion or Boltz-2 practically. The Legion RTX 4060 (8GB Ada) can run
RFdiffusion and ProteinMPNN but is tight for Boltz-2.

Therefore: ALL inference goes through `emerge.backends.InferenceBackend`. Two
implementations:
- `LocalBackend` — runs on whatever GPU is available (Legion mostly)
- `RunPodBackend` — rents H100/A100 by the hour for serious runs

Pipeline code MUST NOT call models directly. It MUST go through a backend.
This is non-negotiable architecture.

### The pipeline

1. **Design** (`emerge.pipeline.design`): RFdiffusion generates backbones →
   ProteinMPNN designs sequences. Inputs: target PDB, hot-spot residues, design
   parameters. Outputs: N candidate sequences with predicted structures.
2. **Score** (`emerge.pipeline.score`): Boltz-2 predicts binding affinity for
   each candidate against the target. Outputs: ranked list with pKd estimates.
3. **Validate** (`emerge.pipeline.validate`): AF2 or Boltz-2 structure recheck
   on top candidates to filter false positives.
4. **Visualize** (`emerge.viz`): every run produces both working visuals
   (ChimeraX) and hero renders (Blender + Molecular Nodes).

### Tech stack — pinned

- Python 3.11 (RFdiffusion + Boltz-2 compatibility sweet spot — DO NOT bump
  without checking both)
- uv for package management (NOT pip directly, NOT poetry, NOT conda for the
  package — conda only for system-level CUDA toolkit)
- PyTorch ≥2.4 with CUDA 12.x
- Ruff for lint + format. Pyright for types.
- pytest for tests
- Typer for the CLI
- Pydantic v2 for data models

### Visualization

- **ChimeraX** for working visuals and debugging — scriptable via Python
- **Blender + Molecular Nodes** for hero renders — Brady Johnston's addon. Render
  on the desktop GPU (1080 is fine for Cycles/EEVEE on small molecular scenes).
- **Mol*** for the eventual web platform — generate viewer state JSON

Every design run auto-generates: a working PNG snapshot (ChimeraX) and the input
files for a hero animation (Blender). Hero animations are run on demand, not
every time.

## Conventions

### Code

- Type hints everywhere. Pydantic models for any structured data.
- Functions over classes unless state is genuinely needed.
- No magic globals. Configuration via Pydantic Settings, loaded from `.env`.
- Logs via `structlog`, not print.
- All paths via `pathlib.Path`, never strings.
- Tests for any non-trivial logic. Use pytest fixtures.

### Git

- Conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
- Branch per feature. PRs even though it's solo — forces clean diffs.
- NEVER commit anything in `data/`. Model weights, PDB files, designs, renders
  all gitignored.
- NEVER commit `.env`. `.env.example` only.

### Documentation

- Every architectural decision gets an ADR in `docs/decisions/NNNN-title.md`.
- Every target studied gets a research note in `docs/targets/{target}.md`.
- Public-facing changes get a README update.

## Guardrails — things to ASK before doing

Claude Code MUST confirm before:

1. **Downloading model weights >1GB.** Confirm path, expected size, and that
   user has disk space. Default path: `data/weights/{model}/`.
2. **Spending money on cloud compute.** Any RunPod call needs explicit
   confirmation with estimated cost. Show the math: hours × hourly rate.
3. **Force-pushing or rewriting git history.**
4. **Modifying files outside `emerge/`** without explicit instruction.
   Especially: `pyproject.toml`, `CLAUDE.md`, `.env*`, `.github/`.
5. **Running anything that requires sudo / admin.**
6. **Pulling >100MB of training data or test PDBs.**
7. **Adding new model dependencies** (the dependency tree is curated).

## Things Claude Code should NEVER do

- Commit secrets, API keys, or `.env` files.
- Bypass the `InferenceBackend` abstraction by calling models directly from
  pipeline code.
- Add `print()` statements as final code (use structlog).
- Use `os.path` or string paths (use pathlib).
- Create files in the repo root unless explicitly instructed.
- Pin dependencies to `latest` — always pin to specific versions.
- Use Jupyter notebooks for production code. Notebooks are for exploration only.

## Current state

As of 2026-05-02: bootstrapping. Day 1 = environment setup, repo scaffolding,
first weights pull. Day 2 = PD-L1 smoke test on the Legion. Day 3+ = real
target selection (Down syndrome therapeutics or HSV likely candidates).

## When in doubt

- Ask before guessing on architecture or dependencies.
- Default to "show me what you'd do" rather than just doing it.
- Optimize for clarity and inspectability over cleverness.
- The audience for this code includes researchers without ML backgrounds.
  Comments and docstrings matter.