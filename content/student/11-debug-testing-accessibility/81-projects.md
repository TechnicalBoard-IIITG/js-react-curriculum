# 6. Mini Projects

## Mini project path

Start with the first three projects. Complete each acceptance check using local fixtures, then decide whether to attempt the two extensions.

:::: project 1. Receipt Diagnostics | Difficulty: Beginner | Core

##### Objective

Turn a report of a wrong receipt into a repeatable function test.

##### Problem statement

A campus shop noticed an empty quantity created an accidental order.

##### Required features

Return exact cents for normal and discounted purchases and an error for invalid quantity.

##### Technical constraints

Use a pure function and integer cents. Keep the price and promo rules explicit.

##### Expected behavior

Two units at 350 cents cost 700; SAVE10 costs 630.

##### Suggested milestones

Record failing inputs, make a function fixture, repair one cause and assert the three cases.

##### Edge cases

Try empty input, zero and a mixed-case promotion.

##### Acceptance criteria

Quantity 2 shows 700, save10 yields 630, and empty input says Invalid quantity.

##### Stretch goals

Add logging from a form handler without publishing private inputs.

##### Concepts practiced

Reproducibility, numeric validation and unit tests.
::::

:::: project 2. Keyboard-Friendly Help Dialog | Difficulty: Beginner to intermediate | Core

##### Objective

Verify native keyboard behavior in a real browser.

##### Problem statement

A lab needs a modal help panel for a short tip.

##### Required features

Provide an Open help button, a labelled dialog with a Close button and normal Esc behavior.

##### Technical constraints

Use native dialog and showModal. Keep visible focus styling.

##### Expected behavior

Opening focuses Close; closing returns focus to the opener.

##### Suggested milestones

Build the dialog, connect the ref, then test Tab, Enter and Escape.

##### Edge cases

Open twice and use each available closing action.

##### Acceptance criteria

Opening shows Help. Escape closes and focus is back on Open help.

##### Stretch goals

Make a longer scrollable dialog and test narrow screens.

##### Concepts practiced

Refs, native modal dialog, keyboard focus.
::::

:::: project 3. Test a Named Toggle | Difficulty: Intermediate | Core

##### Objective

Test a small React control from a user's perspective.

##### Problem statement

A study group needs a toggle for recorded captions.

##### Required features

Create a caption button and add a status update. Test two user clicks.

##### Technical constraints

Use a button with aria-pressed and Testing Library role queries.

##### Expected behavior

The first click enables captions; the second disables them.

##### Suggested milestones

Render the off state, write the first click assertion, then add the reversible case.

##### Edge cases

Check the accessible name stays stable during toggling.

##### Acceptance criteria

Tests show Captions on then Captions off and update the pressed attribute.

##### Stretch goals

Add both long and short caption fixture styles.

##### Concepts practiced

React Testing Library, user-event and accessible names.
::::

:::: project 4. Async Notice Tests | Difficulty: Intermediate to advanced | Extension

##### Objective

Test success and failure around asynchronous loading.

##### Problem statement

A course dashboard fetches notices on demand.

##### Required features

A button triggers loading and reports either a loaded notice or an error.

##### Technical constraints

Use an injected promise factory, Vitest and Testing Library. Keep network calls local.

##### Expected behavior

Success shows Room changed and failure shows Server unavailable.

##### Suggested milestones

Write fixture functions, test the success case, then test rejection.

##### Edge cases

Use distinct arrangements and clean up between tests.

##### Acceptance criteria

Both tests await the reported message and pass without an external API.

##### Stretch goals

Add a deferred fixture to explicitly assert a loading state.

##### Concepts practiced

Injected fakes, promises and asynchronous queries.
::::

:::: project 5. Accessible Registration Errors | Difficulty: Advanced | Extension

##### Objective

Verify keyboard-only completion and error recovery.

##### Problem statement

A signup view needs clear feedback when an email is omitted.

##### Required features

Provide a labelled email field, inline error, and submitted status.

##### Technical constraints

Use native form controls. Handle validation deliberately and connect the error using ARIA.

##### Expected behavior

An invalid submission stays in the form. A valid email is acknowledged.

##### Suggested milestones

Build labelled controls, connect validation, then test Tab and Enter with both inputs.

##### Edge cases

Try whitespace and an invalid domain-free address.

##### Acceptance criteria

Blank input shows Enter a valid email. Entering a@example.com clears the error and shows Registered.

##### Stretch goals

Add an error summary for multiple fields.

##### Concepts practiced

Keyboard checks, name, description and live regions.
::::
