# Admission: start jobs only where they fit

Status: spec for TASK-003 (written 2026-11-09 12:05 ET; revised 12:20 and 12:50 ET after two full reviews;
"Per-job scope" revised 13:10 ET after a code review). Built so far: the per-job scope (job 0.6.0, protocol 5,
used only by a submit that carries a scope), then the loop, held submits, records, the client commands
(`--cpus/--ram/...`, `job run auto`, `job room`), holds and the loop's service command (all in job 0.6.0, not yet
released), progress files with projected ends and the RAM-trend alert, and `job history`. Not built yet:
rented machines as hosts (`hosts.d`).

## Why

Several agents share a few machines: servers that people also use directly, and rented machines that come and
go. Someone has to decide where each big job runs and whether it fits next to what is already there. When a
person or an agent does that by hand, it costs time on every job and goes wrong when two callers pick the same
free GPU.

Admission moves that decision into `job`. Each host runs one loop that measures what is in use, including
processes `job` did not start, counts the room that is left, and starts queued jobs only when they fit. Job
sizes come from measured runs, not guesses, and no rule uses a caller's estimate of run time.

A host without a settings file keeps today's behavior exactly.

## What a caller does

```bash
job room                                              # free room on every admission host
job run auto T-12 --pilot --data /path/to/input -- 'python -u run.py --n 50'
job run auto T-12 --like 5b94c0de -- 'python -u run.py'   # full run, sized from that pilot (token)
job run host2 T-12 --cpus 4 --ram 20G --gpus 1 --gpu-mem 6G -- '...'   # a named host, an explicit size
job run host2 T-12 --small -- 'sha256sum big.tar'     # the settings file's small size
job history --task T-12                               # records of every admitted job for a task
job hold host2 --gpu 0 --mem 18G --name model-server --unit model-server.service
job release host2 <hold-id>
```

- `auto` in place of a host name lets `job` choose the host (see "Placement"). A held job stays on the host it
  was sent to.
