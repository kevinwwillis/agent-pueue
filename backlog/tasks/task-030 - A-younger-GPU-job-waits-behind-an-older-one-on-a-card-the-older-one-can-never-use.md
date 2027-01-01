---
id: TASK-030
title: >-
  A younger GPU job waits behind an older one on a card the older one can never
  use
status: Done
assignee: []
created_date: '2027-01-01T07:56:07Z'
updated_date: '2027-01-01T08:13:30Z'
labels: []
dependencies: []
priority: medium
ordinal: 57000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Reported 2027-01-01 2:54 AM ET by an agent user. The oldest held job needs 9.5 GB of GPU memory. The host has an 8.6 GB card and an 11.8 GB card. _lack() lists the 8.6 GB card as one the job is short on, so the fairness rule keeps younger jobs off that idle card, though the older job can never start there. The start estimate counts cards the same way.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A card whose total memory less the headroom is under what the oldest job needs is never kept for it
- [x] #2 A card that is large enough is still kept for it
- [x] #3 The start estimate counts only cards large enough
- [x] #4 A younger job that fits both a kept card and a free one starts on the free one
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Cause: _lack() skipped cards of another model but not cards too small when empty. Both now go through _usable_gpus(). The estimate was right before (the small card was in the lack and never freed); its count had to change with _lack(), and a test guards it. Limit: a card that only outside use or a hold keeps too small is still kept for the oldest job.

Blind review 1 (gemini-helium high): fix first. A younger job with no model constraint was matched by best fit to the kept large card and waited there. _fair_fit() now tries the other cards.

Released in 0.9.6 (2027-01-01 3:13 AM ET). Blind review 2: merge. 390 tests and the remote tests pass. On a real host's queue, read only, with the large card's load set under the busy limit and RAM and CPU free: 0.9.5 keeps both cards and holds the reported job, 0.9.6 keeps only the large card and starts it. A live job also ran on the small card, but the fairness rule was off at that moment (TASK-031).
<!-- SECTION:NOTES:END -->
