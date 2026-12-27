# Exploring London's Travel Network

Guided DataCamp project completed by Rodrigo Conceição using SQL in Snowflake.

## Objective and data

Explore public transport journey volumes in the exercise table `TFL.JOURNEYS`. Its saved preview contains 936 rows and six columns: month, year, days, report date, journey type and journeys in millions.

[Original DataCamp project](https://app.datacamp.com/learn/projects/exploring_londons_travel_network/guided/Snowflake).

## SQL analysis

[analysis.sql](analysis.sql) preserves my three submitted query cells:

1. Rank transport types by total journeys.
2. Find the five Emirates Airline months with the highest rounded journey counts, excluding nulls.
3. Find the five years with the lowest Underground & DLR totals.

The queries use `SUM`, `GROUP BY`, `WHERE`, `ROUND`, `ORDER BY` and `LIMIT`. They target Snowflake, including its handling of the selected alias in the second query's filter.

## Results from the saved notebook

| Transport type | Total journeys (millions, rounded here to 2 decimals) |
| --- | ---: |
| Bus | 24,905.19 |
| Underground & DLR | 15,020.47 |
| Overground | 1,666.85 |
| TfL Rail | 411.31 |
| Tram | 314.69 |
| Emirates Airline | 14.58 |

- May 2012 is the first row in the saved cable-car result, with 0.53 million journeys after rounding.
- 2020 has the lowest saved annual Underground & DLR total, at approximately 310.18 million journeys.

## Interpretation and limitations

These findings describe the exercise dataset, not current transport demand. Totals reflect all records available for each mode; coverage should be checked before interpreting differences as like-for-like popularity comparisons. Ranking already-rounded monthly values can create ties; the query has no secondary sort for tied rows. The annual query combines Underground and DLR, matching the source category.

Results were transcribed from the notebook's saved output. Queries were not rerun against Snowflake during publication. Original images, teaching text and the full dataset are not included; use the original workspace for access.
