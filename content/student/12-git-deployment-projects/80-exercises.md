# 6. Exercises

## Exercises and how to check them

Write down a prediction before opening the browser or terminal. Use the same fixture after every edit so you can connect an observed change to one decision.

## Set A. Comprehension

1. Explain working tree, staging, commit, and branch. **Accept when** you can describe which edit will be included when a tracked file changes after git add. **Hint:** name the snapshot that git commit reads.

2. Explain what fetch versus push changes. **Accept when** you distinguish a remote-tracking ref, the local branch, and a branch on origin. **Hint:** draw arrows for each command.

## Set B. Output prediction

1. Write First into README, stage it, then write Second before committing. Predict git show HEAD:README.md and git status. **Accept when** you distinguish the committed text from the remaining edit. **Hint:** stage content is captured when git add runs.

## Set C. Implementation

1. Practise a repo with separate baseline and documentation commits. **Accept when** two commit subjects appear in order and no changes remain afterward. **Hint:** choose explicit paths and check status before and after.

## Set D. Debugging

1. A Vite page works locally but its script URL returns 404 under /workshop-demo/. Diagnose and fix the base. **Accept when** the built HTML points to assets under the expected location and the preview loads. **Hint:** look at the request path and the publication path.

## Set E. Challenges

1. Draft a pull request description and a minimal release gate for a local demo app. **Accept when** the PR names the user impact, where to verify it, any known limits, and one testable production check. **Hint:** think about a reviewer starting from a clean clone.
