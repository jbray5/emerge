# Emerge

> Computational protein design with stunning visualization.

Emerge is an open-source platform that orchestrates state-of-the-art protein
design models — RFdiffusion, ProteinMPNN, Boltz-2 — into a clean pipeline,
with first-class scientific visualization built in.

**Status:** Early development. Building in public. Watch this repo if you're
into AI for biology.

## Why

In 2026, the open-source protein design stack is finally good enough that a
small team — or one motivated builder — can design therapeutic candidates
that would have required a major lab a few years ago. The bottleneck is no
longer the models. It's the orchestration, the user experience, and the
ability to communicate results visually.

Emerge is the platform I wish existed when I started exploring this space:
opinionated, beautiful, hybrid local/cloud, and built for sharing results.

## Goals

- **Pipeline:** RFdiffusion → ProteinMPNN → Boltz-2, end-to-end, reproducible.
- **Hybrid execution:** Run locally on a consumer GPU for development; rent
  cloud compute for serious runs. One interface, two backends.
- **Visualization-first:** Every design run produces both working visuals
  (ChimeraX) and hero renders (Blender + Molecular Nodes).
- **Open everything:** MIT-licensed, public from day one, designed for others
  to fork and extend.

## Status

Bootstrapping. Smoke test target: PD-L1. First real campaigns coming soon.

## Stack

- Python 3.11, PyTorch, CUDA 12.x
- RFdiffusion, ProteinMPNN, Boltz-2
- ChimeraX, Blender + Molecular Nodes, Mol*
- WSL2 (Ubuntu 22.04) for development on Windows
- RunPod for cloud GPU when needed

## Author

Built by [Justin Ray](https://github.com/jbray5).

## License

MIT.