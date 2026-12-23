# Contributing

## Branches

- `dev` is the working branch. `main` only receives reviewed pull requests and releases.
- The `CI` workflow commits generated files back to the branch it ran on. Pull before you start new work.

## Before you push

1. Run the electrical rules check in KiCad (Inspect → Electrical Rules Checker). It must show no errors.
2. Add your change to `CHANGELOG.md` under `[Unreleased]`.
3. If a part, pin or requirement changed, update `docs/design-spec.md` and `design-requirements.md`.
4. Edit the README in `kibot_resources/templates/readme.txt` and copy it to `README.md`. The `CI` workflow regenerates `README.md` from that file.

## Automated checks

- `Checks` runs KiCad's electrical rules check on every push and pull request, and fails on errors.
- `CI` generates the documents with KiBot. `kibot_variant` in `.github/workflows/ci.yaml` sets how much: `DRAFT` while only the schematic exists, `PRELIMINARY` once layout starts, `CHECKED` when both are ready.

## Releases

Merge `dev` into `main`, then push a version tag such as `1.0.0` on `main`.
