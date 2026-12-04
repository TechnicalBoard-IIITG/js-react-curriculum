---
number: 08
title: React Router and Multi-page Applications
subtitle: Build shareable URLs, page layouts and navigation with React Router 7
track: react
time: 24 to 28 hours for the core path
edition: Student edition
goals:
  - Connect path patterns to views using React Router 7.
  - Compose nested layouts and recover from missing records.
  - Store a shareable filter in the URL and verify history and reload.
---

# 1. Study Guide

Sheet 05 introduced composition and Sheet 07 taught view states. Here the current URL is a reliable input. Start by drawing three URLs and the views they should show. Every example uses React Router 7.18.7 in declarative mode, with imports from react-router.

## Learning objectives

- Connect path patterns to views using React Router 7.
- Compose nested layouts and recover from missing records.
- Store a shareable filter in the URL and verify history and reload.

| Study activity | Suggested time | What to record |
| --- | --- | --- |
| Worked route labs | 8 to 9 hours | Draw the branch matched by each URL |
| Exercise sets | 5 to 6 hours | Check direct links, missing IDs and refresh |
| Core projects | 9 to 11 hours | Verify links and shared layouts |
| Review | 2 hours | Explain URL vs component state |
| Extensions | 6 to 10 extra hours | Test shareable queries and action-driven navigation |

Create a Vite React project as in Sheet 05, then run `npm install react-router@7.18.7` in that project. Start the dev server with `npm run dev`. BrowserRouter assumes an HTML fallback for app paths. Configure and verify this separately when deploying.
