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
python tools/model_register.py check --docs docs/09-model-register.md --max-age-days 90
python tools/model_register.py render
```

`check` validates the schema, required source/evidence, cap consistency, the generated page, and the review age. `render` regenerates the catalogue; commit the result. Pull requests use a 90-day window.

## Runtime policy

`sdga doctor` and `sdga publish` enforce the register only when the project opts in:

```toml
[licensing]
register = "model-register.yaml"
mode = "commercial"       # or prototype
revenue_usd = 0
[licensing.aliases]
"sd_v1-5.safetensors" = "sd-1-5"
```

Unknown, prohibited, or over-cap components fail before a pack is written. `--prototype` permits restricted weights but marks the pack non-shippable. See [Licensing Enforcement](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/docs/11-licensing-enforcement.md) and the runnable [example policy](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/tree/main/examples/licensing).

## Freshness

A monthly scheduled workflow checks a 120-day window. When the register is stale it opens or updates one **Licence register review (stale)** issue, assigned to the repository owner, with a primary-source checklist for caps, output rights, and training bans. It re-assigns an older issue if it lost its owner and never edits a licence automatically. See [Register freshness](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/docs/11-licensing-enforcement.md#register-freshness).

## Status classes

| Field | Values |
|---|---|
| `model_use` | `allowed`, `prohibited`, `capped`, `research_only`, `source_available` |
| `output_use` | `allowed`, `prohibited`, `capped`, `unknown` |
| `training_use` | `allowed`, `prohibited`, `restricted`, `not_applicable`, `unknown` |
| `evidence` | `primary` (owner source), `secondary` (reputable report), `unverified` (lead) |
| `status` | `recommended`, `conditional`, `legacy`, `benchmark`, `avoid` |

## Hard rules

1. **Base and adapter are separate.** Check both.
2. **A revenue cap applies to the organisation, not the project.** Affiliates count.
3. **Non-commercial weights never enter a shipping pack.** A `--prototype` flag may allow them, but the pack is marked non-shippable.
4. **Outputs may not train models where the licence forbids it.** RD Flow 64 is the current example.
5. **Do not ship MusicGen weights or output.** Code is MIT; weights are CC-BY-NC-4.0.
6. **Record provenance per asset.** Model, adapter, seed, prompt, and licence facts belong in the run record.
7. **Re-review before a release.** The 90-day PR check and 120-day scheduled job force a review; the register carries the date for this reason.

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
