# 6. Mini Projects

## Mini project path

Start with the first three projects. Complete each acceptance check using local fixtures, then decide whether to attempt the two extensions.

:::: project 1. Course Price Cards | Difficulty: Beginner | Core

##### Objective

Separate display math from markup.

##### Problem statement

A learning site wants uniform USD course cards.

##### Required features

Render free, paid and unavailable prices.

##### Technical constraints

Store integer cents and use a pure utility imported by the card.

##### Expected behavior

Zero displays $0.00 and null displays Price unavailable.

##### Suggested milestones

Test the utility inputs, then render the cards from fixtures.

##### Edge cases

Try 0, 1250 and null cents.

##### Acceptance criteria

The three cards show $0.00, $12.50 and Price unavailable.

##### Stretch goals

Add an optional currency parameter.

##### Concepts practiced

Modules, pure utility functions, reusable cards.
::::

:::: project 2. Independent Draft Fields | Difficulty: Beginner to intermediate | Core

##### Objective

Reuse draft logic across two independent components.

##### Problem statement

A small editor needs separate title and subtitle fields.

##### Required features

Each field has editing, a live display and an individual Reset button.

##### Technical constraints

Define one useDraft hook and call it once per field at component scope.

##### Expected behavior

Resetting the title leaves the subtitle exactly as typed.

##### Suggested milestones

Implement the hook, render the two instances, and edit and reset each separately.

##### Edge cases

Try clearing the subtitle while the title has custom text.

##### Acceptance criteria

When title changes to React, the subtitle still says Notes. Reset title restores Workshop.

##### Stretch goals

Add a dirty flag derived from current and initial values.

##### Concepts practiced

Custom hooks, state isolation, controlled inputs.
::::

:::: project 3. Event Board with a Fixture Service | Difficulty: Intermediate | Core

##### Objective

Apply page, component, hook and service boundaries.

##### Problem statement

A programme committee wants upcoming activities grouped by location.

##### Required features

Provide two populated locations or an empty location fixture, a list and an empty state.

##### Technical constraints

Use an async fixture service and isolate its raw inputs from React. Keep page and list in different modules.

##### Expected behavior

Selecting Studio shows Colour lab. Choosing Garden shows No events.

##### Suggested milestones

Make the service fixture, then hook, list, and page; exercise every branch.

##### Edge cases

Return to Studio after visiting an empty location.

##### Acceptance criteria

The Studio list reappears after switching away and back.

##### Stretch goals

Add an error branch with a deterministic rejected fixture.

##### Concepts practiced

Feature boundaries, fixtures, cancellation.
::::

:::: project 4. Contrast Preference Hook | Difficulty: Intermediate to advanced | Extension

##### Objective

Extract reusable browser persistence logic.

##### Problem statement

A demonstration kiosk allows users to switch display density.

##### Required features

Offer compact and comfortable modes and remember the selection on reload.

##### Technical constraints

Place the key and persistence behavior in a custom hook. Use string values without private information.

##### Expected behavior

Changing mode affects the view immediately and after reload.

##### Suggested milestones

Make the view work first, then extract storage read and write.

##### Edge cases

Check an invalid stored string and browser storage denial.

##### Acceptance criteria

Compact persists across reload and an invalid value falls back to comfortable.

##### Stretch goals

Add a reset to the documented default.

##### Concepts practiced

Custom hooks, lazy state, Effects and storage.
::::

:::: project 5. Public Feed Configuration | Difficulty: Advanced | Extension

##### Objective

Make a public data adapter switchable without changing the view.

##### Problem statement

A club directory should work with no external service.

##### Required features

Display sample rows by default and accept a public browser endpoint when configured.

##### Technical constraints

Use a service and an injectable fetch-like function. No client credentials.

##### Expected behavior

An absent URL shows Practice club. A configured successful fixture shows Design club. A server failure has an error view.

##### Suggested milestones

Write the adapter contracts, test with a fake request, then mount a single view.

##### Edge cases

Try missing configuration and an unsuccessful response.

##### Acceptance criteria

Default route displays Practice club. The sample source route displays Design club. Failure route shows HTTP 503.

##### Stretch goals

Document permitted payload fields and add timeout handling.

##### Concepts practiced

Vite public configuration, dependency injection and fixtures.
::::
