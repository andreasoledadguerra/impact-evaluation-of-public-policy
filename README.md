# Impact Evaluation of Public Policy 📊

A modular Python pipeline for evaluating the causal impact of public policy interventions using randomized experimental design, statistical analysis, and reproducible data workflows.

> Although built around a public policy campaign, **the methodology is fully transferable** to commercial settings: A/B testing, customer segmentation, product intervention analysis, and more.

Scope. `main.py`covers data preparation, group assignment, sampling, bootstrap resampling, and the quiality diagnostics (representativeness and covariate balance) that precede  an effect analysis. It does not estimate treatment effects. See Methodological notes and the full methodology report(English-Español).
---

## Project Structure

```
IMPACT-EVALUATION-OF-PUBLIC-POLICY/
│
├──main.py                     # Pipeline entry point (stages 0-9)
├── config.py                  # Centralized paths (raw sources, final outputs)
├── constants.py               # Domain contants (column names, thresholds, sample size)
├── experiment.py              # Experiment orchestration ------------x
├── models.py                  # Statistical models ------------------x

│
├── bootstrap/                 # Bootstrapping modules
│   ├── __init__.py
│   └── bootstrapping_application.py # Low-level bootstrap sampling (numpy)
│   └── bootstrapping_experiment.py  # BootstrapExperiment - orchestrates sampling + stats + SMD
│   ├── bootrstrapping_results.py    # BootstrapResults - accumulates stats across replicas, percentiles CIs
│   ├── column_registry.py           # ColumnRegistry - column -> variable type (continuos / binary / categorical)
│   └── models.py                    # Pydantic models for bootstrap statistics
│   └── traceability.py              # BootstrapTraceability - per-replica seeds/scores and winner tracking

├── representativity/         
│   └── __init__.py
│   └── representativeness.py        # RepresentativenessCalculator -  sample vs. population coefficient        
│   └── smd.py                 # SMDCalculator - Standardized Mean Diffference by variable type
|
├── src/
│   ├── __init__.py
│   ├── preprocessing.py       # Data cleaning and transformation
│   ├── randomization.py       # Simple random sampling (SRS) per group
│   ├── population.py          # population's statistics
│   ├── sampleanalysis.py      # SampleAnalysis class - descriptive stats on samples
│   ├── visualization.py       # Plots and charts-----------------X
│   └── reporting.py           # Report and export generation-----X
│   └── utils.py               # Pure utility functions (mean, std, proportions)
|
├── visualizations/
│   ├── group_comparison.py    # GroupComparisonPlotter - population  vs. control vs. treatment plots
│   ├── config_plot.py         # PLotconstants (colors, figure sizes, DPI)

├── data/
│   ├── raw/                   # Original source files — never modified
│   ├── processed/             # Output of preprocessing (Parquet)
│   └── final/                 # Group-split data ready for analysis
│         ├── tables/          # Summary tables (.xlsx) and best-replica samples (.parquet)
│         ├── distributions/   # Distribution plots (.png)
│         └── traceability/    # Per-run traceability files (kept across runs)
├── notebooks/
│   └── impact_evaluation_policy.ipynb   # EDA and exploratory analysis
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```
### Input data

`config.py`expects three Excel files in data/raw :

| File | Used for |
|---|---|
| `ficha_inscriptos.xlsx`  | Registration records |
| `formularios_curso.xlsx` | Questionnaire data; source of the analysis variables except    `conurbano_interior` (see `constants.py`)
|`base_municipios.xlsx`| Municipality reference table; source of  `conurbano_interior` 


How they are combine (`src/preprocessing.py`):
1. `ficha_inscriptos`and `formularios_curso`have no shared ID, so they are concatenated *by row position*. This assumes row i in both files is the same alignement itself.
2. The result is merged with `base_municipio` , plus every column declared in `constants.py`-Age(`edad`), not read.

## Pipeline orchestration entry point - main.py

Workflow:
    0. Preprocessing: load the three sources, merge, filter (registration stage 1, solicitud adjudicado o solicitud elegible rechazadas por excedente ),compute age
    1. Statistical summary of the population
    2. Group assignment (control / treatment) + simple random sampling (SRS) of SAMPLE_SIZE per group
    3. Descriptive statistics of the SRS samples
    4. Representativeness of the SRS samples vs. the population 
    5. Bootstrapping on the SRS samples (n_replicas); per-replica statistics, representativeness, SMD and traceability; selection of the best replica per group
    6. Representativeness of the bootstrap replicas (percentile intervals)
    7. SMD balance between control and treatment (summarize across replicas)
    8. Distribution plots (population vs. control vs. treatment)
    9. Export of results


---

Group assignment: contro = state == "solicitud_adjudicada"(applicants who received the credit); treatment = state == "solicitud_elegible_rechazadas_por excedente" (eligible applicants who did not receive it for budgetary reasons).

