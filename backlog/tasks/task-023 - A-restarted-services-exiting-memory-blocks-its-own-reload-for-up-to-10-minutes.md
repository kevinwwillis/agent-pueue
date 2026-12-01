---
id: TASK-023
title: >-
  A restarted service's exiting memory blocks its own reload for up to 10
  minutes
status: To Do
assignee: []
created_date: '2026-12-01T18:35:00Z'
labels: []
dependencies: []
ordinal: 48000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
2026-12-01 1:29 PM ET on sttp1: sttp1-strata (a 78 GB RAM hold) was restarted while idle. The hold ended at once, but one sample taken while the old process was still freeing its memory counted that memory as outside use; compute_room takes the lowest free_no_jobs over outside_window_s (600 s), so the reload's 'job hold' was refused (62.1 GB free, 78 needed) although 113 GB was available. Found from MIO TASK-833.02. docs/usage.md says a service that reloads right away is not refused against its own old hold.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A service restarted while idle gets its hold back at once
<!-- AC:END -->
