---
id: TASK-029
title: >-
  A job that reads far more than its RAM limit thrashes its page cache and
  raises the account's memory pressure
status: To Do
assignee: []
created_date: '2026-12-28T19:12:13Z'
updated_date: '2027-01-02T16:41:48Z'
labels: []
dependencies: []
priority: high
ordinal: 56000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Reported by the host owner 2026-12-28: a job using 11.58 GB of its own memory hit its 45 GB memory.max 17,976 times through page cache, with swap off, while the data disk was 98-99% busy. Its memory pressure (avg10 51.82%) helped push the account over the host guard's limit. Not yet checked here: whether job should limit this (for example memory.high below memory.max), warn about it, or leave it alone.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The cause is reproduced or ruled out with a throwaway job, and job either handles it or the docs say why not
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2027-01-01 3:33 AM ET: a second form, seen live. A job far under its limit (2.3 of 10.3 GB, no memory.events, no swap use) was 97% stalled on memory: its workers waited (folio_wait_bit_common) to read back file pages that global reclaim had dropped, from a data disk 100% busy. io.pressure was the same 97%. Admission reads this as memory pressure over 5% and releases nothing, with 82 GB available. To decide: whether a stall that is disk wait on refaulted file pages should count as memory pressure for admission. The disk load is with the host owner.

2027-01-01 3:39 AM ET: cause of the second form, from the host owner. A buffered hash sweep on another disk (about 175 MB/s) kept pushing clean file pages out of the cache. The stalled job's Python environment is on the saturated data disk, so reading its library pages back counted as memory stall. Direct reclaim was 0 and swap was idle. Jobs on the same disk whose environment is on another disk showed no memory pressure. Options for admission: leave out a job's stall when the host has no direct reclaim and the job's io stall matches its memory stall, or keep holding and say in the reason that it is disk wait. The host's out-of-memory guard reads the same pressure figure, so loosening this needs the host owner's agreement.

Seen again 2027-01-02 11:41 AM ET: starts stopped at 6.5% system-wide pressure; two jobs at 3-4 GB of an 11.2 GB limit show 47-65% avg60 while 91 GB is available, with the data disk over 90% busy earlier (so likely the disk-wait form; not confirmed).
<!-- SECTION:NOTES:END -->
