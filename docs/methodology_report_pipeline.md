# Methodology of the Public Policy Impact Evaluation Pipeline

**From `main.py` to the results: design, assumptions and limitations**

---

## 1. SUMMARY

This document describes the statistical methodology implemented in the impact evaluation pipeline(`main.py` and the modules it orchestrates).It is intended as a reference for anyone who needs to evaluate, reproduce or extend the analysis. It covers, in the order the code executes them: data lineage, groupe assignment, sampling, bootstrap resampling, representativeness and balance checks, and the artifacts the pipeline produces.

The pipeline prepares the impact evaluation of a public policy from two groups(control/treatment). It uses bootstrap resampling to characterize sampling variability and to validate the representativeness and balance of the samples against the source population. It does not estimate the causal effect of the treatment: it is a pipeline for preparation, sampling and sample-quality diagnostics, and effect estimation is a separate, downstream analysis. The design is randomized: the credit was assigned by a random draw among eligible applicants(section 2).

---

## 2. Study design

The benefit being evaluated is a credit. Among eligible applicants, those who received it were selected through a random draw run by the Lotería de la Provincia de Buenos Aires, eligible applicants who were not drawn did not receive it for budgetary reasons (not enough slots for the demand). Becasue assignment was decided by a random draw, the design is randomized: in expectation, the groups are comparable in their observable and unobservable characteristics, whic is what makes it possible to build the counterfactual scenario (itt is not possible to observe, in the same person,what would have happende with and without the benefit).

Group assignment comes from the administrative state of each application (`randomization.py`):

- **Control**: `state == "solicitud_adjudicada"` — applicants who received the credit..
- **Treatment**: `state == "solicitud_elegible_rechazadas_por_excedente"` — eligible applicants who did not receive it for budgetary reasons.

**Note on interpretation.** Under this labeling, "treatment" is the group that did not receive the credit. The treatment - control contrast (in the SMD of section 9 and in any later effect estimate) therefore corresponds to not receiving the credit relative to receiving it; its sign is the opposite of the effect of receiving it.

**What the pipeline assumes.** The validity of the comparison rests on the integrity of the draw and on the `state`field faithfully reflecting its outcome. Both happen upstream of the code and this pipeline does not test them; whta it does allow is an empirical check of the resulting balance (section 9).

---

## 3. Data sources and lineage

Three sources combined in `preprocessing.py` (`ProcessedDataframe.concatenate_df`):

| Source | What is known from the code | Combined method |
|---|---|---|
| `ficha_inscriptos.xlsx` | Concatenated by position with `formularios_curso`; the code does not document which of the two files provides `etapa_inscripcion`, `state`, `fecha_de_nacimiento` y `fecha_carga` and `municipio`| — |
| `formularios_curso.xlsx` | According to `constants.py`, the analysis variables com from here, except  `conurbano_interior` | Positional concatenation(`axis=1`) with `ficha_inscriptos` |
| `base_municipios.xlsx` | According to `constants.py`, `conurbano_interior` comes from here | `merge` on the`municipio` key |

**Two lineage ssumptions, made explicit and backed by code safeguards, not only by intent:**

1. **`ficha_inscriptos` and`formularios_curso` donot share an ID column.** The combination is positional: row *i* of one file is assumed to be the same person as row *i* of the other.  (`len(df_2) == len(df_3)`, verificado antes del concat); si no coinciden, el pipeline se detiene en vez de producir un dataset desalineado en silencio.

2. **The merge with `base_municipios` depends on the quality of `municipio` as a free text key.**  Before merging, the key is normalized (whitespace trimmed, case folded) on both sides, and it is checked to be unique in `base_municipios` — a duplicated key there would multiply people in the final dataset, and an unnormalized key would leave `conurbano_interior` as `NaN` for anyspelling variation of the municipality name. Both checks fail explicitly (`ValueError`) instead of producing a corrupted dataset without warning.

---

## 4. Taxonomía de variables

`constants.py` classifies each variable into one of three types, each with different statistical implications (`bootstrap/models.py`, `column_registry.py`):

