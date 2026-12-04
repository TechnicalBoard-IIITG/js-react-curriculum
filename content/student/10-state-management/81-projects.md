# 6. Mini Projects

## Mini project path

Start with the first three projects. Complete each acceptance check using local fixtures, then decide whether to attempt the two extensions.

:::: project 1. Measurement Mode | Difficulty: Beginner | Core

##### Objective

Share a small theme-like preference.

##### Problem statement

A recipe view should switch the display unit across its panel.

##### Required features

Add a unit button and show the active label in two separate views.

##### Technical constraints

Use one provider and read it from both consumers.

##### Expected behavior

Both labels change from metric to imperial together.

##### Suggested milestones

Make one label, wrap the app in a provider, then add the second consumer.

##### Edge cases

Toggle twice; check a component can use the default outside the provider.

##### Acceptance criteria

Both displayed values change from metric to imperial and back.

##### Stretch goals

Add a persistent unit preference.

##### Concepts practiced

Context, providers and local ownership.
::::

:::: project 2. Inventory Reducer | Difficulty: Beginner to intermediate | Core

##### Objective

Model bounded inventory transitions.

##### Problem statement

A booth tracks stock during a single demo.

##### Required features

Provide Add, Sell, and Clear controls and a display number.

##### Technical constraints

Use useReducer with named actions and keep side effects outside the reducer.

##### Expected behavior

Sell at zero leaves zero. Two additions then one sale leaves one.

##### Suggested milestones

Write and test transition rules before building the controls.

##### Edge cases

Check repeated Sell on empty and Clear on nonempty stock.

##### Acceptance criteria

0 stays 0 after Sell, grows to 2 after adding twice, and returns to 0 after Clear.

##### Stretch goals

Add a limit and test restocking above it.

##### Concepts practiced

Reducer, action types and boundary conditions.
::::

:::: project 3. Workshop Cart and Summary | Difficulty: Intermediate | Core

##### Objective

Coordinate distant controls and a summary.

##### Problem statement

A workshop organiser wants a local seat cart.

##### Required features

Add seats for two workshop types and clear the cart.

##### Technical constraints

Use one reducer inside a provider and derive the count rather than duplicating state.

##### Expected behavior

Buttons update the badge consistently and clear empties the cart.

##### Suggested milestones

Build action cases, then provider and summary components.

##### Edge cases

Add the same workshop twice, add the second, then clear.

##### Acceptance criteria

Badge progresses 0 to 2 to 3 and back to 0.

##### Stretch goals

Add a Remove action with a zero guard.

##### Concepts practiced

Context, reducer, keyed state and derived count.
::::

:::: project 4. Persistent Checklist | Difficulty: Intermediate to advanced | Extension

##### Objective

Save one validated slice of feature state.

##### Problem statement

A personal prep list should survive refreshes.

##### Required features

Toggle two items, show count and restore checked flags after reload.

##### Technical constraints

Keep writes outside the reducer. Validate stored shape and use a stable storage key.

##### Expected behavior

Valid state is restored; corrupt or incompatible text uses the unchecked default.

##### Suggested milestones

Implement toggles and count, then add defensive read and write.

##### Edge cases

Try invalid JSON and data with the wrong number of items.

##### Acceptance criteria

Selecting Check room survives reload, while a malformed saved value resets to 0 complete.

##### Stretch goals

Add a migration when a third item is introduced.

##### Concepts practiced

useReducer, lazy initialise, storage and validation.
::::

:::: project 5. One-Step Undo for Notes | Difficulty: Advanced | Extension

##### Objective

Model a feature with a reversible transition.

##### Problem statement

A small editor needs Save and one-step Undo.

##### Required features

Show the saved note, disable Undo until there is an earlier snapshot, and keep editing separate.

##### Technical constraints

Use useReducer for history and useState for the draft.

##### Expected behavior

Two saves let Undo restore the earlier saved value. A second Undo is disabled.

##### Suggested milestones

Build reducer cases, mount controls and test repeated save and undo.

##### Edge cases

First save may be undone back to No note. Empty drafts remain valid values.

##### Acceptance criteria

Save First then Second, undo returns First and disables Undo.

##### Stretch goals

Keep a bounded history for more than one undo.

##### Concepts practiced

Reducer invariants, local drafts and history snapshots.
::::
