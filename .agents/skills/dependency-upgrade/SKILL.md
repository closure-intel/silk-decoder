---
name: dependency-upgrade
description: Plan, validate or review dependency, toolchain and CI upgrades for SILK decoder. Use during weekly sweeps and dependency PR reviews.
---

# SILK decoder upgrades

Compare the resolved change with the merge base. Link the upstream release or advisory, trace affected callers and check unexpected transitive, source, integrity or install-script changes before installation.

Inspect `pyproject.toml`, `setup.py`, CI and release jobs. Distinguish Python build dependencies from vendored SDK code. For native updates verify the upstream revision, licensing and source selection in `PROVENANCE.md`. Check whether `scripts/dependency_snapshot.py` still describes what ships.

Install `.[dev]` in a clean environment. Run `ruff check .`, `ruff format --check .` and `pytest -q -rs`. Confirm `tests/conformance/test_conformance.py` actually ran against the checked-in vectors. Compare decoded PCM byte for byte and investigate any drift before changing expected output. Include malformed container and WAV tests for wrapper changes.

Run `python -m build` with the CI build tools. Install the wheel into a second clean environment, import outside the checkout and decode a reference vector with the installed extension. Report missing platform coverage separately. Leave releases and snapshot uploads to their workflows.

Report the old and new versions, affected behavior, checks and observed results. Identify the smallest missing check and its risk. During read-only review, verify evidence for the reviewed revision without executing PR code.
