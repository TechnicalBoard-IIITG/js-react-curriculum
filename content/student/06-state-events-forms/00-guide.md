---
number: 06
title: React State, Events, and Forms
subtitle: Track changing data, handle user input, and coordinate components
track: react
time: 28 to 32 hours for the core path
edition: Student edition
goals:
  - Explain render snapshots, queued updates and development StrictMode.
  - Build controlled inputs and handle form submission.
  - Update nested arrays and objects immutably and lift shared state.
---

# 1. Study Guide

Sheet 05 rendered a view for fixed data. This sheet makes that view change as people use it. Before editing a handler, decide which component owns the data and write down the expected snapshots after two interactions.

## Learning objectives

- Explain render snapshots, queued updates and development StrictMode.
- Build controlled inputs and handle form submission.
- Update nested arrays and objects immutably and lift shared state.

| Study activity | Suggested time | What to record |
| --- | --- | --- |
| Reading and worked examples | 9 to 10 hours | Trace two clicks or form submissions by hand |
| Exercises and fixes | 6 to 7 hours | Check one normal case and one boundary per exercise |
| Three core projects | 11 to 13 hours | Verify keyboard interaction and state updates |
| Revision | 2 hours | Explain how to derive data from state |
| Two extension projects | 8 to 12 extra hours | Try each independent fixture |

Use a React project created with Vite as in Sheet 05. For each browser example replace the two listed files and keep the dev server open. If multiple modules are listed, create them at the exact paths shown.
