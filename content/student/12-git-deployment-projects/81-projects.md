# 7. Mini Projects

## Mini project path

Start with the first three projects. Complete each acceptance check using local fixtures, then decide whether to attempt the two extensions.

:::: project 1. Portfolio Repository Checkpoint | Difficulty: Beginner | Core

##### Objective

Start a small repository with intentional tracked files.

##### Problem statement

A portfolio needs a first commit without generated dependencies.

##### Required features

Add a README and ignore local node_modules and dist directories.

##### Technical constraints

Use an empty practice repository and stage explicit paths. Set a local author identity if needed.

##### Expected behavior

Git tracks the readme and ignore file, with generated folders excluded.

##### Suggested milestones

Initialise, write both files, inspect status, stage, commit and check the file list.

##### Edge cases

Keep a dummy generated file in dist and confirm it is ignored.

##### Acceptance criteria

The commit is Create portfolio readme and git ls-files lists two tracked paths.

##### Stretch goals

Add a feature branch with a second documentation commit.

##### Concepts practiced

Git init, status, ignore rules and staging.
::::

:::: project 2. Feature Review Rehearsal | Difficulty: Beginner to intermediate | Core

##### Objective

Practise isolation between a proposal and the default branch.

##### Problem statement

A colleague needs a tooltip wording update reviewed before merging.

##### Required features

Push main and a feature branch to a local bare remote, then fetch from a second checkout.

##### Technical constraints

Use only throwaway local repos. Keep main unchanged until the review.

##### Expected behavior

The reviewer sees one proposed commit and one changed path.

##### Suggested milestones

Create origin, push the baseline, commit the proposal and review the diff.

##### Edge cases

Confirm the reviewer main still has the original subject after fetch.

##### Acceptance criteria

The proposed branch has Clarify tooltip and modifies HELP.md.

##### Stretch goals

Write a pull request description explaining why and how it was verified.

##### Concepts practiced

Branch, remote, fetch, compare and review.
::::

:::: project 3. Production Portfolio Card | Difficulty: Intermediate | Core

##### Objective

Build and smoke-test a standalone Vite project.

##### Problem statement

A portfolio owner needs a small page usable at a project subpath.

##### Required features

Provide a title, a visible stylesheet effect and an internal link.

##### Technical constraints

Use Vite, set a relative base for this single page and use a production preview.

##### Expected behavior

The title and assets load, and the link targets the project section.

##### Suggested milestones

Build the page, build dist, then open preview and inspect Network.

##### Edge cases

Try preview refresh and a narrow window.

##### Acceptance criteria

The heading Portfolio demo loads and the link changes the hash to #projects while CSS remains applied.

##### Stretch goals

Configure an optional GitHub Pages workflow and verify its deployed URL.

##### Concepts practiced

Vite build and preview, asset paths, release checks.
::::

:::: project 4. Release Readiness Checker | Difficulty: Intermediate to advanced | Extension

##### Objective

Write a repeatable check for a small project's release scope.

##### Problem statement

A team wants a launch gate that only considers agreed core work.

##### Required features

Calculate readiness and show a list of blockers.

##### Technical constraints

Use named fixture records and a pure check function. Test normal and failing states.

##### Expected behavior

A release is ready when all required work passes. An empty list is not a release plan.

##### Suggested milestones

Write the contract, check a passing case, add one blocker, then test no required tasks.

##### Edge cases

Include an optional task that remains unfinished.

##### Acceptance criteria

Outputs Ready for complete core work, Blocked when a core item fails, and Blocked for no required work.

##### Stretch goals

Read milestones from a JSON file after validating its schema.

##### Concepts practiced

Release criteria, pure checks and reproducible tests.
::::

:::: project 5. Independent Workshop Planner | Difficulty: Advanced | Extension

##### Objective

Deliver a small complete project with documented boundaries.

##### Problem statement

Workshop visitors need to choose sessions from a short schedule.

##### Required features

Show fixture workshops, search by title, and add or remove items from a shortlist.

##### Technical constraints

Use accessible labels, local data and a Vite build. Include a README and release checks.

##### Expected behavior

Filtering the list leaves saved choices intact until explicitly removed.

##### Suggested milestones

Sketch one user flow, build list and filter, add shortlist, test and preview.

##### Edge cases

Try a query with no results after saving a workshop.

##### Acceptance criteria

Searching Design shows Design Lab, shortlisting records it, and a no-match query preserves the saved row.

##### Stretch goals

Add versioned persistence or a shareable routed detail page.

##### Concepts practiced

Components, derived state, fixtures, accessibility and deployment.
::::
