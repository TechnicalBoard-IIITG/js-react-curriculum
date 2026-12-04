# 5. Persistent Checklist

Persist the checked flags under a versioned key. Validate length and Boolean types before accepting stored data. Keep labels in fixtures so stored values stay small.

```json file="package.json" bundle=checklist-store
{
  "name": "checklist-store-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=checklist-store
import { useEffect, useReducer } from "react";
import { createRoot } from "react-dom/client";
const labels = ["Check room", "Print notes"];
const key = "prep-checklist-v1";
function read(fallback) {
  try {
    const values = JSON.parse(localStorage.getItem(key));
    return Array.isArray(values) && values.length === labels.length
      && values.every(v => typeof v === "boolean") ? values : fallback;
  } catch { return fallback; }
}
function reducer(values, index) {
  return values.map((value, i) => i === index ? !value : value);
}
function App() {
  const [values, send] = useReducer(reducer, [false, false], read);
  useEffect(() => {
    try { localStorage.setItem(key, JSON.stringify(values)); }
    catch { /* continue in memory */ }
  }, [values]);
  return <main><h1>Preparation checklist</h1>
    <output>{values.filter(Boolean).length} complete</output>
    {labels.map((label, i) => <label key={label}>
      <input type="checkbox" id={`item-${i}`} checked={values[i]}
        onChange={() => send(i)} /> {label}
    </label>)}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=checklist-store page react steps="check #item-0 | print output | reload | print output | exec localStorage.setItem('prep-checklist-v1','bad') | reload | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Persistent Checklist</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
1 complete
1 complete
0 complete
```
