---
id: TASK-029
title: >-
  A job that reads far more than its RAM limit thrashes its page cache and
  raises the account's memory pressure
status: To Do
assignee: []
created_date: '2026-12-28T19:12:13Z'
updated_date: '2027-01-01T08:33:24Z'
labels: []
dependencies: []
priority: medium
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
<!-- SECTION:NOTES:END -->
