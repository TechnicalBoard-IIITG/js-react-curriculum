# 3. Feature Review Rehearsal

A bare origin stores proposed branch commits and a separate checkout inspects them. Comparing main to the proposed remote-tracking branch provides concrete evidence for a review summary.

```js run emit file="review-rehearsal.mjs"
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
  const work = join(folder, "author");
  const review = join(folder, "review");
  mkdirSync(work);
  git(folder, "init", "--bare", "-b", "main", origin);
  git(work, "init", "-b", "main");
  identity(work);
  writeFileSync(join(work, "HELP.md"), "Tap for info.\n");
  git(work, "add", "HELP.md");
  git(work, "commit", "-m", "Add help text");
  git(work, "remote", "add", "origin", origin);
  git(work, "push", "-u", "origin", "main");
  git(folder, "clone", origin, review);
  git(work, "switch", "-c", "copy/help");
  writeFileSync(join(work, "HELP.md"), "Open help for keyboard shortcuts.\n");
  git(work, "add", "HELP.md");
  git(work, "commit", "-m", "Clarify tooltip");
  git(work, "push", "-u", "origin", "copy/help");
  git(review, "fetch", "origin");
  console.log(git(review, "diff", "--name-only", "main...origin/copy/help"));
  console.log(git(review, "log", "-1", "--format=%s", "origin/copy/help"));
  console.log(git(review, "log", "-1", "--format=%s", "main"));
} finally {
  if (dirname(folder) === scratch) rmSync(folder, { recursive: true, force: true });
}
```

```output
HELP.md
Clarify tooltip
Add help text
```
