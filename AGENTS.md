# AGENTS.md

Single-module CLI (`mac_changer.py`) that changes a network interface's MAC
address via `ifconfig`. Tests live in `test_mac_changer.py`.

## Setup

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt && pip install -e .
pre-commit install
```

## Commands

CI's `test` job runs these:

```bash
pytest test_mac_changer.py --cov=mac_changer --cov-report=term-missing
black --check mac_changer.py test_mac_changer.py setup.py
isort --check-only --profile black mac_changer.py test_mac_changer.py setup.py
flake8 mac_changer.py test_mac_changer.py setup.py
mypy mac_changer.py
```

`bandit -r mac_changer.py` exits 1 on main (15 findings: Low severity, High
confidence, all `subprocess`). `pre-commit run --all-files` runs the hooks
locally; they rewrite Python, Markdown, YAML and JSON in place. Build:
`python -m build && twine check dist/*`.

Smoke (read-only, no root; `--help` needs `ifconfig` on `PATH`):

```bash
python mac_changer.py --help
python scripts/test_systems.py --system-info-only
```

## Hard boundaries

- Never run `mac_changer.py -m` (or the installed `mac-changer -m`) without
  `--dry-run`, and never with `sudo`: it takes the live interface down and
  rewrites its MAC. Tests patch `mac_changer.subprocess.run` and
  `mac_changer.os.geteuid`; new tests must too.
- Call `subprocess` with argument lists, never `shell=True`, and validate the
  interface name and MAC with the existing regexes first. CI's bandit runs
  with `--exit-zero`; only `release.yml` runs it plain.
- The Python floor is `requires-python = ">=3.12"` in `pyproject.toml`.
  `setup.py` `python_requires` and the CI matrices in `ci.yml` and
  `release.yml` must match it. Don't lower it to fit a test matrix.
- `release.yml` fails when a `v*` tag differs from `mac_changer.__version__`.
  Bump with `python scripts/bump_version.py patch --skip-git` (or `minor`,
  `major`): it rewrites `mac_changer.py`, `pyproject.toml`, `setup.py` and
  `CHANGELOG.md`, and without `--skip-git` it also commits and tags. Tags,
  GitHub releases and PyPI publishing are the owner's.
- `archive/` holds the superseded original script. black, flake8, bandit,
  coverage and pre-commit exclude it; don't edit it or import from it.
