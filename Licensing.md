# Licensing

## The register is the source of truth

[`model-register.yaml`](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/model-register.yaml) records every component the pipeline may use: base models, adapters, control models, matting, video, audio, editors, and tooling. Each entry carries:

- role and upstream source;
- licence name and status;
- commercial-output permission;
- revenue cap, if any;
- training/output restrictions;
- evidence links and review date.

The generated catalogue is [docs/09](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/docs/09-model-register.md). Do not edit it by hand; run the renderer.

## Commands

```bash
python tools/model_register.py check
python tools/model_register.py render
```

`check` validates the schema, required evidence, and cap consistency. `render` regenerates the catalogue and fails if it would change the committed page unexpectedly.

## Status classes

| Status | Meaning |
|---|---|
| `permissive` | OSI-style licence; commercial use allowed |
| `commercial-with-cap` | commercial output below a stated revenue threshold |
| `non-commercial` | weights may not be used for commercial output |
| `source-available` | code viewable, but not open source |
| `research-only` | evaluation/research only |
| `tooling` | used to build assets, not distributed as weights |

## Hard rules

1. **Base and adapter are separate.** Check both.
2. **A revenue cap applies to the organisation, not the project.** Affiliates count.
3. **Non-commercial weights never enter a shipping pack.** A `--prototype` flag may allow them, but the pack is marked non-shippable.
4. **Outputs may not train models where the licence forbids it.** RD Flow 64 is the current example.
5. **Do not ship MusicGen weights or output.** Code is MIT; weights are CC-BY-NC-4.0.
6. **Record provenance per asset.** Model, adapter, seed, prompt, and licence facts belong in the run record.
7. **Re-review before a release.** Licences change; the register carries a review date for this reason.

## Current restrictions to know

- **RD Flow 64:** weights non-commercial; outputs usable commercially; no training on outputs.
- **FLUX.1 dev, FLUX.2 klein 9B:** non-commercial.
- **FLUX 3 Image Klein:** commercial output only under US$5M annual revenue; fine-tuning/distribution limits.
- **Krea 2:** reported US$1M cap and mandatory content filtering.
- **Qwen-Image 2.1:** research-only; Qwen-Image-Edit-2511 is Apache 2.0.
- **Stable Audio 3 / Stability Community:** free commercial use under ~US$1M revenue; enterprise licence above.
- **BRIA RMBG-2.0 and rembg's default model:** non-commercial. Use BiRefNet or BEN2 (MIT).
- **Aseprite:** source-available, paid; not OSI open source.

## Adding a component

1. Add the entry with role, licence, status, commercial-output flag, caps, restrictions, and at least one primary evidence URL.
2. Run `check` and `render`.
3. Add a test only if the schema or a new rule changed.
4. Link the entry from the relevant profile or recipe.
5. Open a PR. A licence change is a reviewable change, not a docs tweak.
