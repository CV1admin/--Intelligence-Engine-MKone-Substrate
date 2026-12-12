# SNQ-BENCH-001 — Reproducibility record

This file is the run ledger. Update it only with observed, verifiable facts. Do not fill missing values with estimates.

## Preparation record

| Field | Value |
|---|---|
| Protocol | 0.1.0 |
| Preparation date | 2026-12-12 |
| Repository | `CV1admin/--Intelligence-Engine-MKone-Substrate` |
| Working branch | `research/snq-bench-001` |
| Benchmark execution | NOT RUN |
| SNQ implementation | NOT IDENTIFIED |
| Dataset checksums | NOT RECORDED |
| CP3-bench commit | NOT FROZEN |
| Environment/container digest | NOT CREATED |
| Results | NONE |

## Required run record

Create one section per run.

### Run template

- Run ID:
- Stage/dataset ID:
- Date/time (UTC):
- Operator:
- Protocol version:
- SNQ repository and commit:
- Adapter commit:
- CP3-bench repository and commit:
- Things-to-bench repository and commit:
- NIST/CODATA release and source checksum (if applicable):
- Dataset file and SHA-256:
- Licence/attribution:
- Feature schema and units:
- Target schema and units:
- Split method and seed:
- Model configurations:
- Hyperparameter search budget:
- Random seeds:
- Python and package versions:
- OS/container image and digest:
- CPU/GPU and memory:
- Exact command:
- Exit status:
- Runtime and peak memory:
- Raw output location/checksum:
- Reference equation:
- Reference predictions checksum:
- SNQ equation/output:
- Metrics:
- Uncertainty/statistical comparison:
- Dimensional and domain checks:
- Deviations from protocol:
- Outcome: NOT RUN / PASS / FAIL / INCONCLUSIVE
- Reviewer/reproduction evidence:

## Integrity requirements

- Preserve raw outputs; derived summaries must be regenerable.
- Store predictions row-aligned to immutable sample identifiers.
- Record failed runs; do not silently discard them.
- Do not overwrite earlier results. Create a new run ID for reruns.
- Any protocol change requires a new protocol version and explanation.
- Any test-set inspection that influences model selection invalidates that test set for confirmatory evaluation.
- Keep benchmark evidence separate from claims about physical reality or Thin Line Theory validation.
