---
number: 12
title: Answer Key for Git, Deployment, and Independent Projects
subtitle: Exercise solutions and runnable reference implementations
track: instructor
kind: instructor
label: INSTRUCTOR ANSWER KEY - SHEET 12
time: Do not distribute to students
edition: Instructor edition
goals:
  - Check exercise reasoning against verified examples
  - Run each reference implementation against fixed inputs
---

# 1. Exercise Solutions

Grade against the observed outcomes and the student's explanation. The code and browser outputs printed here are checked by the build validator.

## Set A. Comprehension

The working tree contains current files. Staging chooses content for the next snapshot. Commit records it and the current branch advances. An edit made after adding is still in the working tree. Fetch updates remote-tracking refs locally. Push attempts to advance a branch on a remote.

## Set B. Output prediction

HEAD contains # First. Git status shows an unstaged modification until # Second is explicitly staged. The executed listing checks both snapshots.

## Set C. Implementation

Stage README after writing the baseline, commit, edit and stage it again, then commit the documentation change. The staged diff and a clean final status make the outcome reviewable.

## Set D. Debugging

Set Vite base to /workshop-demo/ for the project subpath or a relative base for an appropriate single-page site. Build again and inspect generated asset URLs. Check direct routes separately if a client router is enabled.

## Set E. Challenges

Example PR: Add the workshop shortlist so visitors can keep selected sessions visible while searching. Verify by installing dependencies, building, opening preview and adding Design Lab before searching for none. The shortlist resets on reload. Gate release on a passing build, successful keyboard use and the fixed fixture behavior.

## Executed staging example

```js run file="staged-check.mjs"
import { execFileSync } from "node:child_process";
import { mkdtempSync, rmSync, writeFileSync, mkdirSync } from "node:fs";
import { tmpdir } from "node:os";
import { dirname, join } from "node:path";

const scratch = tmpdir();
const folder = mkdtempSync(join(scratch, "curriculum-git-"));
const git = (cwd, ...args) => execFileSync("git", args, {
  cwd, encoding: "utf8", stdio: ["ignore", "pipe", "pipe"],
}).trim();
function identity(cwd) {
  git(cwd, "config", "user.name", "Course Student");
  git(cwd, "config", "user.email", "course@example.com");
  git(cwd, "config", "commit.gpgsign", "false");
}
try {
  git(folder, "init", "-b", "main");
  identity(folder);
  writeFileSync(join(folder, "README.md"), "# First\n");
  git(folder, "add", "README.md");
  writeFileSync(join(folder, "README.md"), "# Second\n");
  git(folder, "commit", "-m", "Add initial title");
  console.log("Committed:", git(folder, "show", "HEAD:README.md"));
  console.log("Still edited:", git(folder, "status", "--porcelain"));
  git(folder, "add", "README.md");
  git(folder, "commit", "-m", "Update title");
  console.log("New snapshot:", git(folder, "show", "HEAD:README.md"));
} finally {
  if (dirname(folder) === scratch) rmSync(folder, { recursive: true, force: true });
}
```

```output
Committed: # First
Still edited: M README.md
New snapshot: # Second
```
