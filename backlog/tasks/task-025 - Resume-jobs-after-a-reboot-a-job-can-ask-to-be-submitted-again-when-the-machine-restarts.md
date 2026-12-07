---
id: TASK-025
title: >-
  Resume jobs after a reboot: a job can ask to be submitted again when the
  machine restarts
status: To Do
assignee: []
created_date: '2026-12-07T15:34:00Z'
labels:
  - feature
dependencies: []
priority: high
ordinal: 52000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Found 2026-12-07 10:33 AM ET (creature archive scan, frigate-compat TASK-007.09.01). KEVIN-PC-1 restarted cleanly at 5:25 PM and again at 5:54 PM on 2026-12-06. Each restart ended the multi-day scan job KILLED_BY_RESTART, and nothing submitted it again, so it sat idle 16.5 h until Kevin noticed. The scan resumes from its own database, so a plain resubmit is safe. Wanted: a submit option (for example --resume-after-reboot) for jobs that checkpoint. After the daemon starts on boot (systemd user service with linger), it submits each such KILLED_BY_RESTART job again with the same command, cwd, env and size, and tells its owner session (or ntfy if that is gone).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A job submitted with the option is running again within a few minutes of a reboot, without any agent, and its owner is told
- [ ] #2 Jobs without the option are untouched
<!-- AC:END -->
