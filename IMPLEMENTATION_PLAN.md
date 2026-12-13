# US Accidents semester project implementation plan

We will build one notebook at a time. I write and test each notebook, you run it on the project data, and I inspect the resulting tables and figures. If a result exposes a counting, parsing or interpretation problem, I correct that notebook and identify which cells need a rerun. The reviewed output becomes the input to the next step. The research questions and full-file reference counts are in the [project plan](PROJECT_PLAN.md).

## Current checkpoint

Step 01 is reviewed. All seven reference checks passed. The [Step 01 report](reports/STEP_01_REPORT.md) documents the within-feed visibility differences and the shift to Source1-only coverage in October–December. Use January–September and Source1 year-round as coverage checks in later comparisons. Interpret the proposed November–December classification test as a Source1-only test.

**Run [Step 02 · Prepare the California cohort](notebooks/02_prepare_cohort.ipynb) next.** Use Run All with the same CSV locally or on Kaggle, using pandas 2.0 or newer. The reviewed Step 01 counts are embedded as checks. The notebook writes the cohort as Parquet when pyarrow is available and as gzip CSV otherwise. Keep the cohort for Step 03. For this review, return only `results/step02_review.zip` locally or `/kaggle/working/step02_review.zip` on Kaggle. It includes a field dictionary, row counts, missingness by feed and year, flag examples and checks against the saved cohort.

## Run Step 01

Open [01_reporting_sources.ipynb](notebooks/01_reporting_sources.ipynb). Use **Run All** in a Python notebook environment with pandas and IPython. The existing `First_Notebook.ipynb` provides the initial descriptive statistics. Step 01 can run independently from a fresh kernel.

| Where you run it | Input | What to return |
|---|---|---|
| Local Jupyter or VS Code | Open the notebook from the repo with `Dataset/US_Accidents_March23.csv` in place. If discovery fails, set `CSV_OVERRIDE` in the first code cell to the CSV's absolute path. | The notebook writes `results/step01_review.zip`. Tell me the run finished and I can inspect it in the shared repo. |
| Kaggle | Import the notebook and attach the [US Accidents dataset](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents). The notebook discovers the CSV under `/kaggle/input`. | Download `/kaggle/working/step01_review.zip` from the notebook output and attach it here or place it in the repo's `results` folder. |

The scan reads five columns in batches of 100,000 rows and retains grouped totals. If memory is tight, lower `CHUNK_ROWS` to 25,000 and rerun from the beginning. Chunk size changes memory use and runtime while preserving the totals. If a run stops before producing the ZIP, send the failing cell's traceback. If a reference check is false, return the ZIP so I can compare the actual counts with the reference.

## Notebook sequence and review criteria

| Step | What I will implement | What we inspect after your run |
|---|---|---|
| **01 · Reporting sources** | Stream the national CSV. Aggregate source × state × month × severity and tabulate California 2022 severity and visibility by source. | The ZIP should account for 7,728,394 national and 375,913 California 2022 reports. I will calculate the within-source visibility differences from the exported numerators and denominators and compare them with the pooled −2.22 percentage points. |
| **02 · Prepare the California cohort** | Read the raw file in chunks once more. Select California 2022 and write a reusable Parquet file. Parse timestamps including fractional seconds, derive local hour, weekday, quarter and calendar week, and record time zones for duration calculations. Keep raw visibility, severity and source. Flag missing fields, implausible weather values, repeated IDs and candidate duplicate events. Aggregate national field missingness by source and year during this scan. | Review a schema, data dictionary, before/after counts and examples of flagged records. Verify the Parquet row count and the Step 01 cross-tab before using derived columns. Record per-analysis eligibility flags so missing end coordinates do not remove otherwise usable reports. |
| **03 · Describe coverage and disruption** | Use the Step 01 coverage table for national monthly trends and state totals. Use the prepared cohort to summarize severity, affected distance and reported duration by source. Plot distributions with units, zero counts and missingness. | Inspect source coverage changes and incomplete calendar years. Reconcile class counts. Inspect repeated durations, daylight-saving ambiguities and the upper tails before interpreting medians, quartiles and 90th percentiles. |
| **04 · Compare times and counties** | Build weekday/hour heatmaps for mean report count per corresponding hour and high-impact share. Rank counties by report count, high-impact count and high-impact share. Export each figure's underlying counts. | Check calendar denominators, empty cells and the source mix in the highest-ranked groups. Repeat county share rankings at 500 and 1,000 reports. Report which rankings change. |
| **05 · Test the visibility comparison** | Estimate the difference in high-impact share below 3 mi versus at least 3 mi. Compute pooled and source-specific differences. Standardize to the source mix among reports with observed visibility. Use week-level counts for 1,000 fixed-seed block bootstrap replicates. | Review each numerator, denominator, weight, percentage-point estimate, 95% interval and number of usable replicates. Check that source weights sum to one. Explain whether the direction or magnitude changes after adjustment. |
| **06 · Test sensitivity** | Compare source × county × quarter groups with at least 20 reports in each visibility category. Repeat with a 1-mile cutoff, a level-4 outcome, flagged weather removed and candidate duplicates excluded. Summarize reports missing visibility separately. | Show retained counts and percentages for each visibility group. Recompute the crude difference on the same retained records so we can distinguish the effect of adjustment from a change in the population. Produce one table showing which findings persist. |
| **07 · Assemble the submission** | Build a final results notebook from reviewed outputs, assemble a report and slides, and connect each headline number to its source table. | Reproduce the final figures from a clean kernel. Select three findings with counts, scope and limitations. Include dataset attribution, run order and the software versions used. |

**Optional course extension.** If classification becomes an assignment, insert a modeling notebook after Step 06. Predict high impact among reported incidents. Train on January–August, select thresholds on September–October and evaluate on November–December. Compare logistic regression with prevalence and source-only baselines. Exclude end-of-incident information and mask weather observations recorded after incident start. Review average precision, high-impact precision and recall, and confusion matrices by source before including model results in the report.

## Files we pass between runs

- **Step 01** returns one ZIP with `run_summary.json`, `national_coverage.csv`, `ca_source_severity.csv` and `ca_source_visibility.csv`. The JSON identifies the input file, versions and checks. The CSVs let us inspect zero cells, recompute percentages and reproduce coverage charts.
- **Step 02** will produce a cohort file and a small review packet. Keep the cohort file available for Steps 03–06. When switching from Kaggle to local execution, download it once. For a new Kaggle session, attach the saved cohort as an input. Each downstream notebook will accept a configurable input path.
- **Steps 03–06** will export compact summary tables, figures and a run summary naming the input and cohort size. Return those files together after each run. A failed or surprising result stays linked to the notebook that generated it.
- **Step 07** will use the reviewed tables and figures to prepare the submission. The expected outcome is a defensible answer about reported traffic impact, including cases where adjustment weakens a pattern or the available data leave it uncertain.

**Suggested pacing.** Use week 1 for Step 01, week 2 for preparation, weeks 3–4 for descriptive, time and county analyses, weeks 5–6 for the visibility question and sensitivity checks, and weeks 7–8 for writing, reproduction and presentation. Each review determines the next notebook's details.
