# Architecture

## One-sentence model

A project describes **what** to generate; a backend produces pixels or audio; a deterministic post-process chain turns that output into a game-ready asset; gates decide whether the result is publishable; the pack records what produced it.

## Invariants

1. **No backend is required for CI.** The offline backend and synthesizer keep the pipeline testable without a GPU or network.
2. **Post-processing is deterministic.** Resampling, palette mapping, alpha handling, and sheet assembly must produce the same bytes for the same inputs.
3. **A pack is provenance-first.** Every shipped asset resolves to a recipe, a seed, a model/adapter entry, and a licence fact.
4. **Gates are the contract.** A capability is supported when a recipe, a gate, a test, and a live evaluation exist.
5. **Licensing is data, not prose.** `model-register.yaml` is the source of truth; generated docs are derived from it.
6. **Engines are consumers, not dependencies.** Godot/Unity adapters export data and hints; no engine binary enters CI.

## Seams

### Generation backend

`src/sdga/backends/` isolates the runtime. The offline backend exists for tests and reproducible fixtures. ComfyUI is the production backend; it submits API-format workflows and copies results into the run directory.

Extend a backend when you add a new runtime, not when you add a model. A model is a **profile**: a recipe plus capability requirements, output nodes, and licence facts.

### Post-process chain

`src/sdga/postprocess/` contains small, ordered operations. The current chain is:

`background removal → downscale → palette snap → alpha cleanup → grid/alignment checks`

The 2026 upgrade adds **true grid recovery** before palette snapping. The existing deterministic downscale remains the fallback and the CI path. See [M3](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/issues/25).

### Gates and packing

`src/sdga/gates/` and `src/sdga/pack/` answer two questions: *is this asset acceptable?* and *what exactly is in this pack?* Gates cover dimensions, palette, alpha fringe, pivot/foot line, loop continuity, audio peak/clip, and manifest completeness.

### Audio

`src/sdga/audio/` separates composition from rendering. The leitmotif and arrangement are authored; the backend renders. MusicGen is prototype-only because its weights are CC-BY-NC-4.0. Shipping providers are tracked in [M5](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/issues/27).

### Licensing

`model-register.yaml` records components, roles, licences, revenue caps, commercial-output status, training restrictions, evidence, and review dates. `tools/model_register.py check` validates the schema, caps, and evidence. `render` regenerates the catalogue page. The generator does not yet consult the register at runtime; [M1](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/issues/23) closes that gap.

## Repository map

```
src/sdga/            pipeline package
  backends/          offline and ComfyUI adapters
  postprocess/       deterministic image/audio operations
  gates/             publish/no-publish checks
  pack/              manifests, licence output, engine hints
recipes/             declarative generation recipes
palettes/            locked palettes
docs/                developer site and retained research
tools/               register, live smoke, LoRA helpers
tests/               unit and integration tests
model-register.yaml  licence/provenance register
.github/             CI, Pages, CodeQL, release, templates
```

## Run record

A run directory contains the resolved recipe, seed, backend/model identifiers, post-process parameters, gate results, and output assets. The pack manifest is built from that record. Never edit a manifest by hand to make a gate pass.

## Extension points

- **New model:** add a register entry, a profile recipe, a capability declaration, and a live smoke profile. Do not add code paths named after the model.
- **New post-process:** add an operation with explicit parameters and a deterministic test; wire it into a recipe, not a hard-coded chain.
- **New engine:** export a data adapter plus import hints. Do not add the engine runtime.
- **New audio provider:** implement the existing renderer seam and keep the offline synthesizer for CI.

## What not to do

- Do not claim a model is supported because it is listed or downloaded.
- Do not make a GPU or network call mandatory for the default test suite.
- Do not put absolute paths, machine names, or credentials in recipes, docs, or packs.
- Do not treat a non-commercial base with a permissive LoRA as commercially safe.
