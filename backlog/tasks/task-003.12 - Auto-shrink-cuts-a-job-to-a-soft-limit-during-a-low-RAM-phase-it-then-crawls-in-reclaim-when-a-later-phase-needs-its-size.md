---
id: TASK-003.12
title: >-
  Auto-shrink cuts a job to a soft limit during a low-RAM phase; it then crawls
  in reclaim when a later phase needs its size
status: In Progress
assignee:
  - '@claude'
created_date: '2026-12-05T18:22:00Z'
updated_date: '2026-12-05T20:06:00Z'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. auto_shrink: a non-pilot is cut below its declared size only on a whole earlier complete run of its task (Admission.whole_run_peak); never when none exists, when it was held at a soft limit this run, or after an owner --ram resize. Pilots unchanged.
2. job resize --ram on a running job marks it (resized entry ram_named); the loop's auto_grow lifts that job's soft limit to its hard limit as room allows; the resize reply says plainly the soft limit stays until then, with the room it takes and the room at the last cycle. Stall/refault checks do not refuse a resize of a job held at a soft limit at or under the new hard limit.
3. Unit tests (TwoPhaseShrinkRules) and real-scope LoopTests for both criteria and for a truly oversize job still cut; update the two existing tests that cut a job with no history.
4. Docs: admission.md, usage.md. VERSION 0.9.3.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 1:45 PM ET, facts checked read-only on sttp2 (queue file and record of token d87836737e79...): the loop's first auto shrink (4:58 AM ET) cut #1333's soft limit from 37.5 GB to 0.25 GB, not 13.96 GB; grows doubled it step by step, a second auto shrink at 7:56 AM ET, 30 min after a grow, cut it back to 0.25 GB, and grows reached 13.96 GB at 10:56 AM ET; grow_blocked was set at 11:03 AM ET (no room). The 30G resize at 1:21 PM ET took the --cpus-only path of _resize_running (same RAM as declared): it wrote memory_max/ram_counted 37.5 GB to the resize file, but _counted counts a job with memory_high at its soft limit, and nothing wrote memory.high, so it stayed at 13.96 GB.

Design and reasons (my call):
- Cause: auto_shrink sized a non-pilot from p['ram'] (its sampled peak so far), which covers only the phases seen. Fix: a non-pilot is cut below its declared size only when an earlier complete run of its task (exit 0, >= 3 samples, not soft_capped; same session first, else any session; plus its --like source if such a run) shows what a whole run needs; the cut never goes under that peak times margins.ram. With no such run it is not cut at all: its declared size is the only whole-run evidence, and the pilot then --like path is how a job gets measured. Rejected: progress-trend evidence (a phase change breaks it the same way) and a time-based wait (a phase can last hours).
- A job held at its soft limit once in this run (q soft_capped) is not cut again: on sttp2 the loop re-cut #1333 30 min after growing it.
- An owner --ram resize while running sticks: resized entries now carry ram_named; the loop never cuts such a job again, and auto_grow treats its soft limit as pressing with target its hard limit (lifted fully when room covers it, part way otherwise, grow_blocked when none). Owner entries written before 0.9.3 (no ram_named) count as naming RAM, so #1333's existing resize entry makes the loop lift its soft limit once room frees after deploy.
- job resize does not write memory.high itself: lifting it counts the job higher, and the room is only known inside the loop between compute_room and release (a lift from outside could let the same cycle release another job into that room). So the reply says plainly 'was NOT lifted by this resize and stays for now', with the room it takes and the room at the last cycle, and that the loop lifts it then. A --cpus-only resize says it was not lifted and gives the --ram command that does.
- A --ram resize of a job held at a soft limit at or under the new hard limit is no longer refused for the job's stall or refaults: those are against the soft limit, which the resize does not lower.
- Pilots unchanged: a pilot is released at all the room with no size of its own, so cutting it by use is how the host stays usable; its soft-capped runs are already excluded from --like.
- No PROTOCOL change: the resize reply only gains an optional soft_limit field; an old client ignores it. VERSION 0.9.3.

