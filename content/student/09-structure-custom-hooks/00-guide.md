---
number: 09
title: Folder Structure, Custom Hooks, and Clean Code
subtitle: Give React features a clear data flow, testable contracts, and safe public configuration
track: react
time: 24 to 28 hours for the core path
edition: Student edition
goals:
  - Build a feature spanning assets, pages, components, hooks, services and utilities.
  - Extract reusable stateful logic while keeping component instances independent.
  - Use deterministic fixtures and safe public configuration.
---

# 1. Study Guide

Begin with the working schedule lab. Read the import graph from the entry to its data service and record the contract at each stop. A clean boundary should make a test or a change easier. Start with a small number of modules and move code only when the responsibility is clear.

## Learning objectives

- Build a feature spanning assets, pages, components, hooks, services and utilities.
- Extract reusable stateful logic while keeping component instances independent.
- Use deterministic fixtures and safe public configuration.

| Study activity | Suggested time | What to record |
| --- | --- | --- |
| Worked multi-file labs | 8 to 9 hours | Trace commands and results across files |
| Exercises | 5 to 6 hours | Isolate hook instances and documented contracts |
| Three core projects | 9 to 11 hours | Run fixtures before wiring views |
| Revision | 2 hours | Draw your module dependency graph |
| Extensions | 6 to 10 extra hours | Test persistence and configuration fallbacks |

Use a React project created with Vite as in Sheet 05. For each browser example replace the two listed files and keep the dev server open. If multiple modules are listed, create them at the exact paths shown.
