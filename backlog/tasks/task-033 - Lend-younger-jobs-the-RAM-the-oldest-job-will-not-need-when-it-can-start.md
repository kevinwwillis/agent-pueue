---
id: TASK-033
title: Lend younger jobs the RAM the oldest job will not need when it can start
status: Done
assignee: []
created_date: '2027-01-02T16:14:59Z'
updated_date: '2027-01-02T16:41:40Z'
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
- [x] #1 A younger job that fits in the surplus starts, and the oldest still starts on time while it runs
- [x] #2 With no surplus, whichever running jobs end first, nothing changes
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Released in 0.9.8. Lends the least RAM left over across every set of running jobs that could end first, less a tenth of the oldest job's need; nothing while a pilot is counted at the whole room. Blind review found the first version could delay the oldest job when a job of unknown length ended early; round 2's two findings are fixed with tests. 402 tests and the remote tests pass. The lending itself is shown by the loop tests; no job was blocked on RAM in a way that lends at release time.
<!-- SECTION:NOTES:END -->
