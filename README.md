# Students-Social-Media-and-Mental-Health
Excel dashboard analyzing how social media usage relates to student sleep, stress, and mental health across 4,998 records. Formula-driven, fully editable.
# Student Social Media Use \& Mental Health — Excel Dashboard

## What question I was answering

How does students' social media usage (time spent, platform, purpose) relate to their sleep, study habits, stress levels, and self-reported mental health score?

## Data source

Student Social Media \& Mental Health dataset — 4,998 student records across 13 fields (age, gender, country, academic level, platform used, daily usage hours, daily unlocks, study hours, physical activity, sleep hours, stress level, mental health score).
*(https://www.kaggle.com/datasets/shivasingh4945/student-social-media-and-mental-health-impact?resource=download)*

## What I did

* Cleaned and structured the raw dataset as an Excel Table (`RawData`) so all downstream analysis recalculates automatically when new rows are added.
* Built a `Summary` sheet using `AVERAGEIF(S)` / `COUNTIF(S)` formulas to aggregate mental health score, sleep, study hours, and usage across platform, stress level, academic level, and usage-hour buckets.
* Built a `Dashboard` sheet with KPI cards (total students, average mental health score, average daily usage, average sleep, % of students in the "Very High" stress bracket) and four charts summarizing the key relationships.
* No hardcoded numbers — every KPI and chart is formula-driven off the raw table, so the workbook is fully editable and re-usable with new data.

## What I found

* Students in the **"Very High" stress** bracket report the lowest average sleep and the lowest mental health scores of any group.
* Average daily social media usage climbs sharply as usage buckets increase (0–2 hrs vs. 8+ hrs), and mental health score trends downward across the same buckets.
* Platform choice shows a modest but visible split — platforms associated with passive scrolling/entertainment use skew toward higher usage hours and lower mental health scores than networking/education-oriented platforms.
* Academic level shows a smaller effect than stress level or usage bucket, suggesting usage pattern and stress matter more than school stage.


## Tools used

Excel (Tables, `AVERAGEIF`/`COUNTIF` formulas, PivotTable-style summary logic, native charts)

## Files in this repo

* `Student\_Social\_Media\_Mental\_Health\_Dashboard.xlsx` — the full workbook (Dashboard, Summary, Raw Data tabs)
* ![img.png](img.png)

