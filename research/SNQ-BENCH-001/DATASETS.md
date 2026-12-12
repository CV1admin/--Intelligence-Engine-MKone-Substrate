# SNQ-BENCH-001 — Dataset and reference manifest

**Status:** Source repositories identified; exact dataset files not yet frozen.  
**Important:** No external dataset files are copied into this repository by this manifest.

## 1. NIST/CODATA

| Field | Value |
|---|---|
| Provider | National Institute of Standards and Technology (NIST) |
| Main reference | https://physics.nist.gov/constants |
| CODATA page | https://physics.nist.gov/cuu/Constants/ |
| Intended release | CODATA 2022, unless a later official release is explicitly selected |
| Use | Reference values, units, uncertainties, correlations and dimensional checks |
| Dataset files/checksums | Pending exact file selection |

Freeze the exact source file or data endpoint, retrieval date, checksum, release and metadata before B0 execution. The phrase “NIST constants” alone is not a reproducible dataset identifier.

## 2. CP3-bench tool

| Field | Value |
|---|---|
| Repository | https://github.com/CP3-Origins/cp3-bench |
| Default branch observed during preparation | `master` |
| Tool description | Benchmark tool for running datasets across symbolic-regression algorithms/methods |
| Data interface documented upstream | CSV with a column named `target`; remaining columns treated as input features |
| Environment documented upstream | Ubuntu 22.04+ and Python 3.10+ for manual setup; Docker alternative |
| Exact commit SHA | Must be frozen at implementation time |
| Licence | MIT (as displayed by GitHub at preparation time) |

The upstream README states that the tool can evaluate a dataset through `bench/evaluate_dataset.py` and that results are written to a generated results directory. Recheck the upstream instructions at the exact commit used; do not assume the default branch remains unchanged.

## 3. Things-to-bench datasets and examples

| Field | Value |
|---|---|
| Repository | https://github.com/CP3-Origins/Things-to-bench |
| Description | Example of using cp3-bench and results |
| Default branch observed during preparation | `master` |
| Exact dataset files | Pending repository-tree inspection |
| Exact commit SHA | Must be frozen before execution |
| Licence | MIT (as displayed by GitHub at preparation time) |

For every selected dataset, add a row to the frozen manifest below. Do not assume dataset counts or categories from secondary summaries; inspect the exact repository version and document what is actually present.

## 4. Frozen dataset manifest template

Complete one record per dataset:

| Field | Required value |
|---|---|
| Dataset ID | Stable local ID |
| Stage | B0, B1 or B2 |
| Upstream repository | Canonical URL |
| Upstream commit/tag | Immutable identifier |
| File path | Exact path |
| SHA-256 | Checksum of downloaded file |
| Licence | Licence and attribution |
| Target column | Exact column name |
| Feature columns | Exact ordered list |
| Target units | Explicit unit |
| Feature units | Explicit units or dimensionless |
| Reference expression | Formula and source, or UNKNOWN |
| Domain | Valid input domain |
| Split source | Published split or deterministic local split |
| Preprocessing | Exact transformations, or NONE |
| Notes | Uncertainties, correlations, limitations |

## 5. Selection policy

1. Prefer upstream benchmark datasets without modification.
2. Preserve source files and checksums.
3. Do not merge datasets or alter labels without a separate, documented derivative dataset.
4. Keep synthetic and observational datasets clearly distinguished.
5. Do not mix cosmological parameter conventions or unit systems silently.
6. Record licence and citation obligations before redistributing any data.
7. If an upstream file is large or licensed for reference only, record its retrieval procedure rather than copying it.

## 6. Source citations

CP3-bench paper citation as supplied in the upstream repository README:

Thing, M. E. & Koksbang, S. M. (2024), “cp3-bench: A tool for benchmarking symbolic regression algorithms tested with cosmology”, arXiv:2406.15531. https://arxiv.org/abs/2406.15531

Software:
- https://github.com/CP3-Origins/cp3-bench
- https://github.com/CP3-Origins/Things-to-bench

NIST:
- https://physics.nist.gov/constants
- https://physics.nist.gov/cuu/Constants/