- Every job submitted to an admission host needs a size, from one of:
  - **`--pilot`**: a first run to measure the job. It starts counted at, and limited to, all the RAM room at
    release, and, with `--gpus N`, counted at all the free memory on the cards it gets (GPU memory is not
    capped). After `pilot.shrink_after_min` (default 5) of running, measured at least 3 times, the loop counts it
    at its RAM peak times `pilot.shrink_margin` (default 2), its soft limit, so other jobs start beside it; its hard
    limit stays, so a pilot that later loads more is held there (no swap), never stopped, and the loop raises the soft limit while
    the host has room (see "Resizing a job"). Its GPU count stays: GPU memory has no limit to hold it to, and a
    pilot may load its data before it uses a GPU. It has a time limit
    (`pilot.max_minutes`, or `--max-minutes`, never over `pilot.max_minutes_ceiling`, default the larger of 60 and
    `pilot.max_minutes`: a larger
    `--max-minutes` is refused at submit, and a pilot queued with one is stopped at the ceiling), so it never
    holds room for long; the limit counts from its start. It takes `--cpus` and `--gpus`, and a GPU pilot needs at
    least `pilot.gpu_min_gb` free on each card. It is released only when the RAM room is at least
    `pilot.ram_floor_gb` (default 16), so a pilot released on a busy host is not limited to the few GB left there
    and stopped within minutes; a host with less than that for jobs refuses pilots at submit. Its use is sampled
    every `pilot_sample_interval_s`.
  - **`--like TOKEN`** (or `HOST#ID`, the newest job with that id on that host): that job's measured peaks
    times the margins, each capped at the host's or card's maximum when the peak itself fits, and its peak disk
    rate. The size is printed (`sized like <token>: ...`). Accepted from a run that exited 0, or a pilot that
    reached its time limit, and measured at least 3 times while it ran; refused from a run that was killed for
    memory, crashed or was killed, because its peaks are only a lower bound. The new job runs on the host that
    holds the record: `HOST#ID` is sent only to HOST, and `auto` with a token tries the hosts in turn, the
    others refusing for want of the record. Sampled peaks are a lower bound even for a clean run; the margins
    and `ram_hard_factor` cover the gap between samples.
  - **`--like last`**: the same, from the newest record on that host of the same task id that exited 0, measured
    at least 3 times; only when no such run exists, from the newest pilot of that task id that reached its time
    limit (a pilot stopped early may not have reached the job's peak, so a complete run, even an older one, is the
    better measure), and the printed size says so. Runs of the submitting session come first; another session's
    runs of the same task id are used only when it has none (a task id is the caller's own name, and another session
    may use it for other work). The printed size names that run (pueue id, session, how and when it ended) and its
    peaks. An older host reads `last` as a token and refuses it for want of a record.
  - **Explicit sizes:** `--ram SIZE` (required; the job's hard RAM limit is `ram_hard_factor` times it), with
    `--cpus N` (default: the small size's CPUs), `--gpus N`, `--gpu-mem SIZE` (per GPU), `--gpu-share PCT`; or
    `--small`, the settings file's small size.
  - A submit with none of these is refused, with a message naming the options.
- Constraints: `--host NAME` (repeatable), `--gpu-model TEXT` (a substring of the GPU name), `--needs-path PATH`
  (repeatable; a host without the path refuses the job, so `auto` tries the next), `--data PATH` (prefer the
  host that has it; names the disk it reads), `--stop-at TIME` (`YYYY-MM-DDTHH:MM±HH:MM`, the offset required;
  the job is stopped then, and if it is still held then, it is dropped), `--in-containers` (see "Jobs that run
  containers"), `--restartable` (may run on hosts marked `preemptible`). `--max-minutes` is for pilots only.
- `--group G` keeps its meaning, a concurrency limit: the loop releases a job only while group G has a free slot,
  so release still means start. Without `--group`, admitted jobs go to the group `sched`, so on an admission host
  they run as soon as they fit, not one at a time as in pueue's `default` group.
- GPUs are assigned by admission: `--env CUDA_VISIBLE_DEVICES=...` is refused, and a job without `--gpus` gets
  `CUDA_VISIBLE_DEVICES=` (no GPU visible). A job that uses a GPU must ask for one.
- `job run` and `job submit` wake the caller with the same verdicts as today. Changes:
  - `ALERT` can also come from the admission loop (the message says why; the job keeps running). Each kind of
    alert fires once per job.
  - While a job is held, its wait prints a line saying why (for example `held: needs 18.0 GB on GPU 0, 9.4 GB
    free`) every 10 minutes, and `job ls` shows `Held` with the reason. Being held is not a verdict and does not
    end a multi-job wait. The submit itself computes the first reason by the loop's checks in the loop's order:
    its group (paused, or full), then the room in the loop's last snapshot, counting the jobs held ahead of it as
    `fit_now` does (each job's `--data` disk included), then the fairness rule as the last cycle applied it (with a
    stale or missing heartbeat: the loop is not running; with a live heartbeat and no snapshot yet: the loop is
    measuring the host), so the first line is never a placeholder and does
    not promise a start the loop would refuse. A job held by the fairness rule names the older job (task id and
    token) and that job's own reason. Task ids another session chose are shown with control characters removed
    and cut to 60 characters. A job held short of RAM whose size was not measured (not `--like`, not a pilot)
    gets one extra line, once per wait: a size below what the job needs ends in exit 137, so size it from a
    measured run. When a job is short of RAM, CPU or
    GPU memory, the loop adds a start estimate: the running jobs that hold that room, in order of their
    projected ends (see "Progress"), until what they free covers what it lacks (for GPUs, on as many cards as it
    still needs); the reason gives that time and the job whose end it waits for (or, when that job is already
    past its projected end, says room should free any time now), or says none is known because a job on the
    way has no projected end, or the room it lacks is outside use or holds, or it waits on a busy disk. A busy
    GPU (over `gpu_busy_max_pct`) does not stop an estimate from another card a running job frees. The time is in the host's zone; `job room --json` has it as `start_estimate`.
  - A submit that cannot fit on any host even when that host is empty (its capacity minus headroom; for RAM, the
    job's hard limit must fit) is refused at once with `WRAPPER_ERROR` and the reason.
  - When a job's command ends, any processes it left running (for example a `nohup ... &`) are stopped within one
    cycle. A job that needs a service to outlive it starts the service some other way.

`docs/usage.md` gets a section listing these changes for admission hosts.

### Progress

The runner sets `JOB_PROGRESS` to a file path for every job. A job that appends lines `done total` there (for
example `120 6264`) gets a projected end time on an admission host: the loop notes the time of each new line
and projects from the rate over the last 20 lines; `job ls` and `job room` show it. A line that
jumps over 20 times as many units as usual, over 20 times as fast (units an earlier run had done, skipped), does
not set the rate. The time since the last line counts: the end moves on when the next
line is late, and is dropped once the job has been silent for 3 times its longest recent step. A job without
progress has no projected end. A new `total` starts a new series. The loop also records the RAM size basis at each progress
line: once there are 3 lines covering at least 5% of `total`, if RAM grows with `done` and the trend reaches the
job's RAM limit before `total`, the owner gets ALERT early, before the kernel would stop it.
Projections are shown by `job ls`, `job room` and `job history`. Deployments may use them (for example, to warn
before a rented machine's budget runs out).

## Host settings file

`~/.config/agent-pueue/admission.json`. Its presence makes a host an admission host. JSON, because the tool is
standard-library Python 3.8. An example for a 32-thread host with 256 GB RAM (illustrative numbers):

```json
{
  "state_dir": "~/.local/state/agent-pueue/admission",
  "cpu_busy_threads_max": 28,
  "placed_cores_max": 48,
  "ram_headroom_gb": 24,
  "ram_hard_factor": 1.5,
  "memory_pressure_max_pct": 10,
  "gpu_headroom_mb": 1024,
  "gpu_busy_max_pct": 90,
  "iowait_max_pct": 20,
  "disk_busy_max_pct": 30,
  "disk_heavy_mb_s": 50,
  "disks": ["/", "/data", "/scratch"],
  "outside_window_s": 600,
  "cpu_window_s": 600,
  "warmup_s": 600,
  "sample_interval_s": 15,
  "pilot_sample_interval_s": 1,
  "fairness_wait_min": 30,
  "fairness_gpu_ahead_min": 120,
  "fairness_small_fraction": 0.1,
  "oversize_after_min": 30,
  "oversize_fraction": 0.5,
  "resize_margin": 1.25,
  "undersize_stall_pct": 10,
  "auto_resize": true,
  "auto_shrink_min_saving": 0.2,
  "grow_at_fraction": 0.9,
  "grow_stall_pct": 2,
  "grow_factor": 1.5,
  "small": {"cpus": 1, "ram_gb": 4},
  "auto_resize_retry_min": 5,
  "pilot": {"max_minutes": 30, "max_minutes_ceiling": 60, "gpu_min_gb": 2, "ram_floor_gb": 16,
            "shrink_after_min": 5, "shrink_margin": 2},
  "margins": {"cpu": 1.2, "ram": 1.25, "gpu_mem": 1.15},
  "preemptible": false,
  "oom_score_adj": 500,
  "gpu_env": {"TF_FORCE_GPU_ALLOW_GROWTH": "true", "XLA_PYTHON_CLIENT_PREALLOCATE": "false"}
}
```

- `state_dir` (default `~/.local/state/agent-pueue/admission`, home-expanded, never taken from `XDG_*`, so the
  loop's environment and an ssh session can't disagree) holds the queue files, records and lock. It must be on a
  local disk, not a network filesystem. The scripts and
  exit records of every job are under `$XDG_STATE_HOME/agent-pueue` (default `~/.local/state/agent-pueue`), as
  before admission, so ssh sessions and the user manager must agree on `XDG_STATE_HOME` (both leave it unset on
  a stock Ubuntu).
- An unreadable or invalid file stops admission on that host: submits there are refused with the reason. It
  never falls back to admitting without rules.
- `disks` lists paths; each is resolved to its disk at loop start, and `job room` shows each disk's busy time.
  `warmup_s` (default: the longer window, at most that) is how much unbroken measurement the loop needs before
  it releases anything (see "The admission loop").
- Needs cgroup v2, kernel 5.19 or later (`memory.peak`), systemd 243 or later (scope `OOMPolicy`), and a user
  manager that outlives logins (lingering). `job admission <host> start` checks these with a test scope and
  refuses to start the loop when one is missing; there is no mode without limits.
- `systemd-oomd` can kill healthy jobs, the loop or pueued. Ubuntu lets it kill part of an account when the whole
  account's memory pressure stays over 50% for 20 s, and a busy disk alone can cause that with most RAM free.
  Check with `oomctl`: `user@<uid>.service` of the account that runs the jobs should not be listed under memory
  pressure. To turn it off, the host's admin adds a drop-in for `user@<uid>.service` with
  `ManagedOOMMemoryPressure=auto` under `[Service]` and runs `systemctl daemon-reload`; nothing restarts. The RAM
  limit of each job still applies.

## The admission loop

`job _admit` runs on each admission host, one instance (an exclusive lock on `state_dir/loop.lock`). It runs as
a systemd user service with `Restart=always`: `job admission <host> start` writes
`~/.config/systemd/user/agent-pueue-admit.service`, enables and starts it; `stop` disables and stops it;
`status` shows the service state, whether the settings are valid, and the heartbeat's age. The user manager
must outlive logins (`loginctl enable-linger`), as pueued's does. On a host without a systemd user manager (some containers), it can
run as a pueue task in its own group `admission`, parallel 1; there it dies with pueued and nothing restarts it,
which the heartbeat makes visible.

It writes a heartbeat (`state_dir/heartbeat`) every cycle. A heartbeat older than
`max(3 × sample_interval_s, 120 s)` (longer than one slow pueue call) means the host is not admitting: `room`
says so, `auto` skips it, and held jobs' waits get ALERT. When `bin/job` changes on disk (after an install), the
loop re-executes itself with the new code, and when its settings file changes, with the new settings, since
submits read them at once (a settings file that is not valid is logged and the loop keeps its own).

Each cycle it measures, counts room, releases held jobs that fit, and writes samples, records and alerts. An
error in one cycle is written to the journal and the loop goes on; the heartbeat is renewed only by a cycle that
completes and could read pueue's status, so an error that repeats, or pueued being down, shows as a stale loop.

Its last samples are kept in `admission.sqlite` (`recent`, the longest window plus a minute), so the windows
carry on over a restart or an install. The loop releases nothing until it has `warmup_s` of unbroken
measurement (a gap longer than the heartbeat limit breaks it): after a long stop it can't know the outside use
over the windows. Meanwhile held jobs say `the loop is measuring this host first`, `job room` says so, `auto`
may hold jobs there but not start them, and holds are refused.
Between cycles it checks the results folder every second, so a job ending wakes it at once.

### Submitting, holding and releasing

Submits and releases on a host take one short lock (`state_dir/queue.lock`), so the room a submit sees and the
room the loop releases into can't race.

- `host_submit` on an admission host, under the lock: creates `sched` if it is missing (parallel 256); checks the
  token against existing tasks (a retried submit returns the first one, unless that one is a held task without
  a queue file, left by a submit that failed after `pueue add`: that task is removed and the job queued again);
  writes `state_dir/queue/<token>.json` (written to a temporary name, then renamed) and the job's first record;
  then adds the task with `pueue add --stashed`. A submit that fails removes its queue file, its record and, if
  pueue added it, its held task. The loop ignores a stashed task without a queue file and a queue file without
  a task.
- A queue file and pueue can disagree. A job marked released whose task is still held (the loop stopped
  between the two) is held again; a held job whose task started anyway (a `pueue enqueue` that failed after
  pueue acted, or a person) is counted as released from then on, and ends with a record. When `pueue enqueue`
  fails, the job stays counted, since pueue may have acted.
- The client treats a host's refusal (its JSON reply says so, or `job` there rejects the command line) as
  definite. Anything else without a reply (ssh failed, `job` there was killed) means the request may or may not
  have taken effect, so a submit is retried only with the same token, and `auto` never sends it to another
  host.
- A submit marked `fit_now` (used by `auto`) is queued only if the job would be released in the next cycle,
  counting the jobs already held ahead of it, by the same checks the loop makes (a heavy-disk job's busy `--data`
  disk included); otherwise it is refused without queueing, and `auto` tries the next
  host.
- Release, under the lock, is `pueue enqueue <id>`, only while the job's group has a free slot and is not
  paused. A paused group gets one ALERT per held job.
- A job is in flight, and counts against room, from release while its pueue task is Queued, Running, Paused or
  Locked, or while its scope's `job/` cgroup has processes. A job paused with pueue still holds its RAM and GPU memory.

Jobs in other groups on non-admission hosts, and anything started outside `job`, are not admitted jobs: their
use is outside use.

### Per-job scope

Three layers, all written by `job`:

1. **The wrapper**, pueue's child, as today. It ends any scope an earlier run of the same job left (a restart
   reuses the token), runs the scope, and writes the exit record.
2. **`systemd-run --user --scope --quiet --unit=agent-pueue-job-<token>.scope -p Delegate=yes
   -p OOMPolicy=continue -p CPUWeight=<1 or 100>`**, with `XDG_RUNTIME_DIR=/run/user/<uid>` set explicitly
   (without it `systemd-run --user` fails). The scope is delegated, so the shim can divide it. The RAM limit and
   the GPUs come from an assignment file the wrapper reads: written at submit for a scope given in the request,
   or by the loop at release for an admitted job.
3. **The shim**, inside the scope. It first checks that it is in its own scope (it never changes any other
   cgroup), then splits the scope into two cgroups: `shim/`, where it moves itself, and `job/`, which gets
   `memory.max` (the hard limit), `memory.swap.max` 0 and `memory.oom.group` 1. It reads these back; if any
   step fails or a value did not take effect, the job does not run and the result is a wrapper error naming
   the step. It runs the command in `job/` at the wrapper's priority (nice 19 and idle I/O, or normal with
   `--normal-priority`), with `oom_score_adj` from the settings, so the kernel's global out-of-memory killer
   picks jobs before other users' processes.

Because the shim is outside `job/`, it outlives a memory kill of the job. When the command ends it waits up to
two seconds for processes still dying from a kill, stops any processes the job left behind (`cgroup.kill`), then
writes `job/`'s final `memory.peak` (which counts page cache, so it is not a RAM size), `memory.events` and
`cpu.stat` next to the exit record, and exits with the command's code. How the job ended, from those counters:

- `oom_kill` or `oom_group_kill` above 0 with `oom` above 0: it went over its RAM limit; the whole job was
  stopped.
- `oom_kill` above 0 with `oom` 0: the host ran out of memory and the kernel's out-of-memory killer stopped the
  job while it was under its limit.
- Exit 137 (signal 9) with no out-of-memory event: not its RAM limit; systemd-oomd, a person or the job itself
  sent it (the exit code can't say which).
- A clean exit (0) stays a success; a memory kill of a process it left running is noted.
- The shim's record is missing although the job started: the whole scope was killed from outside, for example by
  systemd-oomd.
- The `started` marker is missing: `systemd-run` failed or the setup failed. Recorded as a wrapper error,
  never as the job's exit.

These hold on every systemd version the spec supports; none of them needs systemd's `MemoryPeak` property
(systemd 256 and later). The kernel stores the limit in whole pages, so limits are rounded to pages.

The limits guard against accidents, not against a job that sets out to escape them: the job runs as the user who
owns its scope, so it could change them. Restarting the user's systemd manager (or losing lingering) ends every
scope, as it ends pueued.

Limits and settings:

- **RAM:** the hard limit on `job/` is the job's size times `ram_hard_factor` (a pilot's is its counted room).
  Room is counted at `max(hard limit, current use)`, so a job can grow up to its limit without taking room
  other jobs were counted into, and only past the hard limit is it stopped. `memory.swap.max` 0 keeps an over-size job from spilling
  into swap. `memory.oom.group` 1 stops the whole job when one process is killed for memory, instead of leaving
  it running short of a worker.
- **CPU:** no quota; a quota throttles jobs that size their worker pools from the core count. Ranking jobs below
  other users' work needs CPU weights set by root on the slices involved (the user's own `user-<uid>.slice`, and
  any slice other users' work runs in, such as a notebook server's); that is up to the deployment. Nice ranks
  processes only inside one cgroup, and each job is a cgroup of its own, so a job at idle priority gets
  `CPUWeight=1` (about nice 19's share) and one at `--normal-priority` gets 100.
- **GPU:** `CUDA_VISIBLE_DEVICES=<GPU UUIDs>` and `CUDA_DEVICE_ORDER=PCI_BUS_ID`; the assigned UUIDs are also in
  `JOB_GPU_UUIDS` for jobs that pass them on (for example to a container). Among cards that fit, the one with the
  least room that still fits is chosen. `--gpus 2` takes two cards on one host. Code with a hard-coded device
  number other than 0 fails under this; it should use device 0..N-1. The `gpu_env` settings are added unless the
  job's `--env` sets them.
- **Probe:** `job admission <host> start` runs a test scope with the same setup as the shim and checks that
  `memory.max`, `memory.swap.max` and `memory.oom.group` took effect on its `job/` and that `memory.peak`
  exists. If not, it refuses to start the loop, and the host stays without admission: there is no mode
  without limits.

### Ending, killing and clean-up

- `job kill` first records the job's use so far (its shim dies with it), then kills the pueue task and every
  process left in the scope with SIGKILL, as `pueue kill` does, so detached processes end at once.
- Processes a job leaves behind when its command ends are stopped by the shim within two seconds.
- Each cycle the loop stops any scope named `agent-pueue-job-<32 hex>` of one of its admitted jobs (in the queue
  or the records) that has started and still has processes after its task is Done (the shim was killed, for example by a `pueue kill` outside `job`), or after its task is absent in a
  status read that succeeded and this host has the job's shim script, unless the job started again after the
  status was read. A failed or timed-out pueue read never counts as "absent". Scopes with other names, and
  scopes of tasks pueue still runs, are never touched.
- A pilot past its time limit or a job past `--stop-at` is killed while Running; a paused one is killed once it
  is resumed. A kill that fails is tried again each cycle, with an ALERT. The wait ends `KILLED` with a note
  saying the loop stopped it and why; a pilot stopped at its time limit ends `PILOT_TIME_LIMIT` (exit 207, used
  for nothing else) with the note "as planned", so it is not read as an out-of-memory kill (137).

### Jobs that run containers

Processes started by a container engine run in the engine's cgroups, outside the job's scope: the scope's
limits, nice and per-job measurement don't reach them, and their use shows as outside use. A job that runs its
work in containers says `--in-containers`. It is counted at its hard limit until its containers' use has had
`outside_window_s` to appear as outside use, then at zero, so its use is counted twice only for that window
(the safe direction). Its containers are not bounded by that limit, so room is kept for them only as their
measured use grows. Deployments that want limits on container work set them in the container engine.

### Measurement

**GPU**, through NVML via `ctypes` (standard library), one pass per sample:

- Per card: total and free memory (`nvmlDeviceGetMemoryInfo`); used means `total − free`, so memory the driver
  reserves counts as outside use. The `nvidia-smi` fallback reads `memory.total` and `memory.free` too, so both
  paths agree. Name, UUID and utilization.
- Per process: compute and graphics process lists, merged by pid (they overlap), with each one's GPU memory.
  Utilization is the card's, not per process. When NVML fails, the loop reads `nvidia-smi` (compute processes
  only) and tries NVML again after 10 minutes.
- Because device and process values come from separate calls, the outside-use value of a sample is the lower of
  two consecutive passes, on both paths.
- Utilization for the busy rule is the average over the last minute.

**Per admitted job**, from its scope's `job/` cgroup: `memory.current`, `memory.stat`, `cpu.stat`. The RAM size basis is
`memory.current − active_file − inactive_file` (anonymous, shared and kernel memory; `/dev/shm` included, file
cache excluded). Per-process GPU values map to a job through `/proc/<pid>/cgroup`. The disk rate comes from
`/proc/<pid>/io` summed over the scope's processes (a soft value: short-lived children are missed).

**Per host:** busy threads from `/proc/stat` deltas; `MemAvailable`; memory pressure leaving out the jobs
stalled against their own limits (below); per-disk busy time from `/proc/diskstats` deltas for the devices in `disks`.

**Memory pressure.** The pressure check protects the host's other users when RAM is really short. The system-wide
figure (`/proc/pressure/memory`) also counts a job stalled against its own `memory.max`: one job thrashing in its
own limit can put it over the limit on a host with plenty of RAM available, and holding every other job does not help
it. The cgroups read are:

- the members, the cgroups that hold no job scope: each top-level cgroup (`system.slice`, `init.scope`, a
  top-level slice such as one for students, ...), each read as one cgroup with everything under it, each user's
  slice under `user.slice` on its own (all users together would hide one who stalls), and, inside this user's
  slice, every unit beside the job scopes (pueued, the loop, sessions);
- the job scopes (every `agent-pueue-*` scope of this user, admitted or not), each read at its `job/` cgroup.

A member counts at its `full avg10`, whatever its own limits: a cgroup outside the jobs at its own limit can hide a
real shortage (its `memory.events` count is hierarchical, so one container at its limit would hide all of
`system.slice`), and students' notebooks are killed when total use passes a fixed line, so a real shortage must
always hold jobs.

A job is stalled against its own limit when, over the sample interval, both its `full` stall time
(`memory.pressure` `total=`) and its `memory.events` `max` count grew; on first sight (a new job, a restarted loop),
when it has reached its limit before and its `memory.current` is within 5% of its effective limit (the lowest
`memory.max` of it and its ancestors). A job whose stall time did not grow adds nothing (its `avg10` is only
decaying from a stall that ended, as after a thrashing burst); one whose stall time grew adds its `full avg10`,
except that a job stalled against its own limit is left out while the host is not in global reclaim: that is it
being undersized, not host pressure.

The host is in global reclaim when the sum of the `allocstall_*` counters in `/proc/vmstat` grew over the sample
interval. The kernel counts these only for direct reclaim that is not aimed at one cgroup (`mm/vmscan.c`,
`do_try_to_free_pages`: `if (!cgroup_reclaim(sc))`), so a cgroup reclaiming against its own `memory.max` never adds
to them. Where it can't be told (the loop's first sample, a kernel without the counters, an unreadable file), the
host counts as in global reclaim (the safe side). In global reclaim the figure the check uses is the system-wide
`full avg10`, with nothing left out. Otherwise the cgroup figure is the highest of the members' and the jobs'
figures, and the figure the check uses is the lower of it and the system-wide `full avg10`, so it is never more
sensitive than the system-wide figure alone: a job thrashing alone raises the system-wide figure while the cgroup
figure stays low, and in a real shortage both are high.

A member whose pressure file cannot be read (other than one that has just gone, `ENOENT`, or `ENODEV` when it went
between the open and the read), or no member at all, means the system-wide figure is used alone, which counts every
job's own stall (the safe side); `job room` and the held reason say which source holds, name the cgroups that could
not be read, and say in which cgroup the cgroup figure is highest. The ram room check is unchanged.

Not supported: a job thrashing against an ancestor's limit (a `MemoryMax` on the user's slice or on the pueue
service). Its own `memory.events` `max` count does not grow then, so its stall counts as host pressure and holds
other jobs; the admission loop assumes the only memory limits above the job scopes are the host's RAM.

