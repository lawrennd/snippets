---
id: "2026-12-30_emphasis-dropped-words"
title: "Use Markdown emphasis where \\emph{} drops words"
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

# Task: Use Markdown emphasis where \emph{} drops words

## Description

The HTML build drops `\emph{...}` together with the words inside it. Two snippets lose words this way:

- `_information/includes/entropy-review.md`: "a *thermodynamic* system of *n* degrees of freedom" and "the *physical* system", in a quotation from Jaynes.
- `_information-game/includes/entropy-configuration-mapping.md`: "*which* configuration" and "only *how high* the system sits on the ladder".

## Acceptance Criteria

- [x] Both snippets use Markdown emphasis, with the wording unchanged
- [x] The missing words appear in the lecture notes
- [x] The Week 2 and Week 8 pages in `iei` are rebuilt

## Implementation Notes

Replace `\emph{word}` with `*word*`, as the rest of each file does.

## Progress Updates

### 2026-12-30

Task created. Both snippets changed and checked in test builds of the `iei` Week 2 and Week 8 lectures.

### 2026-12-30 (Completed)

Merged in lawrennd/snippets#113. The Week 2 and Week 8 pages are rebuilt in mlatcl/iei#65.
