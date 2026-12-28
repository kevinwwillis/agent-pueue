---
id: TASK-028
title: A job's projected end can lie in the past after a fast start or a stall
status: Done
assignee: []
created_date: '2026-12-28T13:54:06Z'
updated_date: '2026-12-28T14:21:11Z'
labels: []
dependencies: []
priority: low
ordinal: 55000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Reported 2026-12-28. A resumed job skipped 209 finished chunks within seconds, then slowed to its real rate; job ls and job room kept showing an end time that had already passed. _projected_end fits the last points only and ignores the time since the last one, so it is not corrected until new points arrive.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A projected end is never shown in the past: time since the last progress point counts
- [x] #2 A burst of skipped units at the start does not set the rate once real work is under way
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Fixed in 0.9.5, installed on every host 2026-12-28 (9:20 AM ET). The reported job now shows no end time instead of a past one. Local suite: 384 tests pass; remote suite: 12 run, 1 skipped. Combined review (Gemini Helium, high): FAIL, FAIL, then PASS. On 34 finished jobs the median error of the projected end fell from 13% to 11%. Known limit: a job that turns over 20x faster in units and pace at once is judged at its old pace until about 10 fast lines are in.
<!-- SECTION:NOTES:END -->
