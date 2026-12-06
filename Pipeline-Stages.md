# Pipeline stages

## Stage contract

| Stage | Input | Output | Proof |
|---|---|---|---|
| Design | recipe + prompt + palette | candidate image | recipe resolves; seed recorded |
| Backend generation | ComfyUI workflow or offline fixture | raw render | output exists; dimensions valid |
| Background removal | raw render | alpha matte | no key-colour fringe |
| Grid recovery | pixel-style render | true pixel grid | inferred scale/grid recorded; one shared palette |
| Downscale | grid image | target size | integer factor; nearest/dominant colour |
| Palette snap | target image | indexed palette | colour count within limit |
| Alpha cleanup | indexed image | binary alpha | no semi-transparent fringe |
| Alignment | frames | stable pivot/foot line | jitter within gate |
| Animation assembly | frames | horizontal sheet | frame count; loop continuity |
| Audio | leitmotif/arrangement | WAV/OGG | peak, clip, loop seam |
| Pack | assets + run record | manifest + licence file | gates pass; provenance complete |

## Current verified chain

```
recipe -> offline/ComfyUI backend -> remove_background -> downscale_box
       -> palette_snap -> alpha_cleanup -> gates -> pack
```

The current chain is deterministic and CI-safe. It does **not** recover a non-integer fake pixel grid.

## 2026 target chain

```
recipe -> ComfyUI (klein 4B / FLUX 3 Klein / Krea 2 / Z-Image)
       -> BiRefNet or BEN2 background removal
       -> proper-pixel-art / unfake / PixelOE grid + palette recovery
       -> shared-palette snap -> alpha cleanup -> alignment
       -> Wan 2.2 (cycles) or Qwen-Image-Edit-2511 (designed poses)
       -> Pixelorama hand finish -> OpenPacker atlas -> engine import
```

Each arrow is opt-in. The default CI path stays offline.

## Route selection

| Need | Route | Why |
|---|---|---|
| Walk/idle/run cycles | Wan 2.2 image-to-video, then grid re-draw | temporal consistency; pick one gait period |
| Attacks/specials | anchor + OpenPose/DWPose + Qwen-Image-Edit | exact designed key poses |
| Single sprite/prop | klein 4B + pixel LoRA + grid recovery | commercial-safe base; fast iteration |
| 64x64 native anchor | RD Flow 64 | native grid; **non-commercial weights** |
| Tiles/backgrounds | image model + seam check + Tiled/LDtk assembly | tileability is not guaranteed |
| PBR/lit 2D | Material Maker | node-based, engine exports |

## Gates

A gate is a small, named check with a machine-readable result. The important ones:

- **Palette:** colour count and exact palette membership.
- **Alpha:** no semi-transparent fringe; no key-colour residue.
- **Grid:** inferred scale is integral; cell size is consistent.
- **Alignment:** foot line and centre stay within tolerance across frames.
- **Loop:** first and last frame match within tolerance.
- **Audio:** peak below ceiling; no clipped samples; loop seam below threshold.
- **Manifest:** every asset has recipe, seed, model/adapter, licence, and gate record.

## CLI map

```bash
sdga doctor
sdga generate --recipe recipes/...
sdga postprocess --run .sdga/runs/<id>
sdga gate --run .sdga/runs/<id>
sdga pack --run .sdga/runs/<id>
python tools/model_register.py check
python tools/model_register.py render
```

Use `--help` on each command for the current flags.
