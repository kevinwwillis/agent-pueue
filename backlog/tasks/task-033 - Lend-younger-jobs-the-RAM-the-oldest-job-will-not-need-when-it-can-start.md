---
id: TASK-033
title: Lend younger jobs the RAM the oldest job will not need when it can start
status: In Progress
assignee: []
created_date: '2027-01-02T16:14:59Z'
labels: []
dependencies: []
priority: medium
ordinal: 60000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Reported 2027-01-02 11:11 AM ET from a live host: 4.7 GB RAM free, the oldest held job needs 11.2 GB and can start in about 8 hours when a 10.3 GB job ends. Every 1.2 GB job waits behind it, though 3.8 GB will be left over at its start, so lending them delays nothing. fairness_small_fraction only covers a tenth of the shortfall. Design: lend only that surplus, less a margin. Keeping no RAM at all while the start is far (as for GPUs) was not taken: RAM is shared, so a stream of small jobs could hold the oldest one back.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A younger job that fits in the surplus starts, and the oldest still starts on time while it runs
- [ ] #2 With no known start, or no surplus, nothing changes
<!-- AC:END -->
