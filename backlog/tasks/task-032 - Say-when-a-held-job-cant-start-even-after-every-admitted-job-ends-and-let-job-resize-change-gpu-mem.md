---
id: TASK-032
title: >-
  Say when a held job can't start even after every admitted job ends, and let
  job resize change --gpu-mem
status: To Do
assignee: []
created_date: '2027-01-01T08:39:43Z'
labels: []
dependencies: []
priority: medium
ordinal: 59000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Seen 2027-01-01 3:39 AM ET: three jobs held over a day for 23.0 GB on a 25.8 GB card. Outside use of 1.85 GB and the headroom leave at most 22.4 GB, so they can't start while that use lasts, but the held line only says no start estimate is known. Their runs peaked at 20.8 GB, and job resize takes --ram and --cpus only, so a smaller GPU size means submitting again and losing the place in the queue.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The held line and job wait say that outside use or holds alone keep the job out, and how much room is missing
- [ ] #2 job resize --gpu-mem changes a held job's size and keeps its place
<!-- AC:END -->
