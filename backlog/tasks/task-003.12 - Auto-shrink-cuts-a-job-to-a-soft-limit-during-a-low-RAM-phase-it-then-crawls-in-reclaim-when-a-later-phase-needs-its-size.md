---
id: TASK-003.12
title: >-
  Auto-shrink cuts a job to a soft limit during a low-RAM phase; it then crawls
  in reclaim when a later phase needs its size
status: To Do
assignee: []
created_date: '2026-12-05T18:22:00Z'
labels: []
dependencies: []
parent_task_id: TASK-003
ordinal: 50000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
sttp2#1333 (w3-excess null rerun, --ram 30G --cpus 9, limit 37.5 GB) started 2026-12-05 4:28 AM ET. Its first ~5 h were file copies (overflow moves, little RAM). auto_shrink set its job cgroup memory.high to 13.96 GB from that phase's peak. Its fit phase started 9:46 AM ET with 7 workers needing about 2 GB each plus parents. By 1:20 PM ET it sat at memory.high: memory.events high 20.7M, cgroup memory.pressure full ~41-49%, pgscan_direct 363M. About 90% of worker CPU was system time (utime ~290 s vs stime ~2600 s per worker), and 0 scenes were finished in 3.5 h, where the same batches took 4-6 h at full speed. auto_grow cannot lift it because sttp2 has 0 GB room. 'job resize sttp2 1333 --ram 30G' (its own declared size) printed 'counted at 37.5 GB' but left memory.high at 13.96 GB. Fix the cause: do not shrink below the job's declared size from a phase's peak alone (use job history, or require the declared size be proven oversize over the run), and make job resize to the declared size lift the soft limit, or say plainly that it did not. Also see TASK-003.11.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A job whose early phase uses little RAM is not cut below its declared size when its later phase needs it
- [ ] #2 job resize to a size at or above the job's use lifts its soft limit, or reports that it did not
<!-- AC:END -->
