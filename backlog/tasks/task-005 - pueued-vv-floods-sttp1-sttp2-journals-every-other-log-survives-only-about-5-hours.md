---
id: TASK-005
title: >-
  pueued -vv floods sttp1/sttp2 journals; every other log survives only about 5
  hours
status: To Do
assignee: []
created_date: '2026-11-14T14:24:00Z'
updated_date: '2026-12-07T23:21:00Z'
labels: []
dependencies: []
priority: high
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Found 2026-11-14 09:23 ET by the TARS/MO manager. pueued.service on sttp1 and sttp2 (jge user unit) runs 'pueued -vv'. On sttp2 it wrote 1,108,294 journal lines in the last hour (the next unit had 6,659), mostly debug dumps of the task list (status: Done { priority: 0, label: Some(..., envs: hidden ...). The journal is capped at 4G (journald.conf.d/50-retention.conf), so it now reaches back only to 2026-11-14 04:14 ET: logs of every service (TARS worker, Meeting Ops, JupyterHub, sshd) are gone after ~5 h. This also explains TASK-004's 'journalctl has no entries for those minutes'. Needed: run pueued at normal verbosity (no -vv) on both servers and in the install path that writes the unit; check the journal then reaches back days.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 pueued runs without -vv on sttp1 and sttp2, and the installer writes it that way
- [ ] #2 sttp2's journal covers more than 3 days a few days after the change
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-11-18 11:26 ET (data-org manager): sttp2 / at 95% (46 GB free): /var/log/syslog 316 GB since 11-15 00:02 ET plus syslog.1 92 GB, almost all pueued -vv task-list dumps (193,104 of the last ~194k lines in 20 MB). Growth 172 KB/s measured over 60 s, about 1 MB/s average since 11-15. sttp1: syslog 94 GB + syslog.1 46 GB, / at 40%. Stopgap asked of Kevin (aqua c976e096161a): rsyslog filter dropping pueued lines, delete syslog.1.

2026-11-18 11:28 ET: stopgap done on sttp2 with Kevin's OK (aqua c976e096161a): /etc/rsyslog.d/10-drop-pueued.conf drops pueued lines from syslog (journal still gets them); syslog.1 (92 GB) removed; / at 85%. Remove the filter once pueued runs without -vv. sttp1 unchanged (syslog 94+46 GB, / at 40%).

2026-11-29 12:36 PM ET (data-org manager): sttp1 / at 98% (46 GB free): /var/log/syslog.1 140,188,326,825 B (rotated 11-29 00:21 ET) plus syslog 19.8 GB since, almost all pueued -vv dumps (953 GB more was a separate runaway test, sent to its owner). Done: (1) sttp1 got the same rsyslog stopgap as sttp2 (/etc/rsyslog.d/10-drop-pueued.conf, rsyslogd -N1 ok, rsyslog restarted; syslog then grew 3,771 B in 30 s). (2) The real fix is in place on both servers without a restart: ~/.config/systemd/user/pueued.service ExecStart now has no -vv (backup pueued.service.bak-20261129), daemon-reload done, pueued left running; it takes effect at pueued's next start (a restart kills running tasks, so not forced). No installer in this repo writes the unit (searched bin/, scripts; the units date from 2026-11-05 by hand), so AC #1's installer part has nothing to change. Left: sttp1 syslog.1 (140 GB) not deleted (Kevin's delete OK was for sttp2's); remove both rsyslog filters once pueued has restarted without -vv and the journal is checked.

2026-12-06 7:08 AM ET (TARS/MO manager): sttp2's pueued (PID 2826, started 2026-11-18 5:03 PM ET) still runs with -vv: each Status request dumps the whole task list, 71,835 journal lines in the 6:58 AM ET minute (the next program had 114). sttp2's journal now reaches back only to 6:13 AM ET: 100 journal files of 8 MB (journald's default file limit), 13 of them system files. Effect today: the research-tracking restore drill failed at 5:04 AM ET and its error text was already gone at 6:58 AM ET (research-context TASK-371). The unit file has no -vv; the fix still waits on pueued's next start.

2026-12-06 3:59 PM ET (MIO manager): still live on sttp2. pueued -vv (PID 2826, up since 2026-11-18 5:03 PM ET) wrote 150,000 journal lines in 2 minutes (about 1,250 per second, task-list dumps), against 143 for the next source. The 4G journal now reaches back only to 3:03 PM ET today, under an hour. Cost today: the 2:21 AM ET failure of the Oracle auth restore drill left no journal lines, so the cause had to be found by running the drill again (docs-source TASK-21).

2026-12-07 2:36 PM ET (TARS/MO manager): worse on sttp2. pueued (pid 2826, up 18.9 days, still 'pueued -vv') writes 75,000 journal entries a minute, journald's rate cap (14:23-14:31: 37,500-75,001 per minute, about 46 characters each), and journald drops 130,000-210,000 more of its messages every 30 s ('Suppressed ... from user@1000.service'). The journal (1.3 GB) now reaches back only to 1:47 PM ET, about 48 minutes, for every service on sttp2. Real cost today: the Meeting Ops unit logs of the Dec 6 releases (research-context TASK-372) could not be read for a release record.

2026-12-07 6:21 PM ET (seen from MIO work, not fixed): sttp2 pueued (pid 2826, jge, started 2026-11-18 5:03 PM ET, /home/jge/.local/bin/pueued -vv) wrote 3.07 M journal lines in the 5 PM hour and 187,500 in the 2 minutes to 6:21 PM (~94k/min), multi-line task-state dumps (fields like envs: "hidden", result: Success); none earlier today by the hourly count. journald was at ~72% CPU and rsyslogd ~55% on a box at load 25-34 on 20 threads. The daemon's state holds 1,307 tasks. Nothing was changed.
<!-- SECTION:NOTES:END -->
