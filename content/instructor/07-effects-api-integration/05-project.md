# 6. Paginated Workshops

Pagination depends on the effective category. Update category and page together and derive the page size from the fixture. Disable navigation at the boundaries, including the empty case.

```json file="package.json" bundle=paged-workshops
{
  "name": "paged-workshops-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=paged-workshops
import { useState } from "react";
import { createRoot } from "react-dom/client";
const sessions = [
  { id: 1, title: "JSX studio", topic: "UI" },
  { id: 2, title: "CSS lab", topic: "UI" },
  { id: 3, title: "API clinic", topic: "Data" },
];
function App() {
  const [view, setView] = useState({ topic: "All", page: 0 });
  const rows = sessions.filter(s => view.topic === "All" || s.topic === view.topic);
  const start = view.page * 2;
  return <main><h1>Workshops</h1>
    <label>Topic <select id="topic" value={view.topic}
      onChange={e => setView({ topic: e.target.value, page: 0 })}>
      <option>All</option><option>UI</option><option>Data</option><option>Math</option>
    </select></label>
    <button id="prev" disabled={view.page === 0}
      onClick={() => setView(v => ({ ...v, page: v.page - 1 }))}>Previous</button>
    <button id="next" disabled={start + 2 >= rows.length}
      onClick={() => setView(v => ({ ...v, page: v.page + 1 }))}>Next</button>
    <output>Page {view.page + 1}</output>
    {rows.length ? <ul>{rows.slice(start, start + 2).map(row => (
      <li key={row.id}>{row.title}</li>
    ))}</ul> : <p>No workshops</p>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=paged-workshops page react steps="click #next | print ul | select #topic UI | print output | print ul | select #topic Math | print p"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Paginated Workshops</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
API clinic
Page 1
JSX studio / CSS lab
No workshops
```
