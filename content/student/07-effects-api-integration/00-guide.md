---
number: 07
title: React Effects and API Integration
subtitle: Synchronise external systems, manage request lifecycles, and keep asynchronous views consistent
track: react
time: 30 to 34 hours for the core path
edition: Student edition
mock-source: 04-async-apis
goals:
  - Choose between event handlers, derived values and Effects.
  - Trace dependencies, cleanup and development StrictMode.
  - Implement loading, error, empty, debounced and paged views.
---

# 1. Study Guide

Review fetch and AbortController in Sheet 04 and controlled fields in Sheet 06. Start with the external resource being synchronised, then decide which inputs change it and what setup must undo.

## Learning objectives

- Choose between event handlers, derived values and Effects.
- Trace dependencies, cleanup and development StrictMode.
- Implement loading, error, empty, debounced and paged views.

| Study activity | Suggested time | What to record |
| --- | --- | --- |
| Read and run examples | 10 to 11 hours | Collect setup and cleanup traces |
| Exercise sets | 6 to 7 hours | Predict error and cancellation cases |
| Core projects | 12 to 14 hours | Check normal, fallback and repeated input |
| Revision | 2 hours | Explain the latest-request invariant |
| Extensions | 8 to 12 extra hours | Reproduce overlapping requests and query resets |

Use a React project created with Vite as in Sheet 05. For each browser example replace the two listed files and keep the dev server open. If multiple modules are listed, create them at the exact paths shown.
