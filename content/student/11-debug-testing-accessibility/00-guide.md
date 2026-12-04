---
number: 11
title: Debugging, Testing, and Accessibility
subtitle: Diagnose reproducible bugs, test user behavior, and verify keyboard interaction
track: craft
time: 24 to 28 hours for the core path
edition: Student edition
goals:
  - Use DevTools observations and a repeatable reproduction to fix bugs.
  - Run meaningful tests in Vitest and React Testing Library.
  - Verify accessible names, feedback and keyboard interaction in Chromium.
---

# 1. Study Guide

Review the debugging sequence in Sheet 01 and the form examples in Sheet 06. For each predicted failure write one line saying how you will observe it. A jsdom test checks DOM behavior in a simulated browser environment. Use real browser testing for keyboard focus and layout. A screen reader and accessibility audit are additional checks for a production release.

## Learning objectives

- Use DevTools observations and a repeatable reproduction to fix bugs.
- Run meaningful tests in Vitest and React Testing Library.
- Verify accessible names, feedback and keyboard interaction in Chromium.

| Study activity | Suggested time | What to record |
| --- | --- | --- |
| Worked labs | 8 to 9 hours | Capture inputs, observations and outcomes |
| Exercises | 5 to 6 hours | Make one failing assertion and repair it |
| Core projects | 9 to 11 hours | Verify through the actual intended controls |
| Revision | 2 hours | Choose checks for a new bug |
| Extensions | 6 to 10 extra hours | Add async tests and an error recovery audit |

Use a React project created with Vite as in Sheet 05. For each browser example replace the two listed files and keep the dev server open. If multiple modules are listed, create them at the exact paths shown.