A job stalled against its own limit for over `undersize_stall_pct` of the last minute (its `job/` cgroup's
`full avg60`, while it is at its limit) is undersized: its owner gets one ALERT saying so (its stall, limit, use
and file cache), and `job room` shows it under the job while it lasts. With `auto_resize` on, the loop first raises
its limit (see "Resizing a job"), and the ALERT is made only once it found no room to do so. The ALERT is made only when the host is not
in global reclaim (by the same signal), nothing outside the jobs stalls (every member's figure under 1%, all of them
read), and `MemAvailable` is above `ram_headroom_gb`: otherwise global reclaim may be what stalls it, and the
once-per-job ALERT is not spent on a doubtful case. With `auto_resize` off, a running job's limit is never raised;
the owner kills it and submits it again with a larger size, or measures it with `--pilot`.

### Room

For each resource, outside use is measured (what admitted jobs don't account for), and admitted jobs count at
the larger of their size (for RAM, their hard limit) and their current use. A job that ends frees its room at
once.

- **GPU memory, per card:** `total − gpu_headroom − outside − Σ over admitted jobs of max(size on the card,
  current use on the card) − Σ over holds on the card of max(size, own use)`, where `outside` is the highest
  over `outside_window_s` of `max(0, used − jobs' use − holds' own use)`. A job's use counts on every card it
  uses, including one it was not given (it set `CUDA_VISIBLE_DEVICES` itself, for example), and that gets an
  ALERT. A hold's own use is the GPU memory of the
  processes it names (`--while-pid` and its descendants, or the cgroup of `--unit`/`--cgroup`); a hold that
  names none is counted at its size and its real use again as outside use (safe, but it wastes room), so
  services should name their processes.
- **RAM, per host:** the lowest over `outside_window_s` of `MemAvailable + Σ admitted jobs' current use + Σ RAM
  holds' own use` (what would be free with no admitted jobs and no RAM holds), minus `ram_headroom`, minus `Σ
  over admitted jobs of max(hard limit, current use)`, minus `Σ over RAM holds of max(size, own use)`. Admitted
  jobs are the jobs in this loop's queue or records: another job scope of the user (a job this loop did not
  admit) is outside use, since it is not counted. A job is
  counted at its hard limit (`ram_hard_factor` times its size, a pilot's counted room), not its size, and never
  below the `memory.max` its cgroup has now (a running resize lowers the limit before the count), and fits
  only if its limit fits, so jobs that grow up to their limits together still leave `ram_headroom` free. A RAM
  hold's own use is its cgroup's `memory.current` less file cache (`--unit`/`--cgroup`), or the sum of
  `Pss_Anon + Pss_Shmem` of `--while-pid` and its descendants. Where a process's `smaps_rollup` can't be read
  (another user's process, a kernel without `Pss_Anon`), it is a lower bound instead: the larger of that sum and
  the biggest single process's `RssAnon + RssShmem`, since own use counted too high would give its room out
  twice. A process or cgroup is the own use of one hold only, the oldest that names it, so two holds on the same
  or nested processes (a service that registers again before its old hold ends) don't add it back twice. A RAM
  hold that names no processes is counted at its size and its real use again as outside use. Nothing is released
  while memory pressure outside the jobs' own limits ("Memory pressure" above) is over `memory_pressure_max_pct`.
- **CPU, per host** (CPU can be shared by time, so older jobs count at their measured use): `outside` is the
  average over `cpu_window_s` of busy threads minus the admitted jobs' measured threads. A job fits when
  `outside + Σ over jobs older than cpu_window_s of their average use over it + Σ over younger jobs of max(size,
  their use) + its CPU size ≤ cpu_busy_threads_max`, and the CPU sizes of admitted jobs including it total at
  most `placed_cores_max`.
- **GPU time, per card:** closed to new jobs when its average utilization over the last minute is over
  `gpu_busy_max_pct`, or the recorded GPU shares of its admitted jobs add up to more than that. These are
  fractions of time with any kernel running, not exact shares, so this is a soft rule.
- **Disk:** a job whose earlier run (its `--like` record) read or wrote faster than `disk_heavy_mb_s` at its
  peak is not released while the disk of its `--data` path is busier than `disk_busy_max_pct`, or while iowait
  is over `iowait_max_pct` and that disk is the busiest. A job's disk rate is the sum of `read_bytes +
  write_bytes` from `/proc/<pid>/io` over its processes between samples (the io controller is not delegated to
  user managers, so cgroup `io.stat` is not available).

Room a job is sized for but doesn't use is not given to others for memory, because whoever got it would fail
when the first job grows back. The record keeps the measured peaks, so the next `--like` uses the measured number.

### Fairness

Release is oldest first. Once the oldest held job has waited `fairness_wait_min`, a younger job is released only if it
takes nothing from a resource on which the oldest job is short, or takes little of it; a resource is one GPU card, or
one host's RAM, CPU or disk. A card whose total memory less `gpu_headroom_mb` is under what the oldest job needs is
not one it is short on. A younger job matched to a card that is kept is tried on the other cards before it waits.
Little means: what the younger job is counted at on each such resource (RAM at its hard limit, CPU at its size, GPU
memory at its size), added to what the younger jobs already let past the oldest and still in flight take there, stays
under `fairness_small_fraction` of what the oldest lacks of it. What it lacks is the smaller of its shortfall now and
its shortfall when it was first blocked, kept in its queue entry, so a stream of small jobs cannot set it back by more
than that share; a held resize of the oldest job starts that measure again from its new size. A resource it is short
of in a way no amount measures (a GPU busy over `gpu_busy_max_pct`, a busy disk) lacks 0, so no younger job takes from
it, as before. A pilot lacks the RAM it is short of its floor (`pilot.ram_floor_gb`, or its size if larger), like any
other job, so a younger job counted at under the small share of that may pass it; a pilot that has its floor of RAM
room is not short of RAM, and younger jobs may take RAM it would otherwise get at its release (a pilot is counted at
all the RAM room when released). A held job does not block others when it is held for a reason other than room (its
group is full or paused), or when it would be short even with every admitted job on the host ended, because outside
use and holds alone leave too little.

RAM the oldest job will not need is lent. When enough running jobs have ended for it to start, some RAM is left over;
a younger job counted at no more than that may start, however long it runs, as it does not delay the oldest one. Which
jobs end first is not known for sure, so the loop takes the least that could be left over: jobs with a projected end
are taken to end in that order, and a job without one, or past it, may end at any time. So one running job of unknown
length that frees only just enough means nothing is lent. Nothing is lent either while a pilot is counted at all the
room, before it is cut to its use. `fairness_small_fraction` of the oldest job's own need is
kept back, as outside use moves. The amount is worked out again each cycle from the room as it is, so jobs let in use
it up; the small share above still applies when nothing is left to lend, and can use part of what is kept back. The
oldest job can still be delayed when projected ends come in another order, or when outside use or the growth of a
running job (Resizing, below) takes more than is kept back, or when it could have started on the part a running job
gives up as it is cut to a smaller size. CPU, disks and GPUs are not lent.

While the GPUs the oldest job is short on are not expected within `fairness_gpu_ahead_min` (from the projected ends of
the running jobs on them), or no time is known, only those GPUs are kept for it: RAM, CPU or a disk kept for hours
before its GPU frees would stand idle and not start it sooner. The next oldest job then gets its own room kept in the
same way, up to the first one that has all it lacks kept. The lead time is for jobs already let in to end: a job that
outlives it can delay the oldest one. A GPU that an admitted job holds memory on counts as free of load once that job
ends, so a busy card does not turn the rule off. A busy card shared by several admitted jobs is expected when the last
of them ends, as the loop can't tell which one makes the load.

### Resizing a job

Running jobs are counted at their hard limit, so a job sized far above its use keeps room from others, and one
sized below its use stalls or is stopped. With `auto_resize` on (the default), the loop resizes running jobs
itself and asks nothing of their owners:

- **Shrink to a soft limit.** A running job (not one that runs its work in containers) that has run
  `oversize_after_min` (a pilot: `pilot.shrink_after_min`) and was measured at least 3 times gets a soft RAM limit
  (its `job/` cgroup's `memory.high`) at the limit of the size `--like` would give it (a pilot: its peak times
  `pilot.shrink_margin`), never under the resize floor `job resize` checks, and is counted there, or at its use now
  if that is more. Its hard limit (`memory.max`) is kept: a job at its soft limit is held there by the kernel (jobs
  run without swap, so it makes no progress until it is raised), never stopped, so a later phase that needs more does not end it, and the loop raises the soft limit (Grow). It is made
  when it lowers the count by at least `auto_shrink_min_saving` (default 0.2), not while the job stalls in its own
  cgroup or reads dropped file pages back, not within `oversize_after_min` of a grow (it needed the room lately), and
  a refused one is tried again after `auto_resize_retry_min`. Only the loop sets a soft limit, in the job's queue
  file and record, which `job resize` does not write. Its record's `resized` entry says `"auto": "shrink"` with
  `soft_limit` from and to. No oversize ALERT is made for a job the loop cuts.
  A job that is not a pilot is cut below its declared size only on evidence over a whole run: what it used so far
  may be an early phase (file copies before a fit), and a later phase that needs its size would sit at the soft
  limit making no progress whenever the host has no room to raise it. The cut never goes under the highest RAM
  peak of an earlier complete run of its task on the host (exited 0, measured at least 3 times, never held at a
  soft limit, and declared at least as large as this job, from any session: a smaller run of the same task id says
  nothing about a bigger one; and the run its `--like` came from, if a complete run) times `margins.ram`. A job
  with no such run is not cut at all, since only its owner knows its phases; its owner gets one note instead (kind
  `oversize_unmeasured`, marked `notice`: a wait prints it as `job: HOST#ID note: admission: ...` and keeps
  waiting), saying its peak so far is under `oversize_fraction` of its size but covers only the part of the run
  seen so far, so a later phase may need its declared size. The note gives no size to resize to: a `job resize` to
  that peak would lower its hard limit under what such a phase needs. Nor is a job cut that was held at a soft limit earlier in the same
  run, or one whose owner gave it a RAM size with `job resize` while it ran, including a resize that lands while a
  cycle runs: the job's queue and resize files are read again right before the cut. A pilot, released at all the
  room with no size of its own, is cut by its use as above.
- **Grow.** After the room is measured each cycle and before held jobs are released, a running job (not one in
  containers) that presses against its limit (its soft limit if it has one, else its hard one: its use, file cache
  excluded, at `grow_at_fraction` of it; a stall over `grow_stall_pct` of the last minute against it; or a RAM trend
  from its progress lines on course to reach that share) gets that limit raised to `grow_factor` times it, as far
  as the RAM room allows (the room is the host's, after limits, holds and `ram_headroom_gb`, and is lowered by what
  the grow took before anything is released). A soft limit is raised up to the hard limit, then lifted, and the
  hard limit is raised from then on, with the record, resize file and assignment `job resize` writes, made under
  the queue lock after the cycle's records are committed (lock order: the queue lock, then the records), never put
  back. One grow takes at most `grow_factor` times the limit, so a leak or a trend fit takes room by steps a cycle
  apart, not all at once. A soft limit the shrink rules above would not set now is raised, as far as the room
  allows, whether or not the job presses it: to the job's hard limit (lifted) when it would not be cut at all (its
  owner gave it a RAM size with `job resize` while it ran, or no complete run as large is known, as for a cut an
  older loop made), else up to the lowest soft limit that run's peak allows. Raised only for that reason (not held,
  not pressing), it goes to that limit and no further, so the shrink rules do not cut the excess back. A job held at its soft limit (its `memory.events` `high` count grew: it makes no progress)
  has the soft limit doubled, not raised by `grow_factor`, the loop's next cycle comes at `pilot_sample_interval_s`,
  and a soft limit that would reach 95% of the hard limit is lifted instead. That count also makes the job's stall
  its own (not host memory pressure), like a stall at its hard limit. Such a job's record gets `soft_capped`: its peak
  may be its soft limit rather than its need, so `--like` (and `--like last`) does not size from a pilot that was
  held. A job whose cgroup has lost its soft limit (it restarted into a new scope) is counted at its hard limit
  until the loop cuts it again. A raise under 5% is not made: the job is marked `grow_blocked`, and only then does an
  undersized ALERT go to its owner. Its record's `resized` entry says `"auto": "grow"`.

