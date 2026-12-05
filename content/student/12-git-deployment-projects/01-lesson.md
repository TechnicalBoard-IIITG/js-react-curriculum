# 2. Commits, Branches and Local History

Git tracks snapshots of files. The working tree is what you have edited. The index, also called the staging area, selects what enters the next commit. A commit records a snapshot with a message and a link to its history. A branch is a movable name for a commit. Working on a feature branch lets you build a small reviewable change.

## Syntax and worked example

In a new folder you can type the same core commands yourself. The tested script below uses a private temporary repository and removes only the directory it created when it finishes.

```bash
git init -b main
git status --short
git add README.md
git diff --cached --name-only
git commit -m "Add lab overview"
git switch -c feature/usage
git branch --show-current
git log -1 --format=%s
```

Create and edit README.md between these commands as shown in the script. Configure your local author identity if Git asks.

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
  git(folder, "init", "-b", "main");
  identity(folder);
  writeFileSync(join(folder, "README.md"), "# Lab\n");
  console.log("Untracked:", git(folder, "status", "--short"));
  git(folder, "add", "README.md");
  console.log("Staged:", git(folder, "diff", "--cached", "--name-only"));
  git(folder, "commit", "-m", "Add lab overview");
  git(folder, "switch", "-c", "feature/usage");
  writeFileSync(join(folder, "README.md"), "# Lab\n\nRun npm install.\n");
  git(folder, "add", "README.md");
  git(folder, "commit", "-m", "Document setup");
  console.log("On branch:", git(folder, "branch", "--show-current"));
  console.log("Latest:", git(folder, "log", "-1", "--format=%s"));
  console.log("Clean:", git(folder, "status", "--porcelain") === "");
} finally {
  if (dirname(folder) === scratch) rmSync(folder, { recursive: true, force: true });
}
```

```output
Untracked: ?? README.md
Staged: README.md
On branch: feature/usage
Latest: Document setup
Clean: true
```

## Walk through the example

- The imports give Node a way to run Git without a shell, create a temporary folder and write the fixture. The git wrapper passes an explicit argument array, reads standard output and trims it.
- The temporary repo is initialised with main as its first branch. The identity helper sets a sample author only in that repository. The script writes a README, shows untracked status, stages it and prints the staged filename.
- The first commit stores the README snapshot. The feature branch starts at that commit. A second edit is staged and committed on the branch. Status and log prove the current checkout and its clean state.
- The finally block cleans up only the temporary directory the script created.

## Function deep dives

- `git init -b main` creates repository metadata and chooses the first branch name. `git status --short` prints condensed status rows such as ?? for untracked files.
- `git add path` copies the current content of the named path into staging. Edit after adding and the staging area still holds the previous selected content until you add again. `git diff --cached` compares the staged snapshot with the parent commit.
- `git commit -m message` records staged content and advances the current branch. `git switch -c branch` creates and checks out a branch at the current commit. `git log` reads history from the selected revision.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Write README | Before staging | ?? README.md |
| Stage README | git add README.md | README.md is staged |
| Create feature branch and commit | feature/usage | Latest: Document setup |
| Check state | No edits after commit | Clean: true |

## Common mistakes in local Git workflow

```bash bad
git commit -m "work"
git add .
git switch -c main
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Commit without staging the intended files | You may have an empty stage or commit older content. | Run status and inspect the staged diff before committing. |
| Stage every file before reading status | Unrelated build files can enter the change. | Use git add with explicit paths and ignore generated files unless the project tracks them. |
| Create a branch with a name that already exists | Git rejects the new branch. | Check git branch. Switch to the existing branch or choose a new feature name. |
