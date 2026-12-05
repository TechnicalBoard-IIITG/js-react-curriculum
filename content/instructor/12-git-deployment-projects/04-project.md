# 5. Release Readiness Checker

Check required milestones explicitly. The results display which core requirement still needs evidence and leave optional work out of the gate.

```js run emit file="readiness-check.mjs"
import assert from "node:assert/strict";
export function check(items) {
  const required = items.filter(item => item.core);
  if (!required.length) return { ready: false, missing: ["No core work listed"] };
  const missing = required.filter(item => !item.ok).map(item => item.name);
  return { ready: missing.length === 0, missing };
}
// --- self-test ---
const optional = { name: "Dark mode", core: false, ok: false };
const core = { name: "Production build", core: true, ok: true };
const yes = check([core, optional]);
const no = check([{ ...core, ok: false }, optional]);
const empty = check([]);
assert.deepEqual(yes, { ready: true, missing: [] });
assert.deepEqual(no, { ready: false, missing: ["Production build"] });
assert.equal(empty.ready, false);
console.log("Ready:", yes.ready);
console.log("Blocked:", no.missing.join(", "));
console.log("Blocked:", empty.missing.join(", "));
```

```output
Ready: true
Blocked: Production build
Blocked: No core work listed
```
