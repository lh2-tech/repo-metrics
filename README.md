# repo-metrics

Due-diligence metrics for a list of git repositories (GitHub, GitLab, Bitbucket
or local clones), plus an optional sample of each repo's oldest commits.

## Scripts

| Script | Use |
|--------|-----|
| `scripts/repo_metrics.py` | metrics only |
| `scripts/run_metrics_and_sample.py` | metrics **and** a first-N% commit sample per repo (`--pct`) |
| `scripts/make_sample_repo.py` | slice one repo to its oldest N% of commits |
| `scripts/combine_runs.py` | merge several runs into one table |
| `scripts/make_attestation_form.py` | pre-filled vendor attestation form from a run |
| `docker/` | containerised runner, see [docker/README.md](docker/README.md) |

## Requirements

- Python 3.9+ and `git`
- [`scc`](https://github.com/boyter/scc) on `PATH` (or set `SCC_BIN`)
- [`jscpd`](https://github.com/kucherenko/jscpd) with Node, for real duplication numbers
- Optional: a token for private repos (`GH_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN`), in the environment or a `KEY=value` file; Docker for `--build-check docker`

## Usage

```bash
# metrics
python3 scripts/repo_metrics.py --repos repos.txt --out outputs/run1 --workers 8

# metrics + 5% oldest-commit sample (use --full-clone to avoid a second clone)
python3 scripts/run_metrics_and_sample.py --repos repos.txt --out run1 --pct 5 --full-clone
```

`repos.txt` takes one entry per line: `owner/repo`, a GitHub/GitLab URL, an SSH
URL or a local path. `.csv`, `.json` and `.jsonl` lists also work.

Runs are resumable: each repo writes `artifacts/<name>.json` and is skipped
next time unless `--force` is given. A failing repo is recorded, never fatal.

## Output

`repo_metrics.csv`, one row per repo:

| Repo | Logical LOC (excludes blanks & comments) | Non-Authored LOC (auto-gen + vendored + deps) | Duplication Ratio (0.00-1.00) | Non-Merge Commit Count | Builds & Tests |
|---|---|---|---|---|---|
| lh2-tech/codebase-profiler | 14221 | 1 | 0.0188 | 69 | Build + Test present |
| lh2-tech/repo-metrics | 2239 | 0 | 0.0075 | 5 | Build + Test present |
| owner/missing-repo | | | | | FAILED: repository not found |

`Builds & Tests` reads `Build + Test present` when the repo has a Dockerfile and `Not verified` otherwise.

Also written: `repo_metrics_detailed.csv` (every measured column), `repo_metrics.jsonl`, `summary.json` and `artifacts/`.

### Slim vs detailed

`repo_metrics.csv` is fixed at the 6 headline columns above and carries no ids (it keys on `Repo` only, so it can only be matched by name).
`repo_metrics_detailed.csv`, `repo_metrics.jsonl`, `artifacts/<name>.json` and the per-repo `repos` list in `summary.json` carry every column, including the repo id columns appended at the end (existing column order is unchanged):

| Column | Meaning |
|---|---|
| `host` | Real host parsed from the repo URL (self-hosted hosts kept as is; `platform` is still a guess from a host substring). Blank for local folders without a remote. |
| `repo_uid` | `r1-<32 hex>` content id: sha256 of the sorted root-commit SHAs of the default branch. Blank when not computable. |
| `source_key` | `s1-<32 hex>` location id: sha256 of normalised `host/path`. Blank when there is no real remote or host. |
| `id_version` | `1` |
| `uid_basis` | `roots`, `shallow` (uid blank), `empty` (no commits, uid blank) or `non-git` (uid blank) |
| `uid_branch` | Branch whose roots were used: the declared `default_branch`, else HEAD's branch. Never `analysis_branch`. |
| `root_count` | Number of root commits on `uid_branch` |

Id rules (spec v1, shared lib `scripts/repo_id.py`, copied unmodified from the reference):
- Computed from the declared default branch only, so `--branch-mode` cannot change the id.
- `source_key` is lowercase, with scheme, `user@`, port, `.git` and trailing `/` stripped; GitHub and Bitbucket use `owner/repo` (Bitbucket project dropped), GitLab keeps subgroups.
- Credentials are stripped from the remote before use. Folder names are never hashed; a local folder uses its `origin` remote if it has one, else `source_key` is blank.
- Same `repo_uid` does not prove same repo: consumers must treat a non-unique uid as a non-match on its own.

Tests: `python3 -m unittest` (golden vectors in `tests/repo_id_vectors.json`).
`scc` is pinned to 3.7.0 (see `tool-versions.env` at the workspace root and `scripts/check-tool-versions.sh`).
With `run_metrics_and_sample.py` you also get `samples/<repo>/` (optionally `.zip`), `sample_report.csv` and `run_report.json`.
