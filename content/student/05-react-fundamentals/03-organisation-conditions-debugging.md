# 10. Name and Organise Component Files

Start with `src/main.jsx` for mounting and `src/App.jsx` for the top-level composition. Move a component into its own file when the file has a distinct job or when another view uses it. Name component files and identifiers consistently, including letter case. Reserve lowercase or descriptive filenames for data and utilities. Keep relative imports close to the files they use and follow the project's existing conventions.

```tree
src/
  main.jsx
  App.jsx
  components/
    StockNotice.jsx
  data/
    stock.js
```

## Deep dive on imports and exports

Module declarations connect files. A default export gives the module one default binding. The importer can choose its local name. A named export uses an explicit binding name, which the importer requests in braces or renames with `as`. Vite resolves a relative path from the importing file. Its production build follows the module graph from the entry. A filename case mismatch can pass on a case-insensitive filesystem and fail on a case-sensitive build host.

# 11. Conditional Rendering

An early return skips the rest of a component for exceptional inputs such as missing data. A ternary selects one of two display values. Use `&&` when a Boolean controls whether one optional element appears. JavaScript returns one of the original operands from `&&`. When the left operand is `0`, the expression returns `0` and React renders it as text. Use a Boolean comparison when the underlying value is a number.

```js file="src/data/stock.js" bundle=stock
export const counts = [null, 0, 3];
```

```jsx file="src/components/StockNotice.jsx" bundle=stock
export default function StockNotice({ count }) {
  if (count === null) return <p>Inventory unavailable</p>;
  const hasStock = count > 0;
  return (
    <section>
      <p>{hasStock ? "In stock" : "Sold out"}</p>
      {hasStock && <p>{count} available</p>}
    </section>
  );
}
```

```jsx file="src/App.jsx" bundle=stock
import StockNotice from "./components/StockNotice.jsx";
import { counts } from "./data/stock.js";
export default function App() {
  return <main>{counts.map(count => (
    <StockNotice key={String(count)} count={count} />
  ))}</main>;
}
```

```jsx file="src/main.jsx" bundle=stock
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=stock page react steps="print main"
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Stock notices</title></head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Inventory unavailable /  / Sold out /  / In stock /  / 3 available
```

- The data module exports three fixed counts. `App` imports the default component and the named counts, then maps each value to a notice. The keys are unique here because the three fixed values are distinct. For real inventory records, key by the record ID.
- `StockNotice` exits early for unknown inventory. The comparison then sets a Boolean. The first paragraph selects a label. The second appears only when the comparison is true.
- The entry imports `App` and mounts it. The HTML supplies the node and module script.

## Function deep dive

`StockNotice({ count })` accepts `null` for unknown or a nonnegative integer for known stock and returns a paragraph or section. It checks the missing sentinel before comparing the value. After the guard, the same comparison drives both the label and the optional details. Filter or reject negative, nonnumeric, and missing values at the data boundary so `0` consistently means sold out.

| count | Early return? | hasStock | Visible content |
|---|---|---|---|
| null | Yes | Not evaluated | Inventory unavailable |
| 0 | No | false | Sold out |
| 3 | No | true | In stock, 3 available |

## Common mistakes with file organisation

```text
import { StockNotice } from "./components/StockNotice.jsx";
import StockNotice from "./components/stockNotice.jsx";
import { counts } from "./components/stock.js";
```

| Wrong code | Why and symptom | Diagnose and fix |
|---|---|---|
| Braces around a default import | The file has no named export with that name. Module instantiation or bundling fails. | Read the export declaration and remove the braces. |
| Wrong filename case | The build may fail to resolve the module. | Compare the import and Git filename character by character. |
| Import data from the component folder | The relative path points at the wrong directory. The module is missing. | Resolve the path from the importing file. Use `./data/stock.js`. |

## Common mistakes with conditions

```jsx bad
const extra = count && <p>Stock available</p>;
const label = count ? "Known" : "Missing";
const branch = <p>{"false" && "Available"}</p>;
```

| Wrong code | Why and symptom | Diagnose and fix |
|---|---|---|
| Numeric left side of `&&` | A zero reaches the DOM. | Log the whole expression with `count = 0`. Use `count > 0`. |
| Truthiness used to detect missing data | Zero is known data but is labelled missing. | Try both zero and null. Compare explicitly with the missing sentinel. |
| String `"false"` as a condition | A nonempty string is truthy. The label appears. | Check `typeof` and pass a Boolean. |

# 12. Read JSX and Rendering Errors

A parser failure points to a token the JSX transform could not accept. A module failure points to the module graph. A render failure occurs when React evaluates a valid JavaScript expression and encounters an unsuitable value. Read the first error, inspect the named file or component, isolate one data record, and confirm the corrected result using the same inputs.

## Capture two render errors

This example collects development errors through the root's `onUncaughtError` option. Separate containers keep the two intentionally failing components independent. The logger splits each message into two lines for readability.

```jsx file="src/main.jsx" bundle=errors
import { createRoot } from "react-dom/client";
function ObjectChild() {
  return <p>{{ name: "Nia" }}</p>;
}
function TextStyle() {
  return <p style="color: teal">Nia</p>;
}
const options = {
  onUncaughtError: error => {
    console.log(error.message.split(/ (?=If you meant|For example)/).join("\n"));
  },
};
createRoot(document.getElementById("object"), options).render(<ObjectChild />);
createRoot(document.getElementById("style"), options).render(<TextStyle />);
```

```html file="index.html" bundle=errors page react
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Error lab</title></head>
<body>
  <div id="object"></div>
  <div id="style"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Objects are not valid as a React child (found: object with keys {name}).
If you meant to render a collection of children, use an array instead.
The `style` prop expects a mapping from style properties to values, not a string.
For example, style={{marginRight: spacing + 'em'}} when using JSX.
```

- The two component functions return a JSX element with an invalid child or style value. The root option logs the error message. The last two statements schedule each experiment in its own container. The HTML declares both containers and loads the module.
- `onUncaughtError(error, errorInfo)` is a root callback. The first argument is the thrown error and the second describes its component stack. React invokes it for uncaught errors in a tree. The return value is ignored. Production minification can shorten error messages, so reproduce with a development build.

## Common mistakes and error messages

| Stage | Wrong code or action | Diagnosis and fix |
|---|---|---|
| Transform | `const view = <h1>A</h1><p>B</p>;` | esbuild reports **Unterminated regular expression** for this input. Locate adjacent elements, wrap them, and rerun the transform. |
| Transform | `const view = <img src="test.png">;` | esbuild reports **Unexpected end of file before a closing "img" tag**. Use `/>` for the image. |
| Module loading | Import a default export with braces | Open the target file and match the import to the export. |
| Rendering | `<p>{member}</p>` for an object | Read the invalid-child error and render `member.name` or map its fields. |
| Rendering | `<p style="color: teal">` | Read the style error. Supply `style={{ color: "teal" }}` or a CSS class. |

A squiggle or error underline often starts near the token where the problem became visible. For a missing closing tag, inspect the preceding JSX before editing the underlined line.
