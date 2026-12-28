---
id: TASK-026
title: >-
  Jobs start without the host's /etc/environment settings, so OpenMP workers get
  pinned to 2 cores
status: Done
assignee: []
created_date: '2026-12-27T20:52:32Z'
updated_date: '2026-12-28T13:43:42Z'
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
- [x] #3 On every host that sets KMP_AFFINITY=disabled, forked OpenMP workers of a new job may use every core
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
0.9.4 installed on every host. The first host was checked live 2026-12-27 4:12 PM ET: 20 cores per forked worker with the setting, 2 without. The second host: the same check is held for room.

2026-12-27 8:55 PM ET: second host checked. The setting reaches the job, but with that host's shared Python (LLVM OpenMP) KMP_AFFINITY=disabled makes workers forked after PyTorch use abort (OMP Error 13, kmp_affinity.cpp). KMP_AFFINITY=none gives every core on both hosts. Workaround: --env KMP_AFFINITY=none. AC 3 waits for a decision on changing the host's setting.

2026-12-27 9:10 PM ET: approved KMP_AFFINITY=none on both hosts (login settings and notebook kernels). Second host changed and checked in a new login and in notebook kernels; its check through job waits for a free CPU. First host follows.

10:58 PM ET 2026-12-27: the second host is changed too; fresh logins and real notebook kernels pass on both. AC 3 waits only for the same check run through job, queued on both hosts (#1923 and #2525).

1:41 AM ET 2026-12-28: the check through job passed on the first host (#2525, 20 cores per worker). Left for AC 3: job #1923 on the second host, still queued. Pass = exit 0 and 'KMP=none cores per worker: [20, 20, 20, 20]'.

8:06 AM ET 2026-12-28: the check through job passed on the second host too (#1923, exit 0, 20 cores per worker). Both hosts now use KMP_AFFINITY=none; 'disabled' in the task text is the old value.
<!-- SECTION:NOTES:END -->
