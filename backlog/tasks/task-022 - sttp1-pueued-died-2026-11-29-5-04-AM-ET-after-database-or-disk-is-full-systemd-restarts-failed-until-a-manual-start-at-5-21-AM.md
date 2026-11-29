---
id: TASK-022
title: >-
  pueued died after the admission loop hit 'database or disk is full'; systemd
  restarts failed until a manual start 17 min later (2026-11-29 5:04 AM ET)
status: To Do
assignee: []
created_date: '2026-11-29T10:22:00Z'
updated_date: '2026-11-29T10:22:00Z'
labels:
  - bug
dependencies: []
ordinal: 47000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
What happened on one admission host (checked 2026-11-29 5:20 AM ET):
- 5:02:26-5:04:29 AM ET: the admission loop failed every cycle with sqlite3.OperationalError: database or disk is full, in record_peaks -> adm.record (INSERT INTO jobs ... ON CONFLICT(token)).
- 5:04:29 AM ET: pueued (-vv) dumped its state to the journal and exited; pueue's state.json.partial was left at 0 bytes (state.json last written at 3:53 AM). Every running job's scope ended; the jobs report KILLED_BY_RESTART, and one job wait reported UNREACHABLE (exit 202).
- 5:04:30-5:04:32: systemd restarted pueued five times, each exit 1, then 'Start request repeated too quickly'. No startup error reached the journal (pueued -vv floods it; see TASK-005).
- 5:21:17 AM ET: systemctl --user reset-failed pueued, then systemctl --user start pueued, started it normally (state restored from state.json).
- At 5:20 AM the filesystem holding pueue's directory, the admission database and /tmp had about 1 TB free and 3% of inodes used; the admission database was 38 MB. So the 'disk full' was either brief or not this filesystem's free space (a quota, a temp store). Cause not found.
Open: find what reported full; keep pueued's unit from giving up after a brief failure (restart limits), or alert when it stays down; alert when the admission loop fails repeatedly.
<!-- SECTION:DESCRIPTION:END -->
