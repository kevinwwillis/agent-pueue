---
id: TASK-024
title: >-
  Admission counts file-cache pages as job RAM, so a big copy inflates its own
  size and blocks the server
status: To Do
assignee: []
created_date: '2026-12-06T16:23:00Z'
updated_date: '2026-12-06T16:45:00Z'
labels:
  - bug
  - admission
dependencies: []
priority: high
ordinal: 51000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Seen 2026-12-06 11:22 AM ET on sttp1 (reported by the Hanson Du session).
- O1393-rsync (job 2025, DATA ORGANIZATION MANAGER 3) was launched at 2 GB. The admission loop raised it to 34.2 GB on its own (counted 42.7 GB), while job history shows a 1.2 GB peak. The copy writes 1.7 TB through the file cache, and the cgroup's memory.peak includes page cache. job resize then refuses anything below 34.2 GB (WRAPPER_ERROR 205), because it can't tell what the peak was made of.
- SH-121.03.06 (job 2027, sized at 4.0 GB) was counted at 40.5 GB against a 0.5 GB peak. Cause not checked.
- Effect: sttp1 showed 0.0 GB free to admit, and six jobs of another task were held on RAM. Those two jobs accounted for about 83 GB of the admission count against under 2 GB of measured use.
- Likely fix (a guess, not checked): base growth and the resize floor on anon plus unevictable memory (memory.stat anon, or memory.current minus reclaimable file), not on memory.peak, which includes page cache.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06 11:30 AM ET correction: the SH-121.03.06 case (job 2027) is not part of this defect. It was a --pilot, which is admitted with all free RAM by design and cut to its peak after a few minutes (job history: cut from 40.5 GB to 1.1 GB). Only the O1393-rsync file-cache growth stands.
<!-- SECTION:NOTES:END -->
