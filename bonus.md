# Bonus — Call the Next Meeting

## Observed network meetings in the test period

A meeting is counted only when both taxi rows are present at the same timestamp and canonical zone and both have `longest_stop_min >= 10`. The table includes cross-file events where one taxi's row remains in train while the partner's row is in test.

| timestamp | zone | taxi_a | taxi_b | row_a | row_b | stop_a | stop_b | source_a | source_b |
|---|---|---|---|---|---|---|---|---|---|
| 2025-02-22 03:00:00 | La Defense | 9 | 339 | 23546 | 27166 | 32.5 | 36.1 | train | test |
| 2025-02-24 03:00:00 | La Defense | 9 | 339 | 29348 | 28495 | 20.2 | 20.5 | test | test |
| 2025-02-24 05:00:00 | Le Marais | 9 | 339 | 29119 | 30165 | 22.6 | 20.4 | test | test |
| 2025-02-26 03:00:00 | La Defense | 9 | 339 | 27403 | 31525 | 23.2 | 22.1 | test | test |

## Inferred network meetings in the test period

Only one of the two taxis is on record for these, so they are not confirmed.

| date | hour | zone | taxis | evidence |
|---|---|---|---|---|
| 2025-02-28 | 03:00 | La Defense | 9 and 339 | Only taxi 9 on record (row 26893, stop 28.6 min); date fits the 2-day cycle |
| 2025-03-02 | 03:00 | La Defense | 9 and 339 | Only taxi 339 on record (row 28576, stop 22.4 min); date fits the 2-day cycle |

## Expected schedule

| expected | zone | taxi 9 | taxi 339 |
|---|---|---|---|
| 2025-02-22 03:00:00 | La Defense | row 23546: La Defense, stop 32.5 min | row 27166: La Defense, stop 36.1 min |
| 2025-02-24 03:00:00 | La Defense | row 29348: La Defense, stop 20.2 min | row 28495: La Defense, stop 20.5 min |
| 2025-02-26 03:00:00 | La Defense | row 27403: La Defense, stop 23.2 min | row 31525: La Defense, stop 22.1 min |
| 2025-02-28 03:00:00 | La Defense | row 26893: La Defense, stop 28.6 min | not on record |
| 2025-03-02 03:00:00 | La Defense | not on record | row 28576: La Defense, stop 22.4 min |

## Prediction rows whose next hour is an inferred network meeting

These are forecasts, not confirmed meetings. Candidates are identified from the repeated training pattern and an observed qualifying partner row at the future meeting time.

| row_id | predicting_taxi | partner_taxi | expected_meeting_time | zone | next_hour_km | partner_row_ids | partner_stop_min |
|---|---|---|---|---|---|---|---|
| 29581 | 9 | 339 | 2025-03-02 03:00:00 | La Defense | 0.795 | 28576 | 22.4 |

For the candidate rows, the meeting-hour distance estimate is 0.80 km.

## Evidence and limitations

Network IDs from repeated training patterns: [9, 339, 426]. The future zone and stop duration of the predicting taxi are not observed.
