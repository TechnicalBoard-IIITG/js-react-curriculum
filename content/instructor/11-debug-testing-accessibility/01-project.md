# 2. Receipt Diagnostics

Reproduce each outcome with a fixed quantity and code. Converting the number and normalising the coupon are separate operations. The pure function rejects undefined or whitespace-only input and applies correct integer rounding.

```js run emit file="receipt-diagnostics.mjs"
import assert from "node:assert/strict";
export function total(draft, coupon = "") {
  const quantity = Number(draft);
  if (!draft.trim() || !Number.isSafeInteger(quantity) || quantity < 1) {
    throw new Error("Invalid quantity");
  }
  const cents = quantity * 350;
  if (!Number.isSafeInteger(cents)) throw new Error("Invalid quantity");
  return coupon.trim().toUpperCase() === "SAVE10"
    ? cents - Math.round(cents / 10) : cents;
}
// --- self-test ---
for (const [quantity, coupon, expected] of [["2", "", 700], ["2", "save10", 630]]) {
  assert.equal(total(quantity, coupon), expected);
  console.log("PASS", expected);
}
assert.throws(() => total(""), /Invalid quantity/);
console.log("PASS invalid quantity");
```

```output
PASS 700
PASS 630
PASS invalid quantity
```
