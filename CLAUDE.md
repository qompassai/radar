# CLAUDE.md — Radar

Read `AGENTS.md` first: it is the primary instruction file for this repo.
This file adds only Claude Code notes specific to Radar.

## What this repo is

R.A.D.A.R — Qompass AI Risk Analysis Diagnostic Assessment Resolver:
a Flask + Vue application for NIST-framework AI risk assessment, with a
task engine, REST API, pluggable metrics/tasks, and XML assessment data
under `nist/` (per `.ai/memory/current.md`). This is a real application,
not a mirror repo.

## Build and test

- Python package in `pyproject.toml` (setuptools backend, name `radar`,
  version 1.0.0, requires-python >=3.11; Flask/Flask-Cors/Flask-Login/
  Flask-Migrate, alembic, Click, boto3 among the dependencies). Source
  under `src/`, tests under `tests/`, entry point `wsgi.py`.
- Canonical test runner: `tox -e py311-pytest`.
- Verified unit route (2026-10-11, 675/675 pass):
  `PYTHONPATH=src python3 -m pytest tests/unit` — note that 3 test files
  gated on optional deps (injector, mlflow) only collect under the tox
  venv route, so a local pytest run that skips them is not a failure.
- Frontend type-check is `vue-tsc`; it was clean as of 2026-10-11.
- Requirements are pip-tools style: edit the `requirements*.in` files
  (including the pytorch/tensorflow dev variants), not generated outputs.
  The `Makefile` and `container-vars.mk` drive the container/build flow;
  `docker/` holds the container definitions.
- `index.scip` at the root is a generated, gitignored artifact — regen
  with `npx @sourcegraph/scip-python index`; never hand-edit it.

## Claude Code notes

- Lint/format config is spread across `.flake8`, `.editorconfig`,
  `.gitlint`, and `.markdownlint.json` — match the file type's config
  rather than imposing one style repo-wide.
- License: per `.ai/memory/current.md`, LICENSE-QCDA is this repo's
  license — do NOT apply the Apache-2.0 license normalization used by
  the mirror repos here without the Owner's explicit direction.
- Code changes are pushed only under the Owner's explicit direction.
- Extensibility points are `task-plugins/`, `cookiecutter-templates/`,
  and `examples/` — new tasks/metrics belong in the plugin shape, not
  wired directly into the core engine.
