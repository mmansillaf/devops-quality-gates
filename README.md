# DevOps Quality Gates

A copy-paste **GitHub Actions pipeline** that blocks merges until the basics
are green: formatting, linting, unit tests, coverage threshold, type checking,
dependency audit (SCA) and a SAST scan.

> The pipeline is a product with its own users. If CI takes 45 minutes and
> fails 30% of the time with flakes, developers stop trusting it and start
> bypassing it. This template is deliberately *fast and boring*: every step
> runs in parallel, the feedback loop stays under 5 minutes for small repos.

## What it enforces (per pull request)

| Gate | Tool | Blocks on |
|---|---|---|
| Format | `ruff format --check` | unformatted Python |
| Lint | `ruff check` | lint errors |
| Unit tests | `pytest` | any failure |
| Coverage | `pytest --cov` | below 80% (configurable) |
| Type check | `mypy` | type errors |
| SAST | `bandit -r` | high/medium findings |
| SCA (deps) | `pip-audit` | known vulnerabilities in pinned deps |

## Quickstart

1. Copy `.github/workflows/ci.yml` into your repo.
2. In GitHub: Settings → Branches → your default branch → **Add branch
   protection rule**: require status checks to pass before merging.
3. Update `COVERAGE_THRESHOLD` to taste. Add `paths-ignore` for docs-only PRs.

## Files

| File | Purpose |
|---|---|
| `.github/workflows/ci.yml` | The full pipeline (runs on push + PRs) |
| `pyproject.toml` | Ruff + pytest + coverage + mypy config for the example |

## Tips from production

- **Parallelize, don't serialize**: unit tests and SAST run in parallel here.
  Serial pipelines are why CI feels slow.
- **Coverage is a floor, not a goal**: 80% coverage with tests that assert
  nothing is worthless. Add mutation testing (`mutmut`) periodically on your
  core module — it kills tests that give false confidence.
- **Pin your dependencies** (`requirements.lock` or `uv lock`) so `pip-audit`
  and builds are reproducible. Builds that change on every run are a lie.
- **Keep CI < 10 minutes**. If it grows, split by test tier (unit → fast,
  integration → nightly).
- **The pipeline itself is code**: review changes to `ci.yml` like any other
  PR. Broken CI is a P0 for the platform team.

## License

MIT
