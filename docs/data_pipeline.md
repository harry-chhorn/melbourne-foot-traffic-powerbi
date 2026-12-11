# Data Pipeline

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
   - Referential integrity: 18 sensors in counts not in sensor location (removed sensor), handled in step 6
   - Coverage: no missing days; archive/recent skip hours with 0 pedestrians
   - Outliers: spikes kept (events); 131 sensor-days with 0 all day (sensor offline)
5. Fill missing hours and remove offline days (`counts_clean`):
   - Removed offline sensor-days
   - Filled missing hours with 0 for archive/recent, marked with `is_filled`
   - Total pedestrian counts unchanged
6. Build sensor table (`dim_sensor`):
   - 134 active sensors from sensor locations
   - 18 removed sensors named from historic
   - Added `status` column: Active / Removed
7. Export to `data/processed/` as parquet:
   - pedestrian_counts.parquet: 7,713,310 rows
   - dim_sensor.parquet: 152 rows

## Decision Notes

- Recent dataset column names used as the standard (matches the live API)
- Directions kept, only available from Nov 2022
- Sensor names and coordinates come from dim_sensor, not the count files
- Spikes kept: many happen at several sensors at the same time, which suggests events
- Missing hours filled with 0 so averages are comparable across years

## Known Issues

- Archive dataset (Nov 2022 - Nov 2024) is from a Wayback Machine snapshot, has real gaps; some filled 0s may be missing data
- Sep 2010 hours were missing in the source, restored using ID order
- 14 removed sensors have no coordinates, so they won't show on map visuals
