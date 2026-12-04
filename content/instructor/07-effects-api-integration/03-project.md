# 4. Debounced Campus Directory

Debounce only the effective filter. Keeping the raw input controlled preserves responsiveness, while cleaning up the timer prevents an intermediate draft from committing.

```json file="package.json" bundle=debounced-directory
{
  "name": "debounced-directory-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=debounced-directory
import { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
const data = ["Library help", "Campus shuttle"];
function App() {
  const [draft, setDraft] = useState("");
  const [query, setQuery] = useState("");
  useEffect(() => {
    const timer = setTimeout(() => setQuery(draft.trim().toLowerCase()), 150);
    return () => clearTimeout(timer);
  }, [draft]);
  const results = data.filter(title => title.toLowerCase().includes(query));
  return <main><h1>Campus directory</h1>
    <label>Search <input id="q" value={draft}
      onChange={e => setDraft(e.target.value)} /></label>
    {results.length ? <ul>{results.map(result => <li key={result}>{result}</li>)}</ul>
      : <p id="empty">No matches</p>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=debounced-directory page react steps="fill #q Library | wait 180 | print ul | fill #q xyz | wait 180 | print #empty | fill #q | wait 180 | print ul"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Debounced Campus Directory</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Library help
No matches
Library help / Campus shuttle
```
