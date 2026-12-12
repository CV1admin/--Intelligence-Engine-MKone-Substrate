# SNQ-BENCH-001 — Evaluation protocol

**Protocol status:** Proposed, not executed  
**Protocol version:** 0.1.0  
**Primary principle:** identical data and evaluation conditions for every candidate.

## 1. Research question

Can the SNQ candidate recover known mathematical relationships and/or improve prediction on held-out scientific data compared with (a) the exact/reference formula and (b) symbolic-regression methods supported by CP3-bench?

A result on synthetic data establishes only performance on those synthetic tasks. A result on cosmology data establishes only performance on the selected cosmology tasks and data regime. Neither alone validates a new physical theory.

## 2. Prerequisite: define SNQ

Before any run, record:

- Full name and meaning of SNQ.
- Source repository and immutable commit SHA or release.
- Executable entry point and dependency lockfile.
- Model class: symbolic regression, numerical predictor, hybrid, or other.
- Input/output schema and units.
- Search space, operators, constants and constraints.
- All hyperparameters and tuning procedure.
- Randomness sources and seed controls.
- Resource limits and hardware.
- Whether the model receives physical priors or reference-equation information.

If SNQ is not a symbolic-regression method compatible with the CP3-bench interface, implement a thin adapter without changing the benchmark's data or scoring semantics. Document adapter code and tests. Do not silently give SNQ extra features or information.

## 3. B0 — NIST/CODATA reference and dimensional checks

Use NIST's published recommended values and metadata as the authoritative reference for the selected CODATA release. Record the release explicitly; do not mix releases.

For each selected constant, capture:
- Symbol and definition.
- Numerical value and unit.
- Standard uncertainty, where provided.
- Correlation/covariance information, where applicable.
- Source URL, retrieval date and file checksum.

Separate exact defining constants of the SI from experimentally determined adjusted constants. Do not assign uncertainty to exact defining values. For adjusted values, preserve published uncertainty and correlation information.

B0 checks:
1. Parse and reproduce selected reference values within stated precision.
2. Verify unit conversions independently.
3. Check dimensional homogeneity of every candidate equation.
4. Check applicable algebraic/physical identities.
5. Propagate uncertainty when comparing derived quantities.

B0 is a data-integrity and physics-consistency gate, not evidence of symbolic-regression superiority.

## 4. B1 — Synthetic equation recovery

Use the synthetic datasets distributed by the upstream Things-to-bench project, subject to verifying their current contents, provenance and licence.

For each dataset:
- Preserve the upstream data unchanged.
- Record upstream repository commit, file path, checksum and metadata.
- Identify the generating/reference expression from the upstream documentation or source.
- Identify all input columns and target column.
- Record units, domain and sampling design when available.
- Separate training, validation and test data before model fitting or tuning.

Do not reconstruct or infer a ground-truth expression from the test data. If the reference expression is not documented, label exact equation recovery as unavailable for that dataset.

## 5. B2 — Cosmology benchmark

Use the cosmology datasets supplied or referenced by the CP3-bench/Things-to-bench project. Freeze the exact dataset subset and provenance before execution.

For each dataset, document:
- Physical problem and observable.
- Input features, target, units and transformations.
- Reference/known equation and its domain of validity.
- Data generation or observational provenance.
- Measurement errors/covariance if supplied.
- Any preprocessing already applied upstream.

Do not treat a fitted approximation as an exact physical law. Respect the stated validity domain of each reference equation.

## 6. Baselines

Run, where applicable:

A. **Reference formula:** evaluate the documented known equation directly on the same held-out inputs. This is the principal scientific comparator.

B. **CP3-bench methods:** run the symbolic-regression methods supported by the frozen CP3-bench version. Record exactly which methods installed and completed successfully. Do not report failed/unavailable methods as results.

C. **SNQ:** run the frozen SNQ version through the documented interface.

All methods must receive the same permitted input features and the same train/test partitions. If an algorithm requires a different data interface, the adapter must preserve information equivalence.

## 7. Splits and leakage prevention

Preferred split policy is the dataset's published split if it exists and is justified. Otherwise, define a deterministic split before fitting. For sampled curves or correlated observations, use domain-aware or grouped splits rather than random row splitting where random splitting would leak near-duplicate information.

- Training set: model fitting.
- Validation set: hyperparameter/model selection.
- Test set: one-time final evaluation after choices are frozen.

Record split indices or a deterministic split-generation script and seed. Do not inspect test performance during tuning. Any change after test inspection requires a new held-out split or dataset and must be disclosed.

## 8. Metrics

Report at minimum:
- RMSE and MAE in target units.
- R-squared where mathematically meaningful; report undefined cases rather than coercing them.
- Normalised error only with an explicit denominator definition.
- Exact/symbolic expression recovery where a known generating expression exists.
- Dimensional consistency and domain validity.
- Expression complexity (operator count, term count and expression-tree size; define the counting convention).
- Runtime, peak memory and hardware/software environment.

For uncertainty-aware datasets, report the relevant uncertainty-weighted metric only when the uncertainty model is documented. Include confidence intervals or repeated-run dispersion where appropriate.

Never compare raw RMSE values across targets with different units or scales without an explicit normalisation and rationale.

## 9. Statistical comparison and decision

Predeclare one primary held-out metric per dataset before running models. Report all secondary metrics as secondary.

A claim of improvement requires:
- Lower held-out error than the reference formula or a clearly defined comparator;
- A paired uncertainty analysis appropriate to the data structure;
- No material violation of units, constraints or domain of validity;
- No leakage or unequal access to information;
- Reproducibility from the recorded artefacts.

A more complex equation with no meaningful predictive gain is not an improvement. If the reference formula is exact by construction for a synthetic dataset, its error should be at numerical precision; SNQ cannot claim a scientific win by fitting noise or exploiting the data generator.

## 10. Outcome labels

- **PASS — benchmark task:** all required checks pass and the prespecified criterion is met.
- **FAIL — benchmark task:** the criterion is not met or a required validity check fails.
- **INCONCLUSIVE:** insufficient data, unresolved provenance, unstable results or uncertainty too large to decide.
- **NOT RUN:** implementation or environment prerequisites are absent.

These labels apply per dataset and per gate. Do not collapse mixed outcomes into a single headline score without a predeclared aggregation rule.

## 11. Reporting

Publish:
- Protocol version and timestamp.
- Repository commits and software versions.
- Dataset source, version, checksums and licences.
- Exact commands and environment lockfiles/container digest.
- Seeds, splits and configuration files.
- Raw predictions and reference outputs.
- Equations in machine-readable and human-readable forms.
- Metrics, uncertainty calculations and failed runs.
- Logs and independent reproduction result.

## 12. Stop conditions

Stop and mark the run NOT RUN or INCONCLUSIVE if:
- SNQ implementation identity is unresolved.
- Dataset provenance or licence is unclear.
- Reference equation or units are ambiguous.
- Test data leaked into tuning.
- CP3-bench version or dependencies cannot be frozen.
- A required baseline cannot be executed and the omission would invalidate the comparison.
