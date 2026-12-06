# Stable Diff Game Asset Generator

**A provenance-first, backend-agnostic 2D game asset pipeline for ComfyUI.** It generates pixel-art sprites, tiles, UI frames, normal maps, retro SFX, and leitmotif-based soundtracks, then gates and packs them with a licence record.

[Project site](https://joeyhammoth.github.io/stable-diff-game-asset-generator/) · [Source](https://github.com/JoeyHammoth/stable-diff-game-asset-generator) · [Board](https://github.com/users/JoeyHammoth/projects/15) · [Issues](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/issues)

## Status — 6 December 2026

The 2026 modernization landed through [PR #22](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/pull/22), [PR #33](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/pull/33), [PR #34](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/pull/34), [PR #35](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/pull/35), and [PR #36](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/pull/36). The repository now has enforced licence checks, native grid recovery, a strict docs site, a machine-readable model/licence register, governance files, GPU-free CI, CodeQL, dependency review, Dependabot, Pages deployment, and a tracked M1–M10 backlog.

The **verified generation baseline remains SD 1.5 + a pixel-art LoRA**. Modern models are documented as candidates until a live GPU profile passes the same gates and records its evidence.

## Start here

- **[Architecture](Architecture)** — the seams, invariants, and where to extend.
- **[Pipeline stages](Pipeline-Stages)** — what each stage does and which gate proves it.
- **[2026 landscape](2026-Landscape)** — what changed, what is commercially safe, and what is still experimental.
- **[Licensing](Licensing)** — how the register works and which components are restricted.
- **[Operations](Operations)** — local checks, GPU runs, releases, and Pages.
- **[Contributing](Contributing)** — branch, test, and review expectations.
- **[Tiled and LDtk handoff](https://joeyhammoth.github.io/stable-diff-game-asset-generator/15-tiled-and-ldtk-handoff/)** — assemble a pack in either editor, build parallax layers, and hand textures to Material Maker.

## Quick start

```bash
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -e '.[dev]'
pytest -m "not slow and not gpu"
```

Build the documentation with `pip install -r requirements-docs.txt && mkdocs build --strict`.

## What is verified

- Deterministic offline generation and post-processing in CI.
- Palette snapping, alpha checks, sprite-sheet assembly, audio synthesis, and pack manifests.
- A 24-component model/licence register validated against a schema, evidence rules, and a review-age policy.
- Opt-in licence enforcement in `doctor`/`publish` and native `grid_recover` with a sequence consistency gate.
- 368 GPU-free tests, plus CI across lint, format, types, docs, register checks, CodeQL, and dependency review.
- A [primary-source review of FLUX.2 pixel-LoRA candidates](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/docs/14-flux2-pixel-lora-candidates.md); no adapter is registered until its training-data and attribution position is resolved.
- A [non-distilled FLUX.2 klein base 4B profile](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/tree/main/profiles/flux2-klein-base-4b)
  for the adapters trained on that checkpoint; it is a candidate under test with no live artifact either.
- A live GPU smoke workflow that is opt-in and never required by normal CI.

## What is not claimed

- That any single pipeline is "state of the art"; no public benchmark compares these workflows.
- That FLUX, Krea, Qwen, Wan, RD Flow, or Stable Audio outputs have passed the project gates.
- That a model name or a licence table alone makes a profile supported.
- That live GPU results exist for hardware this project has not run on.

## Project links

| Resource | Location |
|---|---|
| Developer documentation | https://joeyhammoth.github.io/stable-diff-game-asset-generator/ |
| Research input | [docs/research](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/docs/research/open-source-2d-game-asset-pipeline-dec-2026.md) |
| Model register | [model-register.yaml](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/model-register.yaml) |
| Security policy | [SECURITY.md](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/SECURITY.md) |
| Licence | [MIT](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/LICENSE) |