| Type  | Variables | Statistic | Validation |
|---|---|---|---|
| **Continuous** | `ingreso_anual_hogar`, `edad`, `personas_por_ambiente` | mean, standard deviation, variance (ddof=1) | var ≈ std² (rtol 1e-5) |
| **Binary** | `escenario_vulnerabilidad_social`, `paredes_ext_revocadas` | proportion *p* | var ≈ p(1-p) (Bernoulli consistency, rtol 1e-5) |
| **Categorical** | `sexo_dni`, `relacion_de_parentezco_con_jefe_del_hogar`, `conurbano_interior` | proportions per category + residual "otros" (others) | Σ proportions ≈ 1.0 (atol 1e-5) |

Three methodological observations on this classification — not bugs, but design decisions with a statistical cost to keep in mind:

- **Two of the three categorical variables are binary** `relacion_de_parentezco_con_jefe_del_hogar` sdeclares only the category`"Soy jefa(e)"` (the rest falls into "otros"), and `conurbano_interior` declares only `"Conurbano"` (the rest, presumably "Interior", falls into  "otros"). Treating them as categorical instead of binary excludes them from the Bernoulli consistency validation that `escenario_vulnerabilidad_social`/`paredes_ext_revocadas`do have, and exposes them to the stability problem described in the next point without that additional safety net.

- **The representativeness coefficient(`1 - error_relativo`).is unstable when the population mean is close to 0.** A small absolute error produces a large relative error when divided by a small mean — a real risk for low-prevalence categorical/binary variables. The pipeline neither filters nor transforms to mitigate this; it inherits it as is for any low-prevalence variable.

- **`ingreso_anual_hogar` is typically a heavy-tailed variable.** Summarizing it with raw mean/standard deviation/CV (as the pipeline does, like any other continuous variable) is sensitive to that skewness — a common practice in the income/household literature is to work on a logarithmic scale, or to report the median/interquartile range alongside. The pipeline does not do this; it remains a recommendation for anyone interpreting`ingreso_anual_hogar` specifically.

---

## 5. Preprocesamiento

`ProcessedDataframe` (`preprocessing.py`), tres pasos encadenados manualmente (no automáticos en `__init__`):

1. **`concatenate_df()`** — data lineage, section 3.
2. **`filter_df()`** — keeps only `etapa_inscripcion == 1` and `state` in {`solicitud_adjudicada`, `solicitud_elegible_rechazadas_por_excedente`}. This filter defines the analysis population (people in registration stage 1 whose application was adjudicated or eligible but rejected for surplus) and, together with `randomization.py`, the control/treatment partition.
3. **`calculate_age()`** — derives `edad` from `fecha_de_nacimiento` and `fecha_carga` (`dateutil.relativedelta`, in completed years). Unparseable dates (`errors="coerce"`) yield `NA`
---

## 6.  Initial simple random sampling (SRS)
 
`randomization.py` draws a fixed-size simple random sample (`SAMPLE_SIZE`, `constants.py`) from each group, without replacement and with a fixed seed (`RANDOM_STATE`). This SRS (`srs_c`, `srs_t`) is the basis for everything that follows — bootstrap included. The bootstrap resamples *this* fixed sample; it does not draw new samples from the population at each replica. It is a source of sampling variance **conditional on the SRS already drawn**, not an independent re-estimation of the original sampling error of the SRS.
 
On this SRS, `SampleAnalysis`/`GroupSummary` compute standard descriptive statistics (mean/standard deviation, proportions per condition), and `RepresentativenessCalculator` evaluates its representativeness against the full population (section 8).

---

## 7.  Bootstrap resampling
 
`BootstrapExperiment.run_bootstrap()` (`bootstrap/bootstrapping_experiment.py`) generates `n_bootstrap` replicas (default 10,000; the code itself warns if it is set below 1,000) by resampling `srs_c`/`srs_t` with replacement. Each replica has its own seed derived from `numpy.random.SeedSequence(RANDOM_STATE)`, which makes every replica individually reproducible without redoing the whole process (see section 11).
 
