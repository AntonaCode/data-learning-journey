SQLBolt (SQL Intro to SQL abgeschlossen)
* Lesson 16: Creating Tables
* Lesson 17: Altering Tables
* Lesson 18: Dropping Tables

DuckDB
* Aggregate clicks per module after four weeks
*   duckdb.sql("SELECT code_module, code_presentation, id_student, SUM(sum_click) as total_clicks_4_weeks FROM 'oulad/studentVle.csv' WHERE date >= 0 AND date<=27 GROUP BY code_module, code_presentation, id_student")
* Create a table that saves this info
*   duckdb.sql("CREATE TABLE IF NOT EXISTS module_clicks_4_weeks AS (SELECT code_module, code_presentation, id_student, SUM(sum_click) as total_clicks_4_weeks FROM 'oulad/studentVle.csv' WHERE date >= 0 AND date<=27 GROUP BY code_module, code_presentation, id_student)")
* Die Tabelle abrufen
*   duckdb.sql("SELECT * from module_clicks_4_weeks")
* LEFT JOIN
*   duckdb.sql("""CREATE TABLE weeks_4_and_dropout AS(
SELECT *
FROM 'oulad/studentInfo.csv' AS s
LEFT JOIN module_clicks_4_weeks AS w
  ON  s.code_module = w.code_module
  AND s.code_presentation = w.code_presentation
  AND s.id_student = w.id_student)
""")
* COALESCE
*   duckdb.sql("SELECT final_result, COUNT(1) as num_enrollment, MEDIAN(COALESCE(total_clicks_4_weeks, 0)) as median_clicks_4_weeks FROM weeks_4_and_dropout GROUP BY final_result")

Kaggle (Lesson 4 & Lesson 5)
*Lesson 4: ORDER BY
* World Bank Education Data
* """
  SELECT country_name, AVG(value) as avg_ed_spending_pct
  FROM bigquery-public-data.world_bank_intl_education.international_education
  WHERE indicator_code = "SE.XPD.TOTL.GD.ZS" AND year BETWEEN 2010 AND 2017
  GROUP BY country_name
  ORDER BY avg_ed_spending_pct DESC
                          """
* World Bank Common Codes for Data
* """
SELECT indicator_code, indicator_name, COUNT(*) as num_rows
FROM `bigquery-public-data.world_bank_intl_education.international_education`
WHERE year = 2016
GROUP BY indicator_code, indicator_name
HAVING num_rows >= 175
ORDER BY num_rows DESC
"""

Learnings
* AS als Keyword, um eine Tabelle aus einer Subquery zu erstellen
* In a JOIN, ON must compare each key column in one table with its partner in the other (s.id = w.id), and a LEFT JOIN keeps every row of the first table, even without a match.
* COALESCE to replace NULL values
* EXTRACT to get the specific Day, Week (even week!!), Month, Year, Time from a DATE, DATETIME
* .df() am Ende eines DuckDB Codes um es in einen besser lesbaren DataFrame umzuwandeln
* In SQL, single quotes are for text and double quotes are for names.


