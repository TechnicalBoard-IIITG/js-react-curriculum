# 2. Portfolio Repository Checkpoint

The script creates a directory it owns, keeps generated files ignored, and stages two deliberate paths. Stable status and commit subjects let you compare the result with a manual run.

```js run emit file="portfolio-repo.mjs"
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
  writeFileSync(join(folder, ".gitignore"), "node_modules/\ndist/\n");
  writeFileSync(join(folder, "README.md"), "# Portfolio\n\nMy demo app.\n");
  mkdirSync(join(folder, "dist"));
  writeFileSync(join(folder, "dist", "sample.txt"), "generated\n");
  git(folder, "add", ".gitignore", "README.md");
  git(folder, "commit", "-m", "Create portfolio readme");
  console.log(git(folder, "ls-files"));
  console.log(git(folder, "log", "-1", "--format=%s"));
  console.log("Clean:", git(folder, "status", "--porcelain") === "");
} finally {
  if (dirname(folder) === scratch) rmSync(folder, { recursive: true, force: true });
}
```

```output
.gitignore
README.md
Create portfolio readme
Clean: true
```