For each replica, the statistics corresponding to each column's type (section 4) are computed and accumulated in `BootstrapResults`, which at the end summarizes the full distribution (not just a point): percentiles and a confidence interval (95% by default) over the `n_bootstrap` replicas, for mean/standard deviation/variance (continuous and binary variables) or for the proportion of each category (categorical variables).

---

## 8. Representativeness validation
 
`RepresentativenessCalculator` compares the mean (or proportion) of each variable in a sample against the full population:
 
```
relative_error             = |sample_mean - population_mean| / population_mean
representativeness_coef    = 1 - relative_error
```
 
A coefficient close to 1 indicates high representativeness; it can be negative if the relative error exceeds 100% of the reference mean (see the stability warning in section 4). It is applied at two points:
 
- **On the SRS** (a one-off evaluation, before the bootstrap).
- **On each bootstrap replica** (`evaluate_replica`), later summarized with the same percentile/CI scheme as the rest of the pipeline (`summarize_bootstrap_replicas`).
 
In both cases the pipeline logs a warning if it finds negative coefficients, but does not interrupt execution.

---

## 9. Standardized mean difference (SMD)
 
It complements representativeness (sample vs. population) with **balance between groups** (control vs. treatment) — the relevant question for any later causal comparison: how similar are control and treatment to each other on the baseline variables?
 
In a randomized design the expected SMD is zero: high values are a sign of sampling chance or of a problem upstream (for example, in data lineage or in how the draw was applied) and warrant a review.
 
```
SMD = (treatment_mean - control_mean) / pooled_SD
```
 
with the exact formula depending on the variable type (`representativity/smd.py`, `SMDCalculator`):
 
- **Continuous / binary**: Cohen's *d* with pooled standard deviation, `sqrt((var₁ + var₂) / 2)`.
- **Categorical**: one SMD per category via *dummy* coding (k-1 categories, the last one as reference), summarized as the maximum `|SMD|` across categories — a common way to summarize balance for nominal variables with more than two levels. The sign of that value refers to the single category that produced it, so balance should be judged by magnitude.
 
**As with the rest of the pipeline, the SMD is not a point value from a single sample: it is computed per bootstrap replica and summarized with percentiles/CI** (`replica_smd` + `summarize_bootstrap_replicas`, same pattern as section 8). The balance interpretation, applied to the mean SMD, uses empirical thresholds in common use in the covariate-balance literature (rules of thumb, not a statistical test):
 
| \|mean SMD\| | Balance | Label in `smd_summary.xlsx` |
|---|---|---|
| < 0.10 | Excellent | `excelente` |
| 0.10 – 0.25 | Acceptable | `aceptable` |
| > 0.25 | Imbalanced | `desequilibrado` |
 
The pipeline logs a warning (without interrupting execution) if any variable is "imbalanced" on average.

---

## 10. Selection of the "best replica" for descriptive reporting
 
Out of the `n_bootstrap` replicas generated, the pipeline identifies the control replica and the treatment replica with the **lowest average representativeness error against the population** (ranking by average percentile across all variables, `_best_replica_index`) and uses them for the distribution plots (section 12) and as a reference export (`best_control_sample.parquet` / `best_treatment_sample.parquet`).
 
**This requires an explicit warning, central to any scientific reading of the pipeline**: by construction, these are not typical samples. They are, out of thousands of candidates, the one that most resembles the population — chosen on purpose by that criterion. They will systematically look *more* representative than any real sample, the SRS included. Their intended use is exclusively descriptive/illustrative. **They must not be used as input to a causal effect estimate** — for that, the full bootstrap distribution (section 7) or the original SRS (section 6) should be used, since they do not carry this selection bias. The pipeline leaves this warning both in the code (`run_bootstrap`) and in every exported plot (footer).
 
Additionally, and for diagnostic purposes only, the pipeline also identifies which replica would have been best *for each individual variable* (not the aggregate) — useful to see whether the aggregate balance is dominated by a few variables, but with no effect on which sample is plotted or exported.

---

## 11. Traceability and reproducibility
 
`BootstrapTraceability` (`bootstrap/traceability.py`) records, per replica: the seed that generated it and its representativeness statistics (per variable and aggregate). This enables two things without having to keep all `n_bootstrap` replicas in memory or on disk:
 
