# Analyzing Students’ Mental Health

SQL analysis completed by Rodrigo Conceição as a guided DataCamp project.

## Objective

Summarise the number of international students and their average PHQ-9, social connectedness and acculturative stress scores by length of stay.

## Source

[DataCamp guided project](https://app.datacamp.com/learn/projects/analyzing_students_mental_health/guided/SQL). The project environment uses PostgreSQL and a table called `students`.

The dataset is not included in this repository. Access it through the original project and follow its data-use conditions. Raw student records and the original teaching text and illustration are not reproduced here.

## Query

[analysis.sql](analysis.sql) contains my final query. It:

1. Filters the table to international students using `inter_dom = 'Inter'`.
2. Groups observations by `stay`.
3. Counts the students in each group.
4. Calculates average scores, rounded to two decimal places.
5. Sorts the groups by length of stay in descending order.

`COUNT(inter_dom)` counts non-null values. Because the WHERE clause keeps only rows equal to 'Inter', it counts every retained row in this query.

## Validation and interpretation

The supplied CSV contains 201 international-student records across nine length-of-stay groups, consistent with the saved notebook output. These counts were checked directly from the CSV; the SQL was not rerun in PostgreSQL during repository preparation.

Group sizes differ considerably, and several groups contain only one observation. Their averages should not be treated as reliable population estimates. The query describes differences in this sample; it does not establish that length of stay causes changes in mental health, provide clinical diagnoses, or compare international and domestic students.

## Skills practised

`SELECT` · `WHERE` · `COUNT` · `AVG` · `ROUND` · `GROUP BY` · `ORDER BY`
