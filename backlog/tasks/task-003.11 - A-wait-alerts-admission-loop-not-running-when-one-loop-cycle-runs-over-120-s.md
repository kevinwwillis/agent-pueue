---
id: TASK-003.11
title: A wait alerts 'admission loop not running' when one loop cycle runs over 120 s
status: To Do
assignee: []
created_date: '2026-12-05T06:40:00Z'
labels: []
dependencies: []
parent_task_id: TASK-003
ordinal: 49000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
On sttp2, a job wait on held #1333 (w3-excess null rerun, held for RAM) ended with ALERT exit 201 'the admission loop on sttp2 is not running' twice: 2026-12-04, and about 1:30 AM ET on 2026-12-05. Both times agent-pueue-admit.service was active since 2026-12-04 8:27 AM ET with no restarts. job admission status showed the heartbeat 25 s and then 2.3 min old. Sampled afterwards, heartbeat ages were 1-16 s (sample_interval_s 15). The limit is max(3*interval, HEARTBEAT_MIN_S=120), so a single cycle over 120 s ends every wait on that host. sttp2 then had 0-11 GB free memory and swap in use. Fix the cause: find why a cycle runs over 120 s (sqlite lock, I/O, swap, the TASK-021 hang mode), and have the wait tell a late but live loop (service active, loop.lock held) from a stopped one before it alerts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A wait does not ALERT when the loop is running and one cycle is late
- [ ] #2 A wait still ALERTs when the loop is stopped
- [ ] #3 The cause of the over-120 s cycles on sttp2 is found and recorded
<!-- AC:END -->
