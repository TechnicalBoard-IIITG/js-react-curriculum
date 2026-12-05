# 5. Scope an Independent Project and Document It

An independent project starts with a concrete user task, a small data model, and an outcome someone else can verify. Describe the smallest useful version before choosing optional features. A reviewer should be able to clone, run and evaluate that version using the README and a fixed fixture.

## Syntax and worked example



```js run file="example.mjs"
import assert from "node:assert/strict";
const milestones = [
  { label: "Render fixture sessions", required: true, done: true },
  { label: "Choose and clear a session", required: true, done: true },
  { label: "Add user accounts", required: false, done: false },
];
function releasePlan(items) {
  const required = items.filter(item => item.required);
  const remaining = required.filter(item => !item.done);
  return {
    ready: required.length > 0 && remaining.length === 0,
    blockers: remaining.map(item => item.label),
  };
}
const preview = releasePlan(milestones);
assert.equal(preview.ready, true);
const broken = milestones.map((item, i) => i === 0 ? { ...item, done: false } : item);
console.log("Ready:", preview.ready);
console.log("Before restoration:", releasePlan(broken).blockers.join(", "));
console.log("Empty release:", releasePlan([]).ready);
```

```output
Ready: true
Before restoration: Render fixture sessions
Empty release: false
```

## Walk through the example

- The fixture declares required and extension milestones separately. A release can be ready while an extension is incomplete.
- The function filters required items, filters unmet items again, and returns readiness with human-readable blockers.
- The self-check verifies the happy path, a missing milestone and an empty plan. Use the same criteria in the documentation and in review.

## Function deep dives

- `releasePlan(items)` accepts records with a label and two flags. It returns a ready Boolean and an ordered blocker list. Invalid input should be rejected at the boundary in a larger app.
- `filter(predicate)` chooses records without changing the original array. `map(callback)` converts remaining items into labels. `assert.equal(actual, expected)` throws in Node if the compared values differ.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Default fixture | Two required tasks done | Ready: true |
| Mark first pending | One core task unfinished | Render fixture sessions |
| No required work | Empty plan | Ready: false |

## Common mistakes in project scoping

```js bad
const ready = items.every(item => item.done);
const blocker = items.find(item => !item.done).label;
const readme = "Just run the app.";
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Gate release on optional work | Finished core projects look permanently incomplete. | Filter required tasks before deciding readiness. |
| Assume find always returns a task | A fully complete list produces undefined and the label read throws. | Render all missing tasks safely or explicitly guard absence. |
| Write setup with no commands or verification steps | A reviewer may not reproduce your environment. | List prerequisites and exact commands, add a sample case and state known limitations. |
