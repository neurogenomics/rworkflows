# `rworkflows` Live Usage & Impact Audit (2026-12-30)

Empirical Stop-Rule evaluation performed ahead of `rworkflows v2` planning
(see [Milestone 2](https://github.com/neurogenomics/rworkflows/milestone/2)).

## Methodology

1. GitHub Code Search (`path:.github/workflows`) for `"neurogenomics/rworkflows"`
   and `".github/depends.Rds"` (static copies), deduplicated across queries.
2. GraphQL enrichment of all **166** non-fork, non-archived repositories
   (excluding `actions-marketplace-validations/neurogenomics_rworkflows` -> **165**
   repositories), parsing actual workflow YAML `uses:` refs and `${{ ... }}`
   `with:` input expressions.
3. Org member exclusion list pulled live from `orgs/neurogenomics/members` (30
   accounts including `NathanSkene`, `HDash`, `bschilder`, `Al-Murphy`) plus
   separate tracking of Bioconductor mirrors (`bioc/*`) and Brian Schilder's
   `RajLabMSSM/*` repositories.
4. CRAN download totals from `cranlogs.r-pkg.org` for `2025-12-30` to
   `2026-12-30`.

## Stop-Rule Verdicts

| Gate | Threshold | Measured Result | Verdict |
|---|---|---|---|
| **Primary Gate** (active external non-fork callers, pushed <=12 mo, excl. `neurogenomics` org/members & `bioc/*`) | `<20` -> lab-internal only; `>=20` -> public v2 | **74 active external** (**60 strictly independent** excl. 14 `RajLabMSSM` repos) | **GO for public v2 (3x threshold)** |
| **CRAN Demand** (`2025-12-30` to `2026-12-30`) | Sustained organic installs | **6,288 downloads** (~524/mo; Nov 2026: 797, Dec 2026: 582) | **Healthy** |
| **Container Sub-Gate** (strict external `run_docker: true` callers) | `<5` -> deprecate default RStudio Docker in v2 | **3 / 60** (`ropensci/taxize`, `microbiome/miaDash`, `Minotau-R/ariadneApp`) | **Sub-gate triggered: drop default RStudio Docker in v2** |

## Feature & Risk Breakdown (Active <=12 mo, Uncommented Call)

| Cohort | Repos | Floating `@master` | `permissions: write-all` | `run_pkgdown` active | `run_bioccheck: true` | `run_docker: true` | `conda` / `has_latex` |
|---|---:|---:|---:|---:|---:|---:|---:|
| Neurogenomics Lab | 12 | 12 (100%) | 7 (58%) | 12 (100%) | 5 (42%) | 10 (83%) | 0 / 0 |
| External (all non-fork, non-`bioc/*`) | 74 | 73 (98.6%) | 63 (85%) | 59 (80%) | 13 (18%) | 17 (23%) | 4 / 0 |
| External strict (excl. `RajLabMSSM`) | 60 | 59 (98.3%) | 49 (82%) | 45 (75%) | 13 (22%) | 3 (5%) | 0 / 0 |

## Live Hazards Identified Before `v1.0.14`

1. **`v1` tag was 3+ years stale** (`c531db3cb5`, `2023-11-02`, `v1.0.0`).
   Fast-forward `v1` to the merged `v1.0.14` commit **before** switching
   `use_workflow()`'s default `tag` away from `@master` or uploading to CRAN.
2. **98.6% of active external callers float on `@master`** — including
   `stemangiola/tidyHeatmap`, `ropensci/taxize`, `tidyomics/tidybulk`,
   `YuLab-SMU/aplot`, `microbiome/OMA`, and `EBI-Metagenomics/MGnifyR`.
   All v1 changes must preserve backward compatibility (e.g., opt-in
   `dep_solver = "pak"`, `run_telemetry` retained as no-op).
3. **12 of 13 upstream `uses:` references in `action.yml` were unpinned**
   (including `jlumbroso/free-disk-space@main`).
4. **Telemetry remained enabled by default** (`run_telemetry = TRUE` in
   `R/use_workflow.R`).
5. **CRAN (`1.0.12`, 2026-05-05) lagged `master` (`1.0.14`)**.
