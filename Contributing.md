# Contributing

## Before you start

- Read [Architecture](Architecture) and [Pipeline-Stages](Pipeline-Stages).
- Check the [issue tracker](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/issues) and the [board](https://github.com/users/JoeyHammoth/projects/15).
- For a licence or model change, read [Licensing](Licensing) first.
- For a security issue, follow [SECURITY.md](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/SECURITY.md); do not open a public issue.

## Workflow

1. Branch from `main`.
2. Keep the change focused; do not mix a refactor with a behaviour change.
3. Add or update a test when behaviour changes.
4. Run the local checks:

```bash
ruff check .
ruff format --check .
mypy src tools
pytest -m "not slow and not gpu"
python tools/model_register.py check
mkdocs build --strict   # if docs changed
```

5. Open a PR using the template. Fill in **what changed**, **why**, **how it was verified**, and any **licence impact**.
6. Link the issue with `Closes #N` or `Refs #N`.
7. Wait for CI. Do not merge with a failing required check.

## What reviewers look for

- The change respects the offline/CI boundary.
- Deterministic outputs have deterministic tests.
- New models have a register entry, a profile, and evidence -- not just a name.
- No secrets, absolute paths, or machine-specific model filenames.
- Docs describe what is verified, not what is hoped for.
- A licence claim links to a primary source.

## Commit style

Use a short imperative subject. The body explains why, not a file-by-file diary. One logical change per commit is preferred.

## Adding a model

1. Add the register entry and run `check`/`render`.
2. Add a profile recipe with capability requirements and output nodes.
3. Add a live smoke profile; keep it manual.
4. Generate representative assets and run the existing gates.
5. Record GPU, VRAM, ComfyUI, node packs, and filenames in the run artifact.
6. Update the landscape and roadmap only after the evidence exists.

## Adding a pipeline stage

1. Define the operation and its parameters.
2. Make it deterministic and testable without a GPU.
3. Wire it into a recipe; do not hard-code a model-specific branch.
4. Add a gate if the stage can silently degrade quality.
5. Document the fallback path.

## Code of conduct

Participation is covered by [CODE_OF_CONDUCT.md](https://github.com/JoeyHammoth/stable-diff-game-asset-generator/blob/main/CODE_OF_CONDUCT.md). Be direct about the work and civil about the person.