With `auto_resize` off, two tools let a job's owner give room back:

- **Oversize ALERT.** When an admitted job that is not a pilot (and does not run its work in containers) has run for
  `oversize_after_min` and was measured at least 3 times, and its RAM need so far is under `oversize_fraction` of
  its size, its owner gets one ALERT: what it peaked at, its size, what it is counted at, and a size to shrink to
  (what `--like` would give: the peak times `margins.ram`, at least the resize floor below, rounded up to 0.1 GB, and
  up again if that size as written would parse to a limit under the floor). Its need is its sampled RAM peak, or,
  when its progress lines (`$JOB_PROGRESS`) show RAM still growing, the RAM that trend reaches at its `total` if
  higher: a job on course to need its size is not oversized, and the suggestion covers where it is going (the alert
  says so). The alert, the suggestion and the resize floor use one measure, what the job can't give back (the resize
  floor, below), so the suggested size is one `job resize` accepts when the alert is made. No alert is made
  when no size would be accepted: the floor leaves nothing to give back, or `ram_hard_factor` was raised after its
  release so that the smallest size covering its floor gives a limit over the one it runs under.
  A new client prints the exact `job resize` command; `job room` shows the same under the job while it holds.
- **`job resize HOST ID [--token T] [--ram SIZE] [--cpus N]`** (at least one of `--ram` and `--cpus`), a host
  operation (`resize`). For a held job the host's capacity (a GPU query) is read before the queue lock, as for a
  submit, and only then: a running job's shrink needs no capacity. The rest runs under the lock:
  - A **held** job takes the new size and keeps its submit time, so its place in the queue does not change. It is
    refused a RAM size below the highest RAM peak recorded for an earlier finished run of the same task id on that
    host, from the same session's runs when it has any, else any session's (the reply names that run and its
    session), and a size that could never fit the host (the submit check).
  - A job the loop has marked released whose task is still stashed (released this cycle and not yet enqueued, or
    about to be held again) is refused with "being released; try again after its next cycle", not "has ended".
  - A **running** job (released, its task in flight) may only shrink, and its RAM limit is never raised. It must
    have been measured at least 3 times, and its scope must be one of this user's job scopes on the host, with a
    writable `job/memory.max`; otherwise the resize is refused and nothing changes.
    - What happens to its RAM limit: with `--ram`, its new hard limit is `ram_hard_factor` times the new size, by
      the host's settings now. It is refused when that is above the limit it runs under now (the lower of its
      recorded limit and its cgroup's `memory.max`; `ram_hard_factor` may have grown since its release), and when
      it is under the resize floor, what the job can't give back if its limit is lowered: the largest of its
      sampled RAM peak times `resize_margin` (on the RAM size basis), its use now less the file cache a lower
      limit drops, and the kernel's peak of its `job/` cgroup (`memory.peak`, which catches spikes between
      samples). The file cache a lower limit drops is `inactive_file` plus the part of `active_file` that is not
      memory-mapped (`file_mapped`): hot mapped pages, such as code and data a program reads through `mmap`, are
      its working set, and dropping them only makes it fault them back; less the pages that are dirty or under
      writeback (`file_dirty`, `file_writeback`), which must be written out before they can go. `memory.peak`
      counts file cache, so that cache is taken off it only when both hold: `memory.peak` is under 0.9 of the
      job's `memory.max`, and it was seen by sampling (within 2% of the highest `memory.current`, cache included,
      that the loop sampled for the job; a reading taken by the resize itself does not count), so the sampled RAM
      peak measured what was not cache at that peak. Otherwise the whole `memory.peak` is the floor: a peak
      between samples is of unknown make-up (an anonymous spike that squeezed the cache out, with the cache
      refilled since, looks the same), and a job whose peak reached its limit filled it with something unknown,
      so a job that sits at its limit (a streaming job that fills it with cache, too) cannot be shrunk. Nothing
      about the cache at the peak is assumed. A limit under a real spike ends the job; one too high only keeps
      room idle. A `--cpus`-only resize keeps the limit it runs under.
    - It is also refused, saying which, while the job is short of memory in its own cgroup (its `memory.pressure`
      `full avg60` over 1%) or reads dropped file pages back in (its `memory.stat` `workingset_refault_file` grew
      since the loop's last sample, which the loop keeps in its queue file; before the loop has sampled it once,
      the resize is refused with "try again"): a lower limit would make either worse. It is refused too when
      either can't be read (no pressure file, no refault counter): a shrink whose safety can't be checked is not
      made. No oversize ALERT is made in any of those cases either.
    - `--cpus` may not go under its measured CPU peak.
    - Order: its scope's `job/memory.max` is lowered and read back first, before the queue lock (lowering it can
      force a long reclaim, and submits and the loop wait on that lock); then, under the lock, the job is checked
      again to be the same running job at the same size and limit (if not, its limit is put back and the resize
      is refused with "try again"; put back never above the limit recorded for it then, which a resize that ran
      meanwhile may have lowered, and not at all when its `memory.max` was changed by someone else since), then
      the record, then the resize file
      the loop counts by; a step that fails puts back the ones before it, so a reported failure leaves nothing
      changed. The loop counts a running job at the larger of its recorded limit and its cgroup's `memory.max`,
      so between the steps it is never counted below its real limit. A restart of the job reads the new limit
      from its assignment file, and each cycle the loop lowers a resized job's `memory.max` again if a starting
      scope set the old one. It is counted at the new limit from the next cycle.
    - A soft limit (`memory.high`) the loop gave it is not lifted by the resize: lifting it counts the job higher,
      and only the loop, between measuring the room and releasing held jobs, knows whether the host has that room.
      A `--ram` resize (its own size or less, at or above its use) marks the job so the loop lifts the soft limit
      to the new hard limit as soon as the room allows (part way as room frees before that) and never cuts it
      again; until then it is held and counted at the soft limit, and the reply says so in plain words, with the
      room that takes and the room at the loop's last cycle. A `--cpus`-only resize leaves the soft limit to the
      loop's usual grow, and the reply says that too. While the job is held at a soft limit no higher than its new
      hard limit, its stall and file refaults are against that soft limit, which the resize does not lower, so they
      do not refuse it.
    - Its verdict, if it later goes over its limit, names the limit it ended under (its cgroup's `memory.max` at
      its end), and its record keeps that limit.
  - A pilot is refused (it is measuring; the loop shrinks it, above).
  - `resize_margin` defaults to 1.25: the peak is sampled every `sample_interval_s`, so it is a lower bound, and
    1.25 is the margin `--like` already puts on a measured peak.
  - The change goes to `state_dir/resize/<token>.json`, not to the queue file, which the loop rewrites from the copy
    it read at the start of its cycle; every reader of the queue applies it, and the loop applies it again under
    the lock before it releases. A resize touches the queue folder, which wakes the loop. The loop ends a job
    under the same lock, so a resize either lands before the job's end (and its change is in the final record) or
    finds the job gone; resize files whose job left the queue are removed each cycle. The record gets the new size, limit and count, and `resized` (each change: when,
    held or running, from and to).
  - The resize file holds only these resizes. The loop's soft limits live in the queue file alone, and a reader
    merges the two lists without repeats, so reading the queue never adds entries (TASK-021).

