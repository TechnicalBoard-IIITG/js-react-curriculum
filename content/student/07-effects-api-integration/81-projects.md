# 6. Mini Projects

## Mini project path

Start with the first three projects. Complete each acceptance check using local fixtures, then decide whether to attempt the two extensions.

:::: project 1. Document Title Switcher | Difficulty: Beginner | Core

##### Objective

Synchronise and restore an external browser property.

##### Problem statement

A workshop preview should advertise its current topic in the browser tab.

##### Required features

Provide two topic choices and a Hide preview control.

##### Technical constraints

Use an Effect with topic dependency and restore the old title in cleanup.

##### Expected behavior

The visible preview sets the title. Hiding restores the page title.

##### Suggested milestones

Mount the preview, prefer distinct titles, then hide and verify cleanup.

##### Edge cases

Switch topics twice and toggle the preview off.

##### Acceptance criteria

Choose Testing and see Preview: Testing. Hiding returns Document Title Switcher.

##### Stretch goals

Persist the topic choice for a future session.

##### Concepts practiced

Effect setup, cleanup and dependencies.
::::

:::: project 2. Campus Feed Reader | Difficulty: Beginner to intermediate | Core

##### Objective

Represent a request as loading, loaded, or failed.

##### Problem statement

A campus reader displays a small notice feed.

##### Required features

Provide a feed view, an explicit error fixture and offline data.

##### Technical constraints

Check HTTP status, abort on cleanup and serve JSON locally.

##### Expected behavior

The normal feed lists two titles. A fixture failure shows HTTP 404. Offline shows one fallback.

##### Suggested milestones

Create the JSON fixture and view, then test loading, failure and fallback.

##### Edge cases

Try switching quickly between feed and fallback.

##### Acceptance criteria

Normal shows Robotics and Film night. The error message is visible. Offline lists Offline notices.

##### Stretch goals

Add a retry action with a counter to re-run the request.

##### Concepts practiced

Fetch, JSON, cancellation and view states.
::::

:::: project 3. Debounced Campus Directory | Difficulty: Intermediate | Core

##### Objective

Delay a search filter until input is quiet.

##### Problem statement

Students need to find campus contacts from local data.

##### Required features

Provide an immediately responsive input, a debounced filter, and an empty message.

##### Technical constraints

Use a pure local result filter and cancel timers on dependency change.

##### Expected behavior

Case-insensitive queries narrow the ordered list after 150 ms.

##### Suggested milestones

Write fixtures, connect the field, debounce and add no-results text.

##### Edge cases

Type different queries in quick succession and clear the field.

##### Acceptance criteria

Library finds Library help, xyz shows No matches, and clearing restores both records.

##### Stretch goals

Add an explicit group filter that applies immediately.

##### Concepts practiced

Controlled input, timer cleanup, case normalisation.
::::

:::: project 4. Latest Request Wins | Difficulty: Intermediate to advanced | Extension

##### Objective

Prevent stale updates even with an uncancellable transport.

##### Problem statement

A preview loads cards with different response speeds.

##### Required features

Add Slow and Fast selection buttons and a message for the selected result.

##### Technical constraints

Use fake local timers of 350 and 10 milliseconds and guard effect cleanup.

##### Expected behavior

Fast selection wins even when the older slow response finishes later.

##### Suggested milestones

Write a fake loader, expose two controls and then guard stale results.

##### Edge cases

Travel from Slow to Fast before the slower request resolves.

##### Acceptance criteria

Click Slow then Fast, wait past both deadlines, and see Fast result.

##### Stretch goals

Show an explicit pending label while the most recent request is running.

##### Concepts practiced

Race conditions, closure flags and cleanup.
::::

:::: project 5. Paginated Workshops | Difficulty: Advanced | Extension

##### Objective

Coordinate list filters and pagination.

##### Problem statement

A campus portal needs to show workshops in small batches.

##### Required features

Render topic selection, Previous and Next controls and two rows per page.

##### Technical constraints

Keep data local. Compute the offset from the page index and reset the index when category changes.

##### Expected behavior

Narrowing category from page 2 shows its first page. Empty category shows No workshops.

##### Suggested milestones

Build fixture filtering, slice the rows, guard both buttons, and reset when switching categories.

##### Edge cases

Try an empty category and a result on the last page.

##### Acceptance criteria

All page 2 shows API clinic. Choosing UI shows page 1 with JSX studio and CSS lab.

##### Stretch goals

Retain the topic and page in URL query parameters.

##### Concepts practiced

Immutable view objects, offset, filter, slice and fallbacks.
::::
