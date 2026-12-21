SQLBlt
* Lesson 14: Updating Rows
* Lesson 15: Deleting Rows

DuckDB
* Create a new table (Preview Lesson 16), but needed this to work on the table
*   duckdb.sql("CREATE TABLE assessment AS SELECT * FROM 'oulad/studentAssessment.csv'")
* UPDATE an existing table based on values in a column
*   duckdb.sql("SELECT COUNT(*) as missing_rows FROM assessment WHERE score = '?'")
*   duckdb.sql("UPDATE assessment SET score = NULL WHERE score = '?'")
*   duckdb.sql("SELECT * FROM assessment WHERE score IS NULL")
* DELETE rows
*   duckdb.sql("DELETE FROM assessment WHERE is_banked = 1")
*   duckdb.sql("SELECT COUNT(*) AS count_rows, ROUND(AVG(CAST(score as int64)), 2) AS average_score FROM assessment")

Kaggle
* Lesson: Select. From and Where
* Lesson: Group By, Having and Count

Learnings
* If values are missing, always check whether they are randomly missing or clustered to avoid biases in the data
* ROUND values, so that it is easier to read them
* Always SELECT the rows you want to delete/update first. So that you don't delete/update anything you want to keep
* If you don't know what to put inside COUNT(), put 1 (COUNT(1)). This will count each row per group
* 
