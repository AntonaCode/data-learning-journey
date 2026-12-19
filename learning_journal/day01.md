Learnings:
* how to aggregate data in SQL (GROUP BY, SUM, AVG, MAX, MIN, MEDIAN)

SQLBolt
* Lesson 9: Queries with Expressions
* Lesson 10: Queries with Aggregates (Part 1)
* Lesson 11: Queries with Aggregates (Part 2)

Actual Queries
* OULAD:
* * GROUP BY
  *   duckdb.sql("SELECT id_student, SUM(sum_click) AS total_clicks FROM 'oulad/studentVle.csv' code_module, code_presentation, id_student")
* * Subqueries
  *   duckdb.sql("SELECT code_module, code_presentation, AVG(total_clicks) as mean_clicks, MEDIAN(total_clicks) as median_clicks FROM (SELECT code_module, code_presentation, id_student, SUM(sum_click) AS total_clicks FROM 'oulad/studentVle.csv' GROUP BY code_module, code_presentation, id_student) GROUP BY code_module, code_presentation")
  * Three-level query
  *   duckdb.sql("SELECT AVG(total_clicks) AS avg_total_clicks, final_result FROM(SELECT v.code_module, v.code_presentation, v.id_student, SUM(sum_click) AS total_clicks, final_result  FROM 'oulad/studentVle.csv' AS v JOIN 'oulad/studentInfo.csv' AS i ON i.code_module = v.code_module AND i.code_presentation = v.code_presentation AND i.id_student = v.id_student GROUP BY v.code_module, v.code_presentation, v.id_student, final_result) GROUP BY final_result")
