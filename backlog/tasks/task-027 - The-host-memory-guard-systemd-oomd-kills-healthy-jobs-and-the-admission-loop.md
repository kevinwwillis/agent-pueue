---
id: TASK-027
title: The host memory guard (systemd-oomd) kills healthy jobs and the admission loop
status: Done
assignee: []
created_date: '2026-12-28T13:54:06Z'
updated_date: '2026-12-28T20:53:11Z'
labels: []
dependencies: []
priority: high
ordinal: 54000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
2026-12-28 8:05:32 AM ET: systemd-oomd killed the admission loop, and two healthy jobs ended with exit 137 in the same second. The account's memory pressure was 61.59%, over the distribution default of 50% for 20 s on user@.service. Both jobs were far under their RAM limits. On 2026-12-25 4:06 PM ET the same rule killed the user manager's init.scope, which ended everything under the account, pueued included. Marking only jobs and the loop as omitted would move the kill to another unit of the account, so the fix is the host setting ManagedOOMMemoryPressure=auto for that account (asked in AQUA).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 On every admission host systemd-oomd no longer watches the account that runs the jobs, and running jobs were not disturbed
- [x] #2 The docs name this host setting and how to check it
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-28 2:08 PM ET: handed to the owner of the hosts, who decides the fix and applies it. No host change was made from here. This task waits for their answer; what stays here is any change job itself needs.

2026-12-28 2:12 PM ET: the host owner accepted, diagnosed both kills and is asking for the decision. Waiting for their result.

2026-12-28 3:53 PM ET: approved and applied by the host owner on both hosts. Checked read-only: the account is no longer listed in oomctl, the setting is auto, the loop and pueued are active, no kills since. docs/admission.md names the setting and the check.
<!-- SECTION:NOTES:END -->
