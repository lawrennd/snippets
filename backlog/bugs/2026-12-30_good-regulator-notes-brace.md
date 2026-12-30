---
id: "2026-12-30_good-regulator-notes-brace"
title: "Close the notes block in the Good Regulator overview"
status: "Completed"
priority: "High"
created: "2026-12-30"
last_updated: "2026-12-30"
category: "bugs"
related_cips: []
owner: "Neil Lawrence"
dependencies: []
tags:
- backlog
- information
- lamd
---

# Task: Close the notes block in the Good Regulator overview

## Description

In `_information/includes/good-regulator-overview.md`, the `\notes{` block on the
law of requisite variety has no closing brace. The macro is not expanded, so the
paragraph appears in every output with a stray `{` in front of it, including on
the slides, where notes should not appear.

The snippet is included by the Week 6 and Week 7 lectures of the `iei` course.

## Acceptance Criteria

- [x] The `\notes{` block is closed and braces balance across the file
- [x] The paragraph appears in the lecture notes without a stray `{`
- [x] The paragraph does not appear on the slides
- [x] The Week 6 and Week 7 pages in `iei` are rebuilt

## Implementation Notes

Add the missing `}` after "if $M=N$." No change to the wording.

## Progress Updates

### 2026-12-30

Task created. Brace added, and the Week 6 and Week 7 pages rebuilt and checked.

### 2026-12-30 (Completed)

Merged in lawrennd/snippets#111. The rebuilt Week 6 and Week 7 pages were published with mlatcl/iei#63.
