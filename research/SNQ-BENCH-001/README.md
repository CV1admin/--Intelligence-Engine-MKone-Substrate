# SNQ-BENCH-001 — External symbolic-regression benchmark plan

**Status:** Protocol proposal; not executed  
**Repository:** `CV1admin/--Intelligence-Engine-MKone-Substrate`  
**Branch:** `research/snq-bench-001`  
**Scope:** Evaluate the SNQ candidate against established equations and symbolic-regression baselines using public, versioned scientific data.

## Governing rule

> Same data in. Same evaluation conditions. Number out.

No claim of improvement is permitted unless the model, data, splits, metrics, software versions, random seeds and evaluation procedure are recorded and the result is reproduced on held-out data.

SNQ's expansion, mathematical definition and executable implementation are **not yet specified in this repository**. This plan does not assume what SNQ means or claim that it has been implemented. The benchmark cannot start until an auditable SNQ adapter/model is identified.

## Benchmark stages

| Stage | Reference | Purpose | Current state |
|---|---|---|---|
| B0 | NIST/CODATA fundamental constants | Units, reference values, uncertainty handling and physical-identity checks | Planned |
| B1 | CP3-bench + Things-to-bench synthetic datasets | Recover known expressions from controlled data | Planned |
| B2 | CP3-bench cosmology datasets | Compare recovered expressions and predictive performance on scientific datasets | Planned |
| B3 | Independent replication | Re-run the frozen protocol in a clean environment | Planned |

NIST CODATA is a metrology/reference-data source, not a symbolic-regression leaderboard. It is used for constants, units, uncertainties and consistency checks. CP3-bench is the symbolic-regression evaluation tool. The Things-to-bench repository provides example datasets and results associated with CP3-bench.

## External references

- NIST Fundamental Physical Constants: https://physics.nist.gov/constants
- NIST CODATA 2022 recommended values: https://physics.nist.gov/cuu/Constants/
- CP3-bench source: https://github.com/CP3-Origins/cp3-bench
- CP3-bench example datasets/results: https://github.com/CP3-Origins/Things-to-bench
- CP3-bench paper, Mattias E. Thing and Sofie M. Koksbang (2024): https://arxiv.org/abs/2406.15531

The CP3-bench README specifies a CSV interface in which the target column is named `target` and all other columns are treated as input features. It documents Ubuntu 22.04+ and Python 3.10+ for manual installation, with Docker as an alternative. Consult the upstream README for current installation and execution details before running.

## Deliverables

1. Frozen dataset manifest with upstream URLs, commit/version identifiers, checksums and licences.
2. Frozen reference equations and units.
3. SNQ adapter specification and version.
4. Baseline configuration for the known formula and supported CP3-bench methods.
5. Fixed train/validation/test split policy.
6. Evaluation script and machine-readable results.
7. Independent reproduction report.

## Decision rule

SNQ is not considered better because it produces a novel-looking equation or lower training error. A superiority claim requires a predeclared primary metric, held-out performance improvement beyond uncertainty, acceptable dimensional/physical consistency, and a fair comparison against the known reference formula and applicable symbolic-regression baselines.

If the known formula is recovered within numerical tolerance and SNQ does not improve held-out prediction, the outcome is **no demonstrated advantage**. If performance is statistically indistinguishable, report **inconclusive/no demonstrated superiority**, not a win.

## Current evidence boundary

- No benchmark has been run under this plan.
- No dataset has been copied into this repository.
- No SNQ result, score or equation-recovery claim is available.
- No physical validation is claimed.
- The prior TLT-E001 toy dynamical models are separate exploratory mathematics and are not evidence for SNQ or Thin Line Theory.

See [protocol](PROTOCOL.md), [dataset manifest](DATASETS.md) and [reproducibility record](REPRODUCIBILITY.md).
