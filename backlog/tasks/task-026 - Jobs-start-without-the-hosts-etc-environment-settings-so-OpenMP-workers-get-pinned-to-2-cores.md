---
id: TASK-026
title: >-
  Jobs start without the host's /etc/environment settings, so OpenMP workers get
  pinned to 2 cores
status: In Progress
assignee: []
created_date: '2026-12-27T20:52:32Z'
updated_date: '2026-12-27T21:16:04Z'
labels:
  - bug
dependencies: []
priority: high
ordinal: 53000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Reported 2026-12-27: forked OpenMP workers of a job all sat on 2 cores, about 6 times slower, though the host sets KMP_AFFINITY=disabled for every login.

Cause: submit passed only ENV_ALLOW and LC_* to the job, so every other name in the host's /etc/environment was dropped.

Fix (0.9.4): the host's /etc/environment is the base of the job's environment. The allowed shell variables, the GPU assignment and --env win over it; PUEUE_* and XDG_* are left out.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A job on a host whose /etc/environment sets a name gets that value, without --env
- [x] #2 --env and the GPU assignment still win; other shell variables are still not passed
- [ ] #3 On every host that sets KMP_AFFINITY=disabled, forked OpenMP workers of a new job may use every core
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
0.9.4 installed on every host. The first host was checked live 2026-12-27 4:12 PM ET: 20 cores per forked worker with the setting, 2 without. The second host: the same check is held for room.
<!-- SECTION:NOTES:END -->
