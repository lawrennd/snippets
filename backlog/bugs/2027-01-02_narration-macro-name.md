---
id: "2027-01-02_narration-macro-name"
title: "Mistyped narration macro in entropy-configuration-mapping"
status: "Proposed"
priority: "Low"
created: "2027-01-02"
last_updated: "2027-01-02"
category: "bugs"
related_cips: []
owner: "Neil Lawrence"
dependencies: []
tags:
- backlog
- bug
- information-game
- lamd
---

# Task: Mistyped narration macro in entropy-configuration-mapping

## Description

`_information-game/includes/entropy-configuration-mapping.md` has `\natrration` where it should have `\narration`. LaMD does not know the macro, so it is not treated as narration.

## Acceptance Criteria

- [ ] The snippet uses `\narration`

## Implementation Notes

Correct the spelling. Check that the text reads properly as narration.

## Progress Updates

### 2027-01-02

Task created.
