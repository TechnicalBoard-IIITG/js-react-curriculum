# 5. Room Finder

The parent owns the query and Boolean filter. Both controls and the list follow the same snapshot. Trim and case-fold only for comparison so the learner can still see exactly what they typed.

```json file="package.json" bundle=room-filter
{
  "name": "room-filter-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=room-filter
import { useState } from "react";
import { createRoot } from "react-dom/client";
const rooms = [
  { id: 1, name: "Quiet 1", free: false },
  { id: 2, name: "Quiet 2", free: true },
  { id: 3, name: "Reading", free: true },
];
function Filters({ query, setQuery, free, setFree }) {
  return <div>
    <label>Search <input id="query" value={query}
      onChange={event => setQuery(event.target.value)} /></label>
    <label><input id="free" type="checkbox" checked={free}
      onChange={event => setFree(event.target.checked)} /> Free only</label>
  </div>;
}
function App() {
  const [query, setQuery] = useState("");
  const [free, setFree] = useState(false);
  const term = query.trim().toLowerCase();
  const matching = rooms.filter(room =>
    room.name.toLowerCase().includes(term) && (!free || room.free));
  return <main><h1>Room finder</h1>
    <Filters query={query} setQuery={setQuery} free={free} setFree={setFree} />
    <output>{matching.length}</output>
    {matching.length ? <ul>{matching.map(room => (
      <li key={room.id}>{room.name}</li>
    ))}</ul> : <p>No rooms</p>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=room-filter page react steps="fill #query QUIET | print output | check #free | print ul | fill #query Lab | print p"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Room Finder</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
2
Quiet 2
No rooms
```
