# 5. Contrast Preference Hook

The hook uses lazy initialisation to read one namespaced preference. Its Effect mirrors changes back to storage. A storage failure leaves the controls usable in memory.

```json file="package.json" bundle=preference-hook
{
  "name": "preference-hook-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```js file="src/hooks/useDensity.js" bundle=preference-hook
import { useEffect, useState } from "react";
const key = "course-density-v1";
export function useDensity() {
  const [value, setValue] = useState(() => {
    try { return localStorage.getItem(key) === "compact" ? "compact" : "comfortable"; }
    catch { return "comfortable"; }
  });
  useEffect(() => {
    try { localStorage.setItem(key, value); } catch { /* keep in-memory mode */ }
  }, [value]);
  return [value, setValue];
}
```

```css file="src/density.css" bundle=preference-hook
main { padding: 2rem; }
main[data-density="compact"] { padding: .5rem; }
```

```jsx file="src/main.jsx" bundle=preference-hook
import { createRoot } from "react-dom/client";
import { useDensity } from "./hooks/useDensity.js";
import "./density.css";
function App() {
  const [value, setValue] = useDensity();
  return <main data-density={value}><h1>Density</h1>
    <label>Display <select id="density" value={value}
      onChange={e => setValue(e.target.value)}>
      <option>comfortable</option><option>compact</option>
    </select></label>
    <output>{value}</output>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=preference-hook page react steps="print output | select #density compact | reload | print output | exec localStorage.setItem('course-density-v1','unknown') | reload | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Contrast Preference Hook</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
comfortable
compact
comfortable
```
