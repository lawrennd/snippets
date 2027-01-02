---
id: "2027-01-02_bernoulli-assumptions-list"
title: "Bernoulli's kinetic assumptions are missing from the notes"
status: "Proposed"
priority: "Medium"
created: "2027-01-02"
last_updated: "2027-01-02"
category: "bugs"
related_cips: []
owner: "Neil Lawrence"
dependencies: []
tags:
- backlog
- bug
- physics
- lamd
---

# Task: Bernoulli's kinetic assumptions are missing from the notes

## Description

`_physics/includes/bernoulli-kinetic-assumptions.md` lists four modelling assumptions in a LaTeX `enumerate`. Pandoc drops it from web pages and notebooks, so the sentence that introduces the list leads to nothing. The `iei` Week 2 page and notebook are affected.

## Acceptance Criteria

- [ ] The four assumptions appear in the lecture page and the notebook, with the wording unchanged
- [ ] The Week 2 page in `iei` is rebuilt

## Implementation Notes

Rewrite it as a markdown numbered list. Check what else includes this snippet.

## Progress Updates

### 2027-01-02

Task created.
