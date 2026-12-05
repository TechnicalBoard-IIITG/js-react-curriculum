# Production checklist

Legend: [x] done and validated, [ ] to do.

## Infrastructure
- [x] Build checked on Windows with Node 24, esbuild, Playwright and Chromium (Microsoft Edge channel), using the original Liberation and DejaVu fonts
- [x] Design system (fonts, palette per track, code theme, callouts, tables, diagrams)
- [x] Parser, builder, TOC, bookmarks, running header and footer
- [x] Code validator (syntax + execution + output comparison + structure)
- [x] Browser-page validator: `html page` blocks run in headless Chromium with scripted steps (click, fill, press, check, select, reload, print, eval); console output compared with the output block
- [x] PDF layout validator
- [x] Line-reference checker (validation/check_line_refs.py): flags prose 'Line N' references that point at blank lines or at code that does not match the sentence
- [x] Reference-implementation emitter, ZIP packaging, README
- [x] Curriculum index PDF

## Sheets (student / answer key)
- [x] 01 JavaScript Core Fundamentals / [x] key + reference implementations
- [x] 02 Arrays, Objects, and Modern JavaScript / [x] key and five runnable reference modules
- [x] 03 DOM, Events, and Browser Storage / [x] key (every example page run in headless Chromium; reference apps emitted as runnable folders)
- [x] 04 Asynchronous JavaScript and APIs / [x] key (all fetch examples run against the sheet's own mock-server.mjs; reference projects emitted as runnable folders with the shared toolkit)
- [x] 05 React Fundamentals and Components / [x] key and five reference applications
- [x] 06 React State, Events, and Forms / [x] key and five reference applications
- [x] 07 React Effects and API Integration / [x] key and five reference applications
- [x] 08 React Router and Multi-page Applications / [x] key and five reference applications
- [x] 09 Folder Structure, Custom Hooks, and Clean Code (includes the worked multi-file clean-architecture example) / [x] key and five reference applications
- [x] 10 State Management and Application Patterns / [x] key and five reference applications
- [x] 11 Debugging, Testing, and Accessibility / [x] key and five reference applications
- [x] 12 Git, Deployment, and Independent Projects / [x] key and five runnable references

## Per-sheet definition of done
1. Front matter, study guide with workload table, learning objectives
2. Every topic: concept, syntax, worked examples, deep dives, traces, at least three mistakes
3. Exercise sets A to E with acceptance criteria and hints, no solutions
4. Five projects (three core, two extension), all ten fields each
5. Revision section with docs links (official URLs only)
6. `check_code.py` passes; `check_pdfs.py` passes; pages inspected visually
7. Matching instructor key with executed outputs

## Tooling

- Sheet 05 examples use React 19.2.5. The standalone reference projects use Vite 8.
- Sheet 08 uses React Router 7.18.7. Navigation and deep-link reloads are browser-checked.
- Sheet 11 tests use Vitest 5.1.2 and React Testing Library 16.3.3, with browser checks for keyboard interaction.
- Sheet 12 exercises run against temporary Git repositories. A local browser check verifies the Vite build under a subpath; the sample hosted workflow is supplied for learner repositories.
