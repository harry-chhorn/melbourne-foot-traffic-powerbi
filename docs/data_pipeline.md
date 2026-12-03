# Date Pipeline

## Steps

1. Load raw CSVs into DuckDB tables
2. Standardise each dataset to one layout:
   - Kept Columns: location_id, sensing_date, hourday, direction_1, direction_2, pedestriancount
   - For historic dataset 2009 - 2022: renamed columns, converted Date_Time to DATE, add directions columns as NULL to align with recent datasets.
   - For archive and recent datasets: kept needed columns, filtered to their date range.
3. Combine datasets into one table (`counts_combined`):
   - historic: 2009-05-01 - 2022-10-31
   - archive: 2022-11-01 - 2024-11-29
   - recent: 2024-11-30 - Latest
   - Added `source` column to track where each row came from
4. Quality checks:
   - Structure: correct columns and data types
   - Completeness: no NULLs in key columns
   - Uniqueness: duplicates found in Sep 2010 only, fixed in step 2
   - Validity: no negative counts, all hours 0-23
   - Consistency: direction_1 + direction_2 = pedestriancount

## Decision Notes

- Recent dataset column names used as the standard (matches the live API)
- Directions kept, only available from Nov 2022
