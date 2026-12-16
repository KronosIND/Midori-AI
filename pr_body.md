Closes out the Midori-AI rows in the CI audit table: 5 GitHub-hosted jobs (billing-blocked since ~Dec 11) moved to killers-pc, 2 bare-`[self-hosted]` jobs pinned. **Label-only routing** — check names, test commands and check behavior unchanged (one exception flagged below).

## Runner pins (commit 2)
| workflow | job | was | now |
|---|---|---|---|
| Linux_Build_Test | Raw / Baked | `[ubuntu-latest]` ×2 | `[self-hosted, killers-pc, Linux, X64]` |
| Windows_Build_Test | Raw | `[windows-latest]` | `[self-hosted, killers-pc, Windows, X64]` |
| Windows_Build_Test | Baked | `[ubuntu-latest]` | `[self-hosted, killers-pc, Linux, X64]` |
| Python_Code_Check | Python-Lint-Full | `[ubuntu-latest]` | `[self-hosted, killers-pc, Linux, X64]` |
| Linux_Build_SelfHosted_Test | Raw / Baked | `[self-hosted]` ×2 | `[self-hosted, killers-pc, Linux, X64]` |

No-fallback check: after this PR every `runs-on` in the repo carries an explicit `killers-pc` + OS + arch pin. The bare `[self-hosted]` set it replaces matched *every* self-hosted runner in the org — JOSH-PC-C2/-2 and the Asus included — so this strictly removes a live fallback path. No job resolves to a generic `[self-hosted, <OS>, X64]` set; nothing remains on GitHub-hosted labels.

## Toolchain additions (required for the checks to run at all)
- killers-pc WSL has no `python`/`python3` alias, `pip`, `pyinstaller` or `conda` on PATH. The two Linux_Build_Test jobs already used `actions/setup-python@v5` (3.10) — kept verbatim. **Linux_Build_SelfHosted_Test gains the identical setup-python step** (same action, same version pin): without it its jobs cannot run on the runners.
- Python_Code_Check: `conda install flake8` → `pip install flake8` (no conda exists on the runners; nothing provisions it). This is the one non-label change to a check's setup — all six flake8 invocations are byte-identical. The removed "Add conda to system path" step only appended `$CONDA/bin` (empty on self-hosted) to `GITHUB_PATH`.
- `PIP_CACHE_DIR: ${{ runner.temp }}/pip-cache` on every pip-installing job so builds don't leave a persistent `~/.cache/pip` on shared hosts.

## Commit 1 — prerequisite repair, not routing
Every Download step in 3 of 4 workflows curls `raw.githubusercontent.com/lunamidori5/Midori-AI/master/...`, and that upstream deleted `other_files/` entirely (last push 2025-08-04). All 9 URLs 404; `curl` (no `--fail`) writes the 404 body into the target files, so each job dies at `pip install -r requirements.txt` / `python` with garbage inputs — this repo's CI has never once run (zero recorded runs). This repo carries all nine files at the same relative paths under `other_files/`; commit 1 repoints the curls there. Revert that commit if you'd rather fix the source separately — but without it nothing here can go green.

## Dry-run evidence (before push)
- **Linux (WSL Ubuntu, standalone CPython 3.10.13 — the build setup-python provisions)**: full Linux_Build_Test Raw flow with the post-fix URLs — download 8 files → `pip install -r requirements.txt` → `python python_ver.py` → `pyinstaller --onefile --clean model_installer.py` → `dist/model_installer` (39 MB) built clean.
- **Python_Code_Check**: flake8 dep list installed on 3.10.13; blocking `flake8 . --select=E9,F63,F7,F82` run over the checkout.
- **Windows**: same Raw-job flow running on CPython 3.10.13 on killers-pc — result posted in thread.
- Baked jobs: the fetched `subsystem_python_env_setup.py` (org copy) installs into the setup-python toolchain / job workspace only — no `$HOME` or system writes; `python3 -m venv`-free variant confirmed safe for shared hosts.

mergeable by you on green per the routing plan; Asus/josh-pc stay untouched.