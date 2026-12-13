# When do reported US crashes disrupt traffic most?

**Introduction to Data Analytics semester project · Humais Ali and Ali Khan**

**Research question.** Among reported crashes, how does the share assigned high traffic impact vary with visibility, time of day and location? How much of each observed difference persists when we compare reports from the same source, place and period?

The intended reader is a transportation analyst reviewing incident reports. The final report should let that reader identify periods with many reports, distinguish them from periods with an unusually high share of disruptive reports, and see how much confidence to place in each comparison.

## What one row can tell us

The team selected the March 2023 US Accidents CSV. Moosavi and colleagues assembled reports from traffic feeds and enriched them with weather, nearby road features and daylight information. Their 2019 paper describes an earlier 2.25-million-record release. Use the paper for its collection methodology and the local CSV for results. [Original methods paper](https://arxiv.org/html/1906.05409v1) · [March 2023 dataset](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents)

One row represents an incident report. `Severity` orders the reported disruption to traffic from 1 through 4. This project defines **high impact** as level 3 or 4 and retains the four-level distribution so readers can inspect that choice. The file contains no injury counts, deaths, vehicle miles traveled or observations of uneventful trips. A finding such as “8% of reports in this group had high impact” has a measurable denominator. A driver's probability of crashing in that condition would require exposure data. [Severity and end-time definitions](https://doi.org/10.1371/journal.pone.0316289)

| Field family | Examples from this release | Analytical use |
|---|---|---|
| Identity and reporting | ID, Source, Description | Check repeated IDs, compare provider coverage, read a few unusual records in context. |
| Incident timing | Start_Time, End_Time, Timezone | Extract local hour, weekday and month. Elapsed time estimates the reported traffic-impact window. |
| Location and extent | State, County, City, Start_Lat, Start_Lng, Distance(mi) | Compare locations and summarize affected road length. Pair county and city names with state. |
| Weather | Airport_Code, Weather_Timestamp, Visibility(mi), Weather_Condition, Precipitation(in) | Check observation timing and quantify missing measurements. Weather represents conditions at a reporting station. |
| Road environment | Junction, Crossing, Stop, Traffic_Signal | Describe nearby mapped features. A signal flag alone cannot establish signal status or driver behavior. |
| Light | Sunrise_Sunset and three twilight definitions | Use Sunrise_Sunset for the main day/night split. Use civil twilight to test sensitivity near dawn and dusk. |

## What the local file already shows

A CSV-aware scan of every record in `Dataset/US_Accidents_March23.csv` found **7,728,394 reports, 46 columns and 49 state codes including DC**. The earliest recorded start is January 14, 2016 and the latest is March 31, 2023. Label both endpoint years as partial. Record counts rose from 718,093 in 2017 to 1,762,452 in 2022. Changes in reporting coverage can contribute to that difference. California has 1,741,433 reports, Florida 880,192 and Texas 582,837. These are counts within this release.

Severity levels 1 through 4 contain **67,366**, **6,156,981**, **1,299,337** and **204,710** reports respectively. Combining levels 3 and 4 gives **1,504,047 / 7,728,394 = 19.46%** high impact. Reporting source changes what that pooled figure describes.

| Source | Reports | High impact | High-impact share | Reports with end latitude |
|---|---:|---:|---:|---:|
| Source1 | 4,325,632 | 351,813 | 8.13% | 4,325,632 |
| Source2 | 3,305,373 | 1,121,335 | 33.92% | 0 |
| Source3 | 97,389 | 30,899 | 31.73% | 0 |

Requiring an end latitude would silently turn a national analysis into a Source1 analysis. Differences between feeds could reflect which roads or incidents they cover, when they contribute data, or how severity is assigned. The CSV alone cannot distinguish these explanations.

**Proposed case study.** Use national aggregates to describe coverage, then use all **375,913 California reports starting in 2022** for detailed comparisons. California supplies the largest state sample, and 2022 gives the team a full calendar year. Source1 contributes 338,937 reports to this cohort, with just 3,035 high-impact reports, all level 4. Source2 contributes 32,312 reports, including 11,351 high-impact reports. Source3 contributes 4,664 reports, including 1,117 high-impact reports. Keep the source labels as published.

**A starting result worth investigating.** In that cohort, 205 of 10,996 reports with visibility below 3 miles had high impact (**1.86%**), compared with 14,514 of 355,611 reports at or above 3 miles (**4.08%**). Among the 9,306 reports missing visibility, 784 had high impact (**8.42%**). These are unadjusted results. They motivate a concrete question for the semester: does the apparent 2.22-percentage-point gap survive a comparison of the same reporting sources, seasons and counties? A reversal, attenuation or persistent difference would each answer the question.

## Data preparation and reproducibility

The existing notebook already calculates shape, missing counts and descriptive statistics. Its affected-distance median is **0.03 mi**, mean **0.562 mi**, upper quartile **0.464 mi** and maximum **441.75 mi**. Summarize extent with a median, interquartile range and upper percentile. Show the zero-distance share separately and read example descriptions near the upper tail before interpreting the longest records. Lead the severity analysis with category counts because adjacent levels need not represent equal increments in delay.

1. Read selected CSV columns in pandas chunks of about 100,000 rows. Aggregate counts by source, month, state and severity in each chunk, then sum counts before computing percentages. Save the cohort filter, package versions, file size, row count and a fixed random seed with the notebook. Use every eligible record for reported totals. For interactive scatterplots, sample only after filtering and label the plotted sample size.
2. Parse timestamps with support for fractional seconds. Count failed parses. Use local clock time for hour-of-day charts. For elapsed minutes, apply the recorded timezone, flag ambiguous daylight-saving transitions and exclude unresolved or negative intervals from duration summaries. Record how many rows each rule affects.
3. Check ID uniqueness and conflicting records per ID. Inspect candidate repeated events with matching start time and rounded coordinates across sources. Two reports can describe nearby distinct events. Keep uncertain pairs flagged and repeat the primary comparison excluding them.
4. Measure missingness by source and year before selecting columns. The starter notebook counts **3,402,762** missing values in each end-coordinate field, **2,203,586** in precipitation, **1,999,019** in wind chill and **177,098** in visibility. Use start coordinates for maps. Treat missing precipitation as unknown and report missing visibility as its own group. Use question-specific denominators so an absent end coordinate does not remove a valid severity observation.
5. Check valid severity codes, coordinate ranges, constant road flags, and weather units. The notebook records maxima of **207°F** and **1,087 mph**. Inspect station, timestamp and neighboring observations for those extremes. Flag suspect measurements, retain the incident for unrelated analyses and compare weather results with and without flagged observations.
6. Maintain a row-count ledger from raw reports to each figure. For every derived variable, record its input, units, formula and missing-value rule. Verify that severity counts and source totals both sum to the same cohort size.

## Research goals, methods and expected outputs

| Goal | Method | What the team should deliver |
|---|---|---|
| Establish where the data support comparisons | Count reports and severity levels by source, state and month. Mark partial years and apparent gaps. | A monthly feed-coverage chart and a state table. Explain one case in which changing the denominator changes the interpretation. |
| Find when California's reporting workload peaks | Build 7-by-24 weekday/hour grids. Divide counts by the number of occurrences of each weekday in 2022 for mean reports per corresponding hour. Build a second grid of high-impact reports divided by all reports in each cell. | Two aligned heatmaps with different units. Identify the busiest time block and the block with the largest high-impact share, with counts and a source breakdown for both. |
| Locate concentrations of high-impact reports | Rank California counties by total reports, high-impact count and high-impact share. Check county coverage by month and source. For share rankings, start with counties having at least 500 reports and repeat at 1,000. | A county comparison figure with denominators. Explain whether the top counties change with the metric or inclusion threshold. |
| Test the visibility finding | Compare below 3 mi with at least 3 mi within source. Repeat across quarters and counties with observations in both groups. Retain a separate missingness table. | A table of crude and adjusted percentage-point differences, support counts and uncertainty. Record whether the sign changes and which comparisons have limited support. |
| Characterize disruption beyond its label | Within each source, summarize reported duration and affected distance by severity using median, quartiles and 90th percentile. Inspect zero distances and frequently repeated durations. | A distribution figure and a statement about how well labels distinguish observed duration or extent within each feed. Report any severity levels absent from a feed. |

**Primary comparison protocol.** Define the visibility contrast as high-impact share below 3 mi minus share at or above 3 mi. Treat 3 mi as a project cutoff. Compute both shares within each source, then combine the source-specific differences using the source proportions among California 2022 reports with observed visibility. This estimates the difference at a common source mix. For the geographic and seasonal sensitivity check, repeat with source × county × quarter strata. Restrict both comparison groups to strata with at least 20 observations per visibility group and disclose the retained fraction for each group. Treat a materially narrower supported population as a separate result. Repeat at a 1-mile cutoff and with level 4 alone.

For uncertainty, resample calendar weeks as blocks, retaining all reports in each sampled week, and recalculate the contrast for 1,000 replicates with a fixed seed. Report the central 95% interval and the number of usable replicates. For speed, first aggregate numerator and denominator by week, visibility and adjustment stratum. Keep the eligible strata and reference weights fixed and flag replicates lacking a required group. The interval summarizes variability across observed weeks. It cannot quantify bias from missing reports. Keep the visibility comparison primary and label the remaining comparisons exploratory.

## Proposed eight-week schedule for two people

| Week | Work | Evidence of completion |
|---|---|---|
| 1 | Reproduce the national profile. Agree on the research question and cohort. | Both partners independently recover 7,728,394 national rows and 375,913 case-study rows. |
| 2 | One partner builds chunked ingestion and time features. The other audits source coverage, weather fields and repeated records. | A data dictionary, cleaning ledger and a cohort table with exclusions explained. |
| 3 | Extend the starter notebook with univariate distributions and source-level summaries. | Severity counts reconcile. Distance and duration figures show units, missingness and the treatment of extreme values. |
| 4 | Divide the temporal and county analyses between partners. Exchange figures for review. | Each figure states population, period, numerator and denominator. Every ranked group shows its sample size. |
| 5 | Compute the primary visibility comparison, adjustment and week-based intervals. | Reproduce the crude percentages above from raw inputs and explain any change after adjustment. |
| 6 | Test sensitivity to visibility cutoff, missing weather, level-4 outcome, source and duplicate handling. | A compact table shows which conclusions survive each change and how many reports remain. |
| 7 | Draft the report around three answered questions. Add the optional model only if the course calls for classification. | One partner can reproduce the other partner's figures from a fresh notebook run. |
| 8 | Prepare slides and rehearse the defense. | Deliver a runnable notebook, a report with cited methods and limitations, and presentation slides that trace each headline number to a table. |

**Optional classification assignment.** Predict high impact for an already reported incident using local hour, weekday, location, road features and weather observed by the incident start. Exclude ID, narrative text, end fields, duration and affected distance because they identify records or may encode later information. Mask weather measured after the start or with unknown observation time. In California 2022, train on January–August, tune on September–October and evaluate once on November–December. Fit imputers and category encoders using training data only. Compare logistic regression against a constant training-prevalence baseline and a source-only baseline. Report average precision, high-impact precision and recall at a validation-selected threshold, and a test confusion matrix, both overall and by source where classes permit. A weak result still answers whether these features add information beyond the feed.

**First notebook milestone.** Starting from the current pandas notebook, select California rows whose start timestamp begins with 2022. Cross-tabulate Source against Severity, including all four columns even when a count is zero. Recreate the three visibility groups and add the high-impact count and denominator for each source–visibility pair. This single table provides the first test of whether the pooled visibility result tells the same story within each feed.