### Records

`state_dir/admission.sqlite` (standard-library `sqlite3`). A submit writes a job's first row before it adds
the task to pueue; the loop writes the rest. The lock order is `queue.lock`, then the database: the loop
commits before it takes the lock.

- `jobs`: token, task, session, host, pueue id, group, submitted, released, started, ended, exit, how it ended
  (exit, killed, memory limit, host out of memory, stop-at, pilot time limit, wrapper error), size and where it
  came from (pilot, like, explicit, small), whether the peaks are final or sampled, constraints, GPU UUIDs, peaks
  (CPU, RAM basis, `memory.peak`, GPU memory, peak disk rate) and how many samples they come from, and the
  earlier job a `--like` size came from, the progress series (time, done, total, RAM; last 200 lines), the
  projected end, and what the loop counted the job at when it released it (RAM, GPU memory per card) with its
  hard RAM limit (cleared if the job is held again; the loop's per-cycle record write fills these in only where
  the record has none, so a `job resize` that lands during a cycle is never overwritten by that cycle's older copy), and each `job resize` of it (`resized`; `size` is the size it
  ended with). For a pilot, the RAM and GPU memory in the size are placeholders; what it was counted at, and
  limited to, is the free room at its release.
- `samples`: per-resource values, kept 7 days; `recent`: the loop's last samples in full.
- `holds`: id, name, card, size, start, end, and how it ended.

