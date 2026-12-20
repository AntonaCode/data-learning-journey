SQLBolt
* Lesson 12: Order of Execution of a Query
* Lesson 13: Inserting Rows

DuckDB
* Calculating number of clicks per student per course
*   duckdb.sql("SELECT code_module, code_presentation, id_student, SUM(sum_click) AS total_clicks FROM 'oulad/studentVle.csv' GROUP BY id_student, code_module, code_presentation")
* Number of Clicks per final result
*   duckdb.sql("SELECT final_result, MEDIAN(total_clicks) AS median_clicks FROM (SELECT code_module, code_presentation, id_student, SUM(sum_click) AS total_clicks FROM 'oulad/studentVle.csv' GROUP BY id_student, code_module, code_presentation) AS vle JOIN 'oulad/studentInfo.csv' AS stud ON stud.id_student =vle.id_student AND stud.code_module = vle.code_module AND stud.code_presentation = vle.code_presentation GROUP BY final_result")
*
*   Kaggle
*   * Intro to SQL Lesson 1 completed
