# 2. Debug with a Reproducible Observation

Debugging starts with a claim you can check. Reproduce using fixed inputs, compare expected with actual, isolate the smallest failing calculation, and repair one cause at a time. Use the Elements panel to inspect structure, Console to read actual values, Sources to pause on a statement, and Network to check responses. React DevTools Components can inspect props and state; the Profiler helps investigate repeated commits.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson112
import { useState } from "react";
import { createRoot } from "react-dom/client";
const prices = { tea: 150, lunch: 450 };
function total({ product, quantity }) {
  return prices[product] * quantity;
}
function App() {
  const [quantity, setQuantity] = useState("2");
  const [product, setProduct] = useState("tea");
  const cents = total({ product, quantity: Number(quantity) });
  console.log("inputs", product, Number(quantity), "cents", cents);
  return <main>
    <label>Product <select id="product" value={product}
      onChange={e => setProduct(e.target.value)}>
      <option value="tea">Tea</option><option value="lunch">Lunch</option>
    </select></label>
    <label>Quantity <input id="qty" type="number" min="0" value={quantity}
      onChange={e => setQuantity(e.target.value)} /></label>
    <output>{cents}</output>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson112 page react steps="print output | select #product lunch | print output | fill #qty 3 | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Debug with a Reproducible Observation</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
inputs tea 2 cents 300
300
inputs lunch 2 cents 900
900
inputs lunch 3 cents 1350
1350
```

## Walk through the example

- The price table stores fixed integer cents. The pure total function multiplies the selected unit price and quantity. In DevTools, set a breakpoint on the return and inspect both operands.
- The view stores the selected product and raw quantity input. It performs one explicit conversion before calling total and logs the exact inputs and result.
- The output uses cents so the trace is exact. The browser test changes one input at a time, fixing the reproduction sequence.

## Function deep dives

- `total({ product, quantity })` accepts a known ID and a numeric quantity and returns cents. Zero is valid. Unknown products produce undefined as the unit price and hence NaN; a public form should validate inputs first.
- `Number(value)` returns a number or NaN for inappropriate text. Empty strings become zero. Treat absence as a distinct condition when the business rules require it.
- `console.log(...values)` prints observations and returns undefined. Avoid logging private data. A breakpoint can inspect local values without adding console logs.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Initial | tea 150 cents × 2 | 300 |
| Select lunch | lunch 450 cents × 2 | 900 |
| Edit quantity | lunch 450 cents × 3 | 1350 |

## Common mistakes in debugging

```jsx bad
const result = prices[product] + quantity;
console.log("should be correct");
const total = Number(draft || "1");
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Add when the rule uses multiplication | A string operand can concatenate and numeric operands still give the wrong result. | Pause on the calculation and inspect types and the arithmetic rule. |
| Log an assumption in place of inputs | The output contains no evidence about the actual bad record. | Log the minimal field values and types for one fixed case. |
| Use a fallback that erases an important boundary | An empty draft becomes one even though the application may require validation. | Reproduce with an empty input and apply the documented rule. |
