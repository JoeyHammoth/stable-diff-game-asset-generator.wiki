# The 2026 landscape

The full review is in [docs/08](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/docs/08-pipeline-landscape-2026.md). The catalogue is [docs/09](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/docs/09-model-register.md). This page is the short version.

## Verdict

The supplied workflow is a **sound, current, pose-driven baseline**, not a proven state-of-the-art pipeline. Its architecture -- decouple design, pose, pixelization, palette lock, and hand polish -- is right. Its model list is real, with one important licensing omission and two missing alternatives:

1. **Video-model motion.** Wan 2.2 image-to-video is the main open answer for cycles. One team reports 42 image-model approaches flickered and the video route was steadier.
2. **True grid recovery.** `proper-pixel-art`, `unfake`, and PixelOE recover a real pixel grid and palette; nearest-neighbour downscaling does not.

## What changed

| Area | Older default | Current open option |
|---|---|---|
| Base image model | SD 1.5 / SDXL + pixel LoRA | FLUX.2 klein 4B (Apache 2.0), FLUX 3 Image Klein (US$5M cap), Krea 2 (community cap), Z-Image Turbo |
| Native pixel art | none | RD Flow 64 (weights non-commercial) |
| Pose/edit | SDXL ControlNet | Qwen-Image-Edit-2509/2511 (Apache 2.0) |
| Motion | per-frame pose transfer | Wan 2.2 I2V (Apache 2.0) |
| Grid | nearest downscale | proper-pixel-art / unfake / PixelOE / Krea2 refiner |
| SFX | sfxr family | Stable Audio 3 Small SFX (community licence) |
| Music | MusicGen | ACE-Step 1.5 (MIT) or Stable Audio 3 (community licence) |

## Commercially clean matrix

| Component | Weights | Commercial output | Note |
|---|---|---|---|
| FLUX.2 klein 4B | Apache 2.0 | yes | safest fully permissive FLUX base |
| FLUX.2 klein 9B / FLUX.1 dev | non-commercial | no | prototype only |
| FLUX 3 Image Klein | FLUX Kommunity | under US$5M revenue | fine-tuning/distribution limits |
| Krea 2 | Krea 2 Community | under US$1M revenue + filtering | LoRAs are derivatives |
| Qwen-Image-Edit-2511 | Apache 2.0 | yes | pose/edit route |
| Qwen-Image 2.1 | research-only | no | avoid for shipping |
| Wan 2.2 | Apache 2.0 | yes | motion route |
| RD Flow 64 | custom non-commercial | outputs yes | no training on outputs |
| SDXL 1.0 | OpenRAIL-M | yes with restrictions | legacy fallback |
| MusicGen | CC-BY-NC-4.0 | no | prototype only |
| ACE-Step 1.5 | MIT | yes | full-song generation |
| Stable Audio 3 | Stability Community | under ~US$1M revenue | enterprise licence above |

Always check the exact checkpoint and the adapter separately. A permissive LoRA on a non-commercial base is still non-commercial.

## Corrections to the original document

- **FLUX 3 Image Klein exists** (5.6B, 15 Oct 2026). An earlier draft wrongly said it did not.
- **RD Flow 64 weights are non-commercial**, not CC BY-NC alone; the licence was changed shortly before the report. Outputs may be commercial; outputs may not train models.
- **Krea 2** has a reported US$1M revenue cap and mandatory content filtering.
- **Stable Audio 3 Small** is 433M, not 459M.
- **MusicGen weights** are CC-BY-NC-4.0; do not ship them.
- The exact SDXL "pixelate x8" VAE name and the 0.25-0.35 denoise range were not independently confirmed.

## Decision record

- Keep **SD 1.5 + pixel LoRA** as the verified baseline.
- Make **FLUX.2 klein 4B** the first modern commercial-safe verification target (M2). The [pixel-LoRA review](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/docs/14-flux2-pixel-lora-candidates.md) keeps the adapter unregistered until its training-data and attribution claims are reconciled. A
  [base-4B companion profile](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/tree/main/profiles/flux2-klein-base-4b)
  now exists for the adapters trained on the non-distilled checkpoint, with the same candidate status.
- Add **true grid recovery** as the quality-critical stage (M3).
- Add **Wan 2.2** as an opt-in motion route, not a replacement for pose transfer (M4).
- Replace shipping **MusicGen** with a commercial-safe provider (M5).
- Treat **RD Flow 64** as a non-commercial anchor experiment (M10).

## Evidence policy

A row in a table is a lead. A supported capability needs a recipe, a gate, a test, and a live evaluation. Reported VRAM, speed, and quality figures are approximate until measured on this project's hardware.
