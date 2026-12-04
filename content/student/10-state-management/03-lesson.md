# 4. Combine Context, Reducer and Persistence

Use Context to distribute state and dispatch across distant views. Keep transition logic in the reducer and storage at the boundary. Persist only a validated slice, load it defensively, and show which values are durable in the current browser. Treat storage errors as a recoverable condition.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson104
import {
  createContext, useContext, useEffect, useReducer,
} from "react";
import { createRoot } from "react-dom/client";
const Items = createContext(null);
const Send = createContext(null);
const storageKey = "sheet10-stars-v1";
function read(initial) {
  try {
    const value = JSON.parse(localStorage.getItem(storageKey));
    return Array.isArray(value) && value.every(x => ["ui", "api"].includes(x))
      ? [...new Set(value)] : initial;
  } catch {
    return initial;
  }
}
function reduce(items, action) {
  if (action.type !== "toggle") return items;
  return items.includes(action.id)
    ? items.filter(id => id !== action.id) : [...items, action.id];
}
function Provider({ children }) {
  const [items, send] = useReducer(reduce, [], read);
  useEffect(() => {
    try { localStorage.setItem(storageKey, JSON.stringify(items)); }
    catch { /* keep current state in memory */ }
  }, [items]);
  return <Items value={items}><Send value={send}>{children}</Send></Items>;
}
function Summary() {
  const items = useContext(Items);
  return <output>{items.length} saved</output>;
}
function Star({ id }) {
  const items = useContext(Items);
  const send = useContext(Send);
  return <button id={id} aria-pressed={items.includes(id)}
    onClick={() => send({ type: "toggle", id })}>{id}</button>;
}
createRoot(document.getElementById("root")).render(<Provider><main>
  <Summary /><Star id="ui" /><Star id="api" />
</main></Provider>);
```

```html file="index.html" bundle=lesson104 page react steps="print output | click #ui | print output | reload | print output | eval document.querySelector('#ui').getAttribute('aria-pressed') | exec localStorage.setItem('sheet10-stars-v1','{bad') | reload | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Combine Context, Reducer and Persistence</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
0 saved
1 saved
1 saved
true
0 saved
```

## Walk through the example

- The two contexts carry selected IDs and dispatch separately. read validates parsed storage against known IDs and de-duplicates saved values.
- The reducer toggles one known ID with immutable changes. The provider initialises state once and writes JSON from an Effect after updates.
- Summary and Star subscribe to the state, while Star also reads dispatch. Refresh recovers state from storage. Invalid JSON safely falls back to the empty list.

## Function deep dives

- `localStorage.getItem(key)` returns a string or null. JSON.parse can throw for malformed data. Validate values as well as parsing. `setItem(key, text)` stores strings and can throw when storage is unavailable or full.
- `JSON.stringify(value)` converts these string IDs into JSON text. Unsupported values such as circular data can throw. Keep the persisted format simple and version the key when needed.
- The third useReducer argument runs the initial reader. It must avoid writing anything. The Effect writes only after commit and can rerun safely with the same value.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Fresh browser | Stored value absent | 0 saved |
| Mark ui | State [ui], storage updated | 1 saved |
| Reload | Validated [ui] | 1 saved, pressed true |
| Corrupt storage and reload | Parsing fails; empty fallback | 0 saved |

## Common mistakes in shared persisted state

```jsx bad
function reduce(state, action) {
  localStorage.setItem(storageKey, JSON.stringify(state));
  return state;
}
const value = JSON.parse(localStorage.getItem(storageKey)).items;
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Write storage inside reducer | A replay can duplicate side effects and write data before commit. | Keep the reducer pure and move writes to a post-commit Effect. |
| Assume parsed data shape | Missing or corrupted storage can crash the component. | Try a fresh and a corrupt value. Catch parse errors and validate shape. |
| Put draft controls deep into global Context automatically | A small edit can unnecessarily refresh many consumers. | Measure updates and move single-view state to its local owner. |
