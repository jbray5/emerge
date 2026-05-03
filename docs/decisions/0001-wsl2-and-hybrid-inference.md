# ADR 0001: WSL2 Development Environment and Hybrid Inference Architecture

**Date:** 2026-05-02
**Status:** Accepted
**Deciders:** Justin Ray

## Context

Emerge is a computational protein design platform orchestrating RFdiffusion,
ProteinMPNN, and Boltz-2 to design de novo protein binders. The primary
development environment is Windows 10 with WSL2, targeting two physical machines:

- **Desktop:** GTX 1080 (8 GB Pascal) — no bf16, no FlashAttention. Cannot run
  RFdiffusion or Boltz-2 practically. Adequate for Blender/Cycles rendering.
- **Legion laptop:** RTX 4060 (8 GB Ada) — can run RFdiffusion and ProteinMPNN.
  Tight on VRAM for Boltz-2.

Neither machine can comfortably run the full pipeline end-to-end. The project
also needs access to high-end GPUs (H100/A100) for production-quality scoring
and validation runs.

## Decision

### 1. All inference behind `InferenceBackend`

All model inference is routed through the `emerge.backends.InferenceBackend`
abstraction. Pipeline code (`emerge.pipeline.*`) never calls models directly.
Two concrete implementations:

| Backend | GPU | Use case |
|---|---|---|
| `LocalBackend` | Legion RTX 4060 (primary), Desktop GTX 1080 (fallback) | Development, smoke tests, small design runs |
| `RunPodBackend` | Rented H100 / A100 | Scoring (Boltz-2), validation, batch design runs |

The backend is selected at runtime via configuration (Pydantic Settings /
`.env`), not hard-coded.

### 2. Pipeline stages are backend-agnostic

The four pipeline stages — Design, Score, Validate, Visualize — accept a
backend instance and delegate all GPU work to it. This means:

- The same pipeline code runs locally or on cloud GPUs with zero changes.
- Cost-sensitive stages (Score, Validate) can target `RunPodBackend` while
  cheaper stages (Design with small N) run locally.
- Stages can be mixed: design locally on the Legion, score on RunPod.

### 3. Cloud compute requires explicit confirmation

Any `RunPodBackend` call that spends money requires user confirmation with an
estimated cost breakdown (hours x hourly rate) before execution. This is
enforced at the application level, not just by convention.

### 4. WSL2 as the development environment

Development happens on Windows 10 via WSL2. CUDA toolkit is installed at the
system level (conda or direct install). Python packages are managed by uv, not
conda. This keeps the Python dependency tree clean while still accessing the
host GPU via WSL2's CUDA passthrough.

## Consequences

### Positive

- **No vendor lock-in on compute.** Switching from RunPod to Lambda, Vast.ai,
  or a university cluster requires only a new `InferenceBackend` implementation.
- **Cost control.** Local development is free. Cloud is pay-per-use with
  explicit confirmation gates.
- **Testability.** Pipeline logic can be tested with a mock backend that returns
  fixture data, without needing a GPU at all.
- **Incremental capability.** A future GPU upgrade (e.g., RTX 5090) just
  expands what `LocalBackend` can handle — no pipeline changes needed.

### Negative

- **Abstraction overhead.** Every new model integration must implement the
  backend interface rather than calling the model directly. This is intentional
  friction.
- **Latency for cloud calls.** RunPod cold starts and data transfer add
  minutes. Not suitable for interactive exploration loops.
- **WSL2 GPU quirks.** CUDA under WSL2 occasionally has driver version
  mismatches and filesystem performance issues with large weight files stored on
  the Windows side. Weights should live on the ext4 filesystem
  (`~/data/weights/`), not `/mnt/c/`.

### Risks

- If RunPod changes pricing or API, the `RunPodBackend` breaks. Mitigated by
  keeping the backend thin — it's an API client, not a framework.
- 8 GB VRAM on both machines limits local experimentation with larger models.
  Monitored but not solvable without hardware.

## Alternatives Considered

1. **Colab / Jupyter-first workflow.** Rejected. Notebooks are not reproducible
   pipelines. They are useful for exploration but not for the core platform.
2. **Single-machine, big GPU.** Not economically justified for a bootstrapping
   project. Rent when needed, own what's cheap.
3. **Docker-based inference.** Adds complexity without solving the GPU
   constraint. May revisit for deployment, but not for development.
4. **Direct model calls from pipeline code.** Rejected. Coupling pipeline logic
   to specific GPU hardware makes the code untestable and non-portable.
