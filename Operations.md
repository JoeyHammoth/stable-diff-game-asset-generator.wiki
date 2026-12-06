# Operations

## Prerequisites

- Python 3.11+ (CI uses 3.12)
- Git
- Optional: ComfyUI and a GPU for live generation
- Optional: MkDocs dependencies for the site

## Local checks

```bash
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -e '.[dev]'
ruff check .
ruff format --check .
mypy src tools
pytest -m "not slow and not gpu"
python tools/model_register.py check
```

The default suite must pass without a GPU, network, or model weights.

## Documentation

```bash
pip install -r requirements-docs.txt
mkdocs build --strict
mkdocs serve
```

Pages deploys from `main` through `.github/workflows/docs.yml` using the GitHub Pages artifact flow. PR builds use strict mode but do not deploy.

## Live GPU work

The live smoke and LoRA training workflows are **manual**. They require a self-hosted runner with the labels declared in the workflow and a real ComfyUI installation.

```bash
python tools/live_smoke.py --help
python tools/lora.py --help
```

Rules:

- Never make a live GPU job a required check on normal PRs.
- Record the GPU, VRAM, driver, ComfyUI version, node packs, and model filenames in the run artifact.
- Do not commit weights, generated caches, or machine-specific paths.
- A failed live run is a finding, not a reason to weaken the gate.

## Releases

`.github/workflows/release.yml` builds and attaches the package on a tagged release or manual dispatch. Before tagging:

1. `CHANGELOG.md` is updated.
2. The model register is current and `check` passes.
3. Docs build in strict mode.
4. The full test suite passes on the release commit.
5. Licence-sensitive changes have a second review.

## Pages

- Source: `docs/`
- Config: `mkdocs.yml`
- Workflow: `.github/workflows/docs.yml`
- URL: https://joeyhammoth.github.io/stable-diff-game-asset-generator/

A Pages failure is a docs failure; fix the build, do not bypass strict mode.

## Dependency and security automation

- Dependabot covers GitHub Actions and Python packages.
- CodeQL runs on push, PR, and a schedule.
- Dependency review blocks high-severity additions on PRs.
- Secret scanning and push protection are enabled.
- Report vulnerabilities through `SECURITY.md`, not a public issue.

## Troubleshooting

| Symptom | Check |
|---|---|
| `No module named tools` | Run from the repository root; `pythonpath = ["."]` is set in `pyproject.toml` |
| Docs build warns about anchors | The legacy pipeline page has stale internal anchors; content still builds |
| Live workflow queued forever | No self-hosted runner with the required labels is online |
| Dependency review fails | A new package has a high-severity advisory; update or pin a patched version |
| Pages deploy skipped | The workflow only deploys on `main`, not on PRs |
