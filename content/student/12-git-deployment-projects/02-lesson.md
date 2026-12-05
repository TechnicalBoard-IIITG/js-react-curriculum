# 3. Remotes, Review and Collaboration

A remote is a named Git repository. Fetch updates remote-tracking refs and lets you examine someone else's work before integration. Push sends commits and asks the remote to update a branch. A pull request is a review discussion around a proposed change from a head branch to a base branch. Git itself does not create the web conversation when a branch is pushed.

## Syntax and worked example



```js run file="example.mjs"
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
  const origin = join(folder, "origin.git");
  const writer = join(folder, "writer");
  const reader = join(folder, "reader");
  mkdirSync(writer);
  git(folder, "init", "--bare", "-b", "main", origin);
  git(writer, "init", "-b", "main");
  identity(writer);
  writeFileSync(join(writer, "README.md"), "# Lab\n");
  git(writer, "add", "README.md");
  git(writer, "commit", "-m", "Initial guide");
  git(writer, "remote", "add", "origin", origin);
  git(writer, "push", "-u", "origin", "main");
  git(folder, "clone", origin, reader);
  git(writer, "switch", "-c", "docs/setup");
  writeFileSync(join(writer, "SETUP.md"), "Run npm install.\n");
  git(writer, "add", "SETUP.md");
  git(writer, "commit", "-m", "Add setup notes");
  git(writer, "push", "-u", "origin", "docs/setup");
  git(reader, "fetch", "origin");
  console.log("Proposed subject:",
    git(reader, "log", "-1", "--format=%s", "origin/docs/setup"));
  console.log("Default subject:", git(reader, "log", "-1", "--format=%s"));
  git(reader, "merge", "--ff-only", "origin/docs/setup");
  console.log("After local review:", git(reader, "log", "-1", "--format=%s"));
} finally {
  if (dirname(folder) === scratch) rmSync(folder, { recursive: true, force: true });
}
```

```output
Proposed subject: Add setup notes
Default subject: Initial guide
After local review: Add setup notes
```

## Walk through the example

- The local bare repo plays the role of a shared remote. A writer repository records main and pushes it; the reader clone sees that branch.
- The writer creates docs/setup and pushes only that feature. The reader fetches it and compares the proposed commit's subject with the current main subject.
- The demonstration integrates the feature with a fast-forward merge in the reader. A hosted pull request would add a review and integration step on the hosting service before other contributors fetch it.

## Function deep dives

- `git remote add origin location` records a remote name and destination. `git push -u origin branch` attempts to update the remote branch and records an upstream when successful.
- `git fetch origin` obtains objects and updates remote-tracking references such as origin/docs/setup. It leaves the current working tree alone.
- `git merge --ff-only revision` advances the current branch when it can reach that revision without a merge commit. If both sides diverged, it refuses. Review and resolve the divergence deliberately.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Push main | writer -> bare origin | Initial guide |
| Push docs/setup | Feature changes remotely | Add setup notes |
| Fetch in reader | Does not move local main | Proposed Add setup notes, default Initial guide |
| Fast-forward locally | Apply reviewed branch | Add setup notes |

## Common mistakes in remote collaboration

```bash bad
git push origin main
git merge docs/setup
git pull origin main
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Push the default branch when the reviewed change belongs on a feature branch | Review policy or branch protection may reject it. | Check git branch and push the intended feature for a pull request. |
| Merge an unfetched or incorrect branch name | Git may report it is not something it can merge or select an old local branch. | Fetch, inspect the remote-tracking name and compare the diff. |
| Pull while the worktree has overlapping edits | Integration can fail or introduce conflicts that are harder to diagnose. | Check status and commit or set aside your work intentionally before integration. |
