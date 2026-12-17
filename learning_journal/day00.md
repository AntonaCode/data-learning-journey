Day 0: created repo, setup Colab

Done:
* Set up the GitHub repo data-learning-journey with a learning_journal/ folder
* Set up Colab with DuckDB and loaded OULAD (7 tables)
* Wrote your first queries yourself: COUNT(*), DESCRIBE, COUNT(DISTINCT), SUM, MEDIAN
* Completed 5 Lessons on SQLBolt


Learned: One row in studentVle is not a click but one student × one resource × one day, so the data is pre-aggregated. Before every analysis, first ask “What does one row mean (the grain)?”, or you’ll compute the wrong averages and medians.

Understanding check: Why is 2.0 not the median number of clicks per student?

Interview line: “Before analysing OULAD’s 10.6M VLE records, I checked the grain of the table and realised it’s pre-aggregated per student, resource and day, which changes how you compute per-learner metrics.”

Tomorrow: Day 1 · GROUP BY. Compute clicks per student, find the real median, and compare it with the mean of 1,519.

STAND: Day 0 done · Week 1 · SQLBolt: lessons 1–5 ✅ (next: 6 JOINs) · Projects: [1–4 not started] · Certificates: [all open; start Kaggle Intro to SQL] · Open points: median per student (needs GROUP BY)
