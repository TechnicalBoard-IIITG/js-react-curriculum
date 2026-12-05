# 8. Revision

## Summary

Commit deliberate snapshots and use branches to present reviewable work. A remote stores shared refs, while the GitHub review process supplies context and checks. Build production assets with the correct base, verify them with a fixture and publish documentation that allows another learner to repeat the process.

## Syntax reference

| Intent | Syntax |
| --- | --- |
| Inspect edited paths | `git status --short` |
| Inspect staged changes | `git diff --cached` |
| Create a branch | `git switch -c feature/setup` |
| Push a feature | `git push -u origin feature/setup` |
| Install committed versions | `npm ci` |
| Build and preview | `npm run build` and `npm run preview` |

## Glossary

- **Index.** Git's selected content for the next commit.
- **Branch.** A movable name for a Git commit.
- **Upstream.** The associated remote-tracking reference for a branch.
- **Production build.** The static output intended for the host.
- **Smoke check.** A short verification of core behavior in a release.

## Mistakes checklist

- Read the staged diff before committing.
- Push the intended feature branch and identify the base of the review.
- Verify generated asset paths at the real publication location.
- Keep credentials on the server and out of history.
- Include installation and verification steps in the project README.

## Self-assessment

1. What happens to an edit made after git add?
2. What would you inspect if a page loads CSS locally and fails on a project site?
3. Which feature would you remove from your first release to get to a useful scope faster?

## Completion checklist

- [ ] I ran each worked example and can explain its trace.
- [ ] I completed Sets A to E and recorded how I checked each exercise.
- [ ] My three core projects meet their listed acceptance criteria.
- [ ] I reproduced and repaired at least three mistakes from this sheet.

## Official documentation

- [Git tutorial](https://git-scm.com/docs/gittutorial)
- [Git push](https://git-scm.com/docs/git-push)
- [GitHub pull requests](https://docs.github.com/en/pull-requests/reference/pull-requests)
- [GitHub Pages custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [Vite static deployment guide](https://vite.dev/guide/static-deploy.html)
- [npm ci](https://docs.npmjs.com/cli/commands/npm-ci)