2026-12-05 1:58 PM ET tests: python3 -m unittest discover -s tests, run under job (nice 19, idle I/O): branch 378 tests, 3 failures, the same 3 that fail on main at af5caec (365 tests); all 3 are priority tests that see the job's own nice 19, and they pass when run at nice 0 (test_normal_priority_job_runs_at_normal_priority, test_plain_pueue_job_is_not_called_stalled, test_normal_priority_scoped_job_runs_at_nice_0). The new tests (TwoPhaseShrinkRules and 3 LoopTests) fail on the old bin/job and pass on the new one. Not run: JOB_TEST_HOST remote suite, install.sh (the deployer runs these). Acceptance criteria left unchecked: the goal-review hook (pc-management TASK-44) allows a tick only after a goal-review PASS.

2026-12-05 2:22 PM ET, fixes from the full review (sent by the coordinator):
1. A non-pilot not cut for want of a whole run now gets the owner's one-time oversize ALERT (check_oversize) from inside auto_shrink, as with auto_resize off; docs updated.
2. whole_run_peak counts only earlier complete runs declared at least as large as this job (size.ram), over every session (the highest peak), plus the --like source if a complete run (--like is the owner's word that the runs are alike; its size is the like source's peak times margins.ram, so a cut from it gives back about nothing). A run whose declared size can't be read is not counted.
3. auto_shrink reads the job's queue file again (adm.read_queue, which applies the resize file) right before the cut and does not cut when the job is gone, no longer released, at another size, or now carries an owner --ram resize.
4. auto_grow raises a soft limit auto_shrink would not set now (Loop._soft_target): to the hard limit when the job would not be cut at all (owner --ram resize, or no complete run as large: a cut by an older loop), else up to ram_limit(whole-run peak x margins.ram) when it sits under that; only when that is at least 5% over the soft limit, as far as the room allows, by the same counted path as the owner lift.
6. auto_grow saves the queue file right after setting soft_capped.
Tests: the _resize_running skip branch is covered by a real-scope test that fails with the branch removed (checked).
Set aside by the coordinator: legacy pre-0.9.3 owner entries count as naming RAM (documented); the reply's soft-limit state is read outside the queue lock (cosmetic); per-cycle cost: whole_run_peak is now a read-only query of all complete runs of the task (filtered by declared size in Python) per running non-pilot past oversize_after_min with no cut, and per soft-limited job in auto_grow; the jobs table has no index on task. Negligible at today's table sizes; add an index on (task) if TASK-003.11's slow cycles point at it.

2026-12-05 2:33 PM ET tests: python3 -m unittest discover -s tests at nice 0, outside job: Ran 383 tests, OK (skipped=12).

2026-12-05 3:01 PM ET, coordinator's last round: (A) the no-whole-run fallback is now a note, not an ALERT: kind oversize_unmeasured with notice: true, which job wait prints once ('job: HOST#ID note: admission: ...') and keeps waiting; it says the peak covers only the part of the run seen so far and a later phase may need the declared size, and gives no --ram (a resize to that peak would lower the hard limit under that phase); q['oversize'] is not set, so job room shows no size either. An older client treats it as an ALERT, with the same wording and no command. (B) a raise driven only by _soft_target (not held, not pressing) goes to the target and no further. Docs: usage.md says a non-pilot with no complete run as large is lifted straight to its hard limit. Tests: python3 -m unittest discover -s tests at nice 0, outside job: Ran 384, 1 failure, test_the_loop_restarts_into_changed_settings (a timing test of the loop restarting on a settings change, which this change does not touch; it passed in the 2:33 PM full run and 3 of 3 runs alone).

2026-12-05 3:06 PM ET: merged to main (c6b07a7), VERSION 0.9.3. Local suite at nice 0: 384 run, 1 timing failure (test_the_loop_restarts_into_changed_settings) that passed 5/5 on its own. Remote suite JOB_TEST_HOST=sttp2: Ran 12 OK (skipped=1). Installed on local and sttp2 at 3:02 PM ET (sttp2 loop re-executed into 0.9.3, heartbeat current, NRestarts 0), then sttp1 at 3:05 PM ET (same checks). Full review: Claude Sonnet 5.5 (sonnet) at high, two passes; findings fixed except per-cycle query cost and two cosmetic items (set aside).
<!-- SECTION:NOTES:END -->