# Outputs

| Directory (`data/final`) | Content        | Cleared before each run | 
|---|---|
|`tables/` | `bootstrap_summary_control.xlsx`, `bootstrap_summary_treatment.xlsx`, `repr_bootstrap.xlsx`, `smd_summary.xlsx`, `media_round.xlsx`, `best_control_sample.parquet`, `best_treatment_sample.parquet` |  Yes |
|`distributions/` | One `.png` per variable (KDE for cntinuous, bars for binary/categorical) | Yes|
| `traceability/` | `bootstrap_traceability_<run_id>.json`, `traceability_summary_<run_id>.xlsx` | No - history accumulates, one pair per run |


## Statistical Methods


| Method | Purpose |
|---|---|
| Simple Random Sampling (SRS) | Draw representative samples from each group |
| Mean & Standard Deviation | Descriptive statistics per variable |
| Proportions by category | Distribution of categorical variables per group |
| Representativeness coefficient| 1 - relative error of the samplemean/proportin vs. the population |
| Bootstrap resampling | Variability of every statistic across n_bootstrap replicas (default 10000); percentile confidence intervals |
| Standardized Mean Difference (SMD) | Balance check between control and treatment |
| Replica traceability | Seed and scores per replica, so anyreplica (including the selected one) can be regenerated |


**SMD**
SMD = (mean_treatment - mean_control) / pooled SD, with the pooled SD defines as sqrt((var_1 + var_2) / 2).

- Continuous / binary variables: Coen's d with the pooled SD above.
- Categorical variables: one SMD per category (dummy coding, last category as reference), summarized as the largest |SMD|. The sign of that value refers to the ingle category that produced it, so judge balance by magnitud.
- Per replica: the SMD is computed on every bootstrap replica and summarized across replicas (mean, median, 95% percentile interval). The balance label is ased on the meand SMD.

  **SMD interpretation:**

  | abs(SMD) | Balance |
  |---|---|
  | < 0.1 | ✅ Excellent — groups are comparable |
  | 0.1 – 0.25 | ⚠️ Acceptable — moderate difference |
  | > 0.25 | ❌ Imbalanced — groups differ significantly |

**Methodological notes**
- **Best replica ≠ typical sample**, best_control_sample / best_treatment_sample are, out of all bootstrap replicas, the ones with thelowest representativeness error against the population. THey will look more representative than any real sampple by construction. Use them for **descriptive illustration only**, never as input for treatment-effect estimation (use the full bootstrap distribution or the originak SRS). Every exported plot carries this warning.

- **No effect estimation.** The pipeline prepares and diagnoses samples, estimating the tratment effect is a separate, downstreram analysis.

- **Assignment mechanism.** The credit was assigned by a random drar run by the Lotería de la Provincia de BUenos Aires among eligible applicants. Te pipeline does not test the integrity of the draw; the SMD (stage 7) only checks the resulting balance. Note that, under the labeling above, the treatment - control contrast corresponds to not receiving the credit relative to receiving it.

- **Representativeness coefficient** can be unstable when the population mean is close to 0 (typicalfor low-prevalence binary/categorical variables).

- **Variable typing.** relacion_de_parentezco_con_jefe_del_hogar and conurbano_interior declare a single category in CAT_CONDITIONS, so they behave like binary indicators but are processed as categorical.

- **Skewed variables.** Continuous variables such as ingreso_anual_hogar are summarized with mean/SD, which is sensitive to heavy tails.

Details and the full list of limitations: docs/methodological_report_pipeline.md (English), docs/informe_metodologico_pipeline.md(Español).


## Setup

```bash
# Clone the repository
git clone https://github.com/andreasoledadguerra/impact-evaluation-of-public-policy.git
cd impact-evaluation-of-public-policy

# Create and activate virtual environment
python -m venv env
source env/bin/activate        # Mac/Linux
env\Scripts\activate           # Windows

# Install dependencies
pip install -r requirements.txt
```

---

## Usage 
1. Place the three source files in data/raw (see Input data).
2. Run from the project root (import suhas `from config import...` and `from src..`assume it):

```bash

python main.py
```

Configuration lives in `constants.py` (`RANDOM_STATE`, `SAMPLE_SIZE`, and the variable taxonomy) and `config.py`(paths). The number of bootstrap replicas is the `n_bootstrap`argument of `BootstrapExperiment` (default 10000; a warning is logged below 1000).

## Requirements
Python 3.10 or newer (the code uses X | Y type unions) and Pydantic v2 (`model_validator`, `computed_field`).

```
pandas
numpy
scipy
matplotlib
seaborn
openpyxl
pyarrow
python-dateutil
```

## License

MIT License — see `LICENSE` for details.