- **Regenerating any specific replica** from its seed (`regenerate_indexes`), the winning one included, for later auditing.
- **Reporting which replica won and why** (`to_summary_df`) — with two separate, non-interchangeable metrics: the raw representativeness coefficient (which is the actual criterion only in the per-variable rows) and the percentile-based selection score (which is the actual criterion only in the aggregate row). Coefficients of variables of different type/scale are not averaged for the aggregate — the same problem that motivated using percentiles as the selection criterion in the first place.
 
The traceability artifacts are saved with a run timestamp (`run_id`) in a directory that is **not cleared between runs** (unlike the results tables), so that run history accumulates instead of being lost.

---

## 12.Visualizations
 
`GroupComparisonPlotter` (`visualizations/group_comparison.py`) generates, per variable: an overlaid KDE (Population/Control/Treatment) for continuous variables, or a bar chart of proportions for binary/categorical variables. Every plot includes the warning footer mentioned in section 10.

---

## 13.Exported artifacts
 
Per run, in `data/final/`:
 
| Directory | Content |
|---|---|
| `tables/` | Bootstrap summaries (control/treatment), representativeness (SRS and bootstrap), SMD, SRS descriptive statistics, best samples (`.parquet`) — cleared before each run |
| `distributions/` | Distribution plots (`.png`) — cleared before each run |
| `traceability/` | Traceability JSON + summary of winning replicas, with `run_id` — **not** cleared, history is kept across runs |

---

## 14. Methodological limitations and open considerations
 
A consolidated summary of what was pointed out in the previous sections, so that it is in one place:
 
1. **Integrity of the draw not verified.** The validity of the control/treatment comparison rests on the draw having been applied as described in section 2; that happens upstream of the code and this pipeline does not test it (the SMD of section 9 only allows reviewing the resulting balance).
2. **Selection bias in the "best" samples.** `best_control_sample`/`best_treatment_sample` are optimized by design to resemble the population; exclusively descriptive use (section 10).
3. **Instability of the representativeness coefficient near a population mean ≈ 0** — it mostly affects low-prevalence categorical/binary variables (section 4).
4. **Binary-as-categorical classification** in two of the three `CAT_CONDITIONS` variables, without the Bernoulli consistency validation that explicit binary variables have (section 4).
5. **Heavy-tailed variables** (`ingreso_anual_hogar`) summarized with statistics that are sensitive to skewness (section 4).
6. **Dependence on the quality of `municipio` as a free-text key** — mitigated with normalization and a uniqueness check, but the actual coverage of `base_municipios.xlsx` against the municipalities present in the data is not guaranteed by the code (section 3).
7. **The bootstrap is conditional on the SRS already drawn** — it does not re-estimate the sampling error of the original SRS draw (section 6).
 
None of these points is, on its own, a reason to discard the pipeline — they are assumptions and design decisions that any use of its results for research or public policy purposes should have explicit, not implicit.
 

---

## 15. Appendix: reproducibility
 
- **Seed**: `RANDOM_STATE` (`constants.py`) fixes the initial SRS; `numpy.random.SeedSequence` derives one child seed per bootstrap replica, recorded individually in `traceability/`.
- **Package structure**: `bootstrap/` (experiment, results, traceability, column registry, Pydantic models), `representativity/` (representativeness, SMD), `src/` (preprocessing, randomization, group summary, utilities), `visualizations/` (plots).
- **Entry point**: `main.py`, function `main()`, no command-line arguments — configuration lives in `constants.py` (which variables) and `config.py` (data paths).
- **Dependencies**: pandas, numpy, pydantic, matplotlib, seaborn, openpyxl, pyarrow, python-dateutil.
 
Validation performed: the pipeline (full `main()`) was run end to end against synthetic data that preserves the column structure and the source lineage described in section 3, with a reduced number of bootstrap replicas (50) for computation time. The edge cases of the `base_municipios` merge (misaligned rows, unnormalized key, duplicated key) were tested separately, and the SMD balance labels were tested on `SMDCalculator` with purpose-built statistics (including a strong imbalance). This verifies that the code works; it does not establish the statistical validity of any result on real data.