Peaks are kept for good. `job history [HOST ...] [--task T] [--session S] [--token X]` reads every admission
host's records over the same ssh channel as `job ls`: newest first, each with its size (for a pilot, the free
room it was counted at), peaks, how it ended and its token (for `--like`).

### Alerts

The loop appends to `state_dir/alerts/<token>.jsonl`. `host_probe` returns alerts after the client's cursor; a
new wait starts its cursor at the current end, so reattaching doesn't replay old alerts. ALERT is for things the
owner must act on: the job's group is paused; the loop's heartbeat is stale; a GPU job uses more GPU memory than
its size and no cap holds it there (no new job goes on that card until it is back under); the job's RAM trend
reaches its hard limit before its `total`; the job is oversized (see "Resizing a job"; the alert carries the size to
shrink to, from which the client writes the exact command); the job is undersized, stalled against its own RAM limit
(see "Memory pressure").

### Holds

A service that uses a GPU or much RAM outside `job` (a model server, for example) registers a hold before it
loads: `job hold <host> --gpu <index|uuid> --mem SIZE --name NAME` for GPU memory, `--ram SIZE` for RAM, or
both in one hold, naming its processes with `--while-pid PID` (the
hold ends when that process exits), `--unit NAME` or `--cgroup PATH` (a service or container), and optionally
`--ttl MIN` (it ends unless renewed with `job hold --renew <id>`). A hold on a unit or cgroup also ends once that
unit or cgroup, seen before, is gone. Under the queue lock, a hold is granted only if the card has the room:
the loop writes its snapshot under the same lock after each cycle's releases, and the grant takes from that
room the holds granted since. Before it counts, the grant ends every hold whose owner is already gone, by the
loop's own test (its process exited, its time to live ran out, or its unit or cgroup, seen before, is gone), and
adds back what the snapshot counted for those (at least their size), so a service that reloads right after its
process exits is not refused against its own dead hold. In each cycle the loop reads the holds again under the lock before it releases,
and takes out of its room any hold granted since it measured. A hold the host has no room for is refused at
once with its own exit status (206, `NO_ROOM`), apart from admission being unavailable, and the service decides
what to do. A caller that wants room kept for a later step registers a hold the same way.
Holds and jobs are first come: neither displaces the other. `gpu_headroom` keeps the parties on one card
apart, so a GPU hold on a card that has no admitted job and no other hold may use it (a model that fills the
card): no admitted job, no other hold and no other process on the card. A process the driver lists without
its memory counts as another process, and so does every card when the process list can't be read. Jobs
admitted after it still keep it. RAM holds always keep `ram_headroom` free, and are granted only by a loop
running the same `job` as the request (its heartbeat's version): just after an install, until the loop has
restarted into the new file and finished a cycle (up to two sample intervals), a RAM hold is refused as admission
unavailable (exit 205). A hold's own GPU use is its processes' use on its own card; their use
on any other card counts as outside use. A service registers its hold before it loads (one registered while
loaded is counted twice until the window passes, which only wastes room), and its cgroup must not contain
`job`'s own scopes, whose RAM would then count twice.

## Placement (client side)

`job run auto` asks every admission host for its room (a new host operation, `room`, which returns the loop's
snapshot, its age, and the room left after that cycle's releases, with the jobs held there listed). It filters hosts by the constraints and
orders them: hosts with room now, then the host that holds its `--data`, then the one with the fewest held jobs.
It submits with `fit_now` to each host with room in turn; the host checks under its queue lock, so two callers
can't both take the last room. A host that refuses (too small for the job, no record for its `--like`, a
missing `--needs-path`) is skipped. If no host takes it now, it submits normally to each host in the order until
one takes it, and the job is held there; a host whose loop is still measuring can hold a job but not start it.
The host is chosen before the submit's retries begin, and retries reuse the token, so a retry can't run the job
twice; a host that gives no reply stops the placement, since the job may have been queued there. Hosts that don't answer within the timeout, or whose snapshot is stale, are skipped and named
in the output.

`job room` prints, per host: snapshot age, busy threads, RAM room, memory pressure (and which cgroup it is highest
in, with the system-wide figure beside it), each disk's busy time, and
per GPU its name, memory room, outside use, busy time and the jobs and holds on it, plus the held queue with each
reason. `--json` gives the same for scripts.

Not built yet: rented machines appear as hosts when a deployment's tooling writes a file for each into
`~/.config/agent-pueue/hosts.d/` (same format as the hosts file), read after the hosts file.

## Protocol and rollout

- `room` replies say whether the host is an admission host (`admission`); old clients never ask.
- Protocol 5 is a superset of 4. A new client sends a submit at 5 only when it carries a size or a scope;
  other submits go at 3 (or 4 for `--normal-priority`), as before. A host that predates protocol 5 refuses a
  sized submit ("protocol mismatch"), and a host without settings refuses one too, so a size is never silently
  ignored.
- An admission host refuses protocol 3 and 4 submits with a message that starts "protocol mismatch" (so old
  clients report it as a version problem) and says to update `job` on the submitting machine. The check is in
  `host_submit` itself, so it also applies to `local`, which skips `host_main`.
- Probes stay at protocol 3; an admission host adds held reasons and alerts to the reply.
- New operations (`room`, `hold`, `admission`, `history`, `resize`) on a host that predates them fail with a usage
  error (exit 2, no JSON); `job room` shows that host as `its job predates admission`, and `job resize` says the
  host's job predates it. The resize fields in records, snapshots and alerts are additions an older client ignores,
  so `PROTOCOL` is unchanged.
- Rollout: install the new `bin/job` on every machine first. No host has a settings file yet, so nothing changes.
  Then turn admission on one host at a time: add the settings file, start the loop, check it, then the next. No
  pueued restart is needed (a restart kills running jobs). Jobs already running in other groups keep running and
  count as outside use.

## What admission does not do

- It doesn't stop a caller from bypassing it: a process started with `pueue` or a shell directly shows up as
  outside use and counts as taken.
- It doesn't authenticate callers: the session name comes from the caller's environment, and records show it.
- The loop never kills a job because of what it measured. Jobs stop in three ways besides ending: the kernel
  enforces the hard RAM limit (`ram_hard_factor` times the size); the caller asked for a stop (`--pilot` time
  limit, `--stop-at`, `job kill`); or the job's command ended and its leftover processes are cleaned up.
- It doesn't move a held job to another host. A job held for a long time while another host has room shows that
  in its held line; the caller can kill it and submit again.
- It doesn't cap GPU memory by default. Consumer GPUs have no MIG; TASK-003.05 tests MPS and HAMi-core caps.
  Jobs whose GPU memory a cap or MPS server moves to another process are measured as outside use until that is
  settled.
- It covers one Unix user's jobs. Another user's jobs on the same host are outside use.
- It doesn't rent machines. Deployments do, and register them through `hosts.d`.

## Tests

As for the rest of `job`: unit tests with a throwaway pueued in a `mktemp -d` folder and faked measurement
inputs (a fake `/proc`, NVML results and cgroup tree under the test folder), covering: fit and no fit for each
resource; outside use, including a hold and another user's process on the same card; a finished job freeing its
room at once; a paused job keeping its room; CPU sharing by measured use; fairness, including a job held for a
non-room reason; holds by pid, unit and ttl; group limits and a paused group; `fit_now` with two concurrent
submits; a stale heartbeat; an invalid settings file; a scope left behind after the task ended, and a scope of
another name left alone; `--like` refusing a lower-bound run; and protocol 3/4/5 mixes in both directions. The
remote test runs against a real host with a real scope: a job over its hard RAM limit (exit record written,
verdict says memory limit), a `systemd-run` failure (wrapper error, not the job's exit), a job using `/dev/shm`
(counted in its size), the shim's final peaks for a clean exit, and `job kill` of a job with a detached child.
