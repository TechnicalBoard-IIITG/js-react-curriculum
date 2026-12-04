---
number: 10
title: State Management and Application Patterns
subtitle: Model transitions with reducers and share durable state through Context
track: react
time: 24 to 28 hours for the core path
edition: Student edition
goals:
  - Choose between local state, lifted state and Context.
  - Describe, implement and check pure reducer transitions.
  - Persist a validated state slice while keeping side effects out of reducers.
---

# 1. Study Guide

Start a feature by drawing its owners, readers and allowed transitions. Use a table for actions whose names should match behavior. Local state remains appropriate for a draft field whose updates affect only one view.

## Learning objectives

- Choose between local state, lifted state and Context.
- Describe, implement and check pure reducer transitions.
- Persist a validated state slice while keeping side effects out of reducers.

| Study activity | Suggested time | What to record |
| --- | --- | --- |
| Worked labs | 8 to 9 hours | Trace each state transition and provider scope |
| Exercise sets | 5 to 6 hours | Verify unknown actions and corrupt storage |
| Core projects | 9 to 11 hours | Check actions against before-and-after snapshots |
| Revision | 2 hours | Explain ownership choices |
| Extensions | 6 to 10 extra hours | Practise persistence and reversible actions |

Use a React project created with Vite as in Sheet 05. For each browser example replace the two listed files and keep the dev server open. If multiple modules are listed, create them at the exact paths shown.
