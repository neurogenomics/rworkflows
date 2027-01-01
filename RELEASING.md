# Releasing `rworkflows`

## Maintainer & Bus-Factor Policy

CRAN permits exactly one `cre` (currently Hiranyamaya (Hiru) Dash, `@HDash`).
To eliminate single-person bus factor, `neurogenomics/rworkflows` maintains:

- **1 CRAN `cre`** (listed in `DESCRIPTION` `Authors@R`).
- **>= 2 `aut` maintainers with GitHub release & admin rights** (currently
  including `@NathanSkene` and `@HDash`).
- **Canary gate** via
  [`neurogenomics/rworkflows-canaries`](https://github.com/neurogenomics/rworkflows-canaries).

## `v1.0.14` Release Checklist (MANDATORY ORDER)

> **CRITICAL:** Do NOT change `use_workflow(tag = ...)` default to `@v1` or
> upload to CRAN until the `v1` git tag has been fast-forwarded past the stale
> 2023-11-02 `v1.0.0` commit (`c531db3cb5`).

1. **Run local workflow lints** (if installed):
   ```bash
   actionlint -verbose action.yml .github/workflows/*.yml
   zizmor --persona auditor action.yml .github/workflows/
   ```
2. **Verify against canaries** before merge (`workflow_dispatch` on
   `neurogenomics/rworkflows-canaries` with `rworkflows_ref=<branch-or-sha>`):
   - `canaryCRAN` (`dep_solver: remotes`, `dep_solver: pak`, `run_telemetry: true` no-op)
   - `canaryBiocS4` (Linux Bioc `release` and `devel`)
3. **Run package checks locally & on R-hub v2:**
   ```r
   devtools::test()
   rcmdcheck::rcmdcheck(args = c("--no-manual", "--as-cran"))
   ```
   Require `0 ERROR / 0 WARN / 0 NOTE` (or explicitly explained NOTE for CRAN).
4. **Merge PR to `master`, tag `v1.0.14`, and fast-forward `v1`:**
   ```bash
   git checkout master && git pull --ff-only
   git tag -a v1.0.14 -m "rworkflows 1.0.14"
   git tag -f v1 v1.0.14
   git push origin v1.0.14
   git push --force origin v1
   ```
5. **Create GitHub Release** for `v1.0.14` (triggers Zenodo archival DOI).
6. **Submit one clean `1.0.14` tarball to CRAN** via `devtools::release()`
   (CRAN requests at most ~1 submission every 1–2 months).
7. **Post-merge freeze:** Keep `v1` (`v1-maintenance` branch) limited strictly
   to security/outage fixes. Active v2 CLI development (`check()`, `compare()`,
   `migrate()`) proceeds on a separate branch/tag without silently altering
   existing `@master` callers.
