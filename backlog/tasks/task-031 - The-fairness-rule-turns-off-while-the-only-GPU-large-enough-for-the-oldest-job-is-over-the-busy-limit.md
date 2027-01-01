---
id: TASK-031
title: >-
  The fairness rule turns off while the only GPU large enough for the oldest job
  is over the busy limit
status: In Progress
assignee: []
created_date: '2027-01-01T08:13:30Z'
updated_date: '2027-01-01T08:20:06Z'
labels: []
dependencies: []
priority: medium
ordinal: 58000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Seen 2027-01-01 3:13 AM ET on a live host: the oldest held job had waited 24 h and was short of RAM, yet younger jobs took the RAM that freed. _release() keeps room only if the oldest job fits room_empty (the host as if no admitted job ran), but compute_room() leaves the cards' measured load in that room. A card kept busy by an admitted job therefore reads as busy for outside reasons, and the rule switches on and off with that load. Trade-off to settle first: with the rule on, free RAM and CPU would be kept for a job that waits many hours for a GPU, which idles the host. Also: a job that already fits enough GPUs but is short of RAM is told 'no running job with a projected end frees enough GPU memory'; start_estimate() asks for a GPU even when gpus_fitting covers gpus_needed.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The rule does not switch on and off with the load of admitted jobs
- [ ] #2 How long room may be kept idle for a job waiting on a GPU is decided and documented
- [ ] #3 The start estimate ignores GPUs when enough already fit
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Second report 2027-01-01 3:16 AM ET: a small job held behind the oldest for RAM while that job's GPU was busy until the next afternoon. Design: while the GPUs the oldest lacks are not due within fairness_gpu_ahead_min (120; p90 run time on two hosts 101 and 175 min) or not known, only the GPUs are kept; the next oldest keeps its own room. A card an admitted job is on no longer turns the rule off.
<!-- SECTION:NOTES:END -->
