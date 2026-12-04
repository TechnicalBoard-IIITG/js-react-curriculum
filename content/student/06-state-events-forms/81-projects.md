# 6. Mini Projects

## Mini project path

Start with the first three projects. Complete each acceptance check using local fixtures, then decide whether to attempt the two extensions.

:::: project 1. Guest Counter | Difficulty: Beginner | Core

##### Objective

Practise event handlers and functional updates.

##### Problem statement

A workshop host needs a simple in-room guest count.

##### Required features

Provide Add, Remove and Add pair controls and display the count in an output element.

##### Technical constraints

Use one numeric state value and keep the floor at zero.

##### Expected behavior

Adding a pair increases the count by two. Remove is disabled at zero.

##### Suggested milestones

Mount the counter, wire one handler, then add the pair command and boundary rule.

##### Edge cases

Try removing at zero and adding a pair after a single add.

##### Acceptance criteria

At startup the count is 0. Add then Add pair shows 3. Three removals return to 0.

##### Stretch goals

Show a notice when a fixture-defined capacity is met.

##### Concepts practiced

useState, updater functions, disabled buttons.
::::

:::: project 2. Character Note | Difficulty: Beginner to intermediate | Core

##### Objective

Build a controlled textarea with derived validation.

##### Problem statement

A campus notice needs a short note before it can be published.

##### Required features

Show a character count and allow nonblank notes up to 40 characters.

##### Technical constraints

Keep the raw draft in state. Use a form and report submit errors beside it.

##### Expected behavior

Typing updates the count. Invalid submit shows feedback. Valid submit announces the trimmed note.

##### Suggested milestones

Wire the field, derive its length, add form handling, then check feedback.

##### Edge cases

Try whitespace only and a draft of 41 characters.

##### Acceptance criteria

The empty form reports Invalid note. Typing Hello shows 5 / 40. Enter or Save records Saved: Hello.

##### Stretch goals

Add a live preview with preserved line breaks.

##### Concepts practiced

Controlled text, submit events and validation.
::::

:::: project 3. Reading Queue | Difficulty: Intermediate | Core

##### Objective

Add and remove records immutably.

##### Problem statement

A reading group wants a short in-memory list for the current meeting.

##### Required features

Add a title with a form, render the list and remove individually.

##### Technical constraints

Use stable IDs, a controlled draft and pure array updates.

##### Expected behavior

An empty draft adds nothing. Repeated titles are allowed. Removing only affects the chosen row.

##### Suggested milestones

Implement the form, append records with IDs, then add remove and empty branches.

##### Edge cases

Try duplicate titles and delete the last row.

##### Acceptance criteria

Add Notes twice and get two rows. Delete the first and see one Notes. Delete the last and see Queue is empty.

##### Stretch goals

Add a done checkbox without changing each record's identity.

##### Concepts practiced

Refs for counters, array updates, list keys.
::::

:::: project 4. Room Finder | Difficulty: Intermediate to advanced | Extension

##### Objective

Lift two filter inputs into a shared parent.

##### Problem statement

Students want to scan a local list of study rooms.

##### Required features

Provide a search field, a free-only checkbox and a matching room count.

##### Technical constraints

Store the filters and derive the results from a fixed array. Use semantic labels.

##### Expected behavior

Search ignores case and boundary whitespace. Free-only narrows the current results.

##### Suggested milestones

Build fixtures, wire each control separately, then combine filters and add an empty message.

##### Edge cases

Try a blank query, uppercase text and a search with no matches.

##### Acceptance criteria

With QUIET as query two rooms match. Free only leaves Quiet 2. Adding the query Lab yields no rooms.

##### Stretch goals

Add an explicit sort preference as a third filter control.

##### Concepts practiced

Lifting state, controlled checkboxes, derived results.
::::

:::: project 5. Workshop Survey Builder | Difficulty: Advanced | Extension

##### Objective

Coordinate nested controlled fields, validation and reset.

##### Problem statement

A facilitator wants a small intake survey and preview.

##### Required features

Collect a name and attendance choice, show errors and a submitted summary, and provide Reset.

##### Technical constraints

Use labeled controls, immutable nested updates and a form. Keep submitted data as a separate snapshot.

##### Expected behavior

Valid submit shows the chosen attendance. Edits after submit leave that snapshot intact until another valid submit. Reset clears both.

##### Suggested milestones

Build the draft, connect controls, add validation, submit snapshots, and test reset.

##### Edge cases

Try blank input and editing after a valid submit.

##### Acceptance criteria

Submit an empty name and see Enter a name. Submit Ren and Remote, then edit the name and verify Ren remains in summary. Reset clears it.

##### Stretch goals

Support an optional topics array with checkboxes.

##### Concepts practiced

State snapshots, nested spreads, form actions.
::::
