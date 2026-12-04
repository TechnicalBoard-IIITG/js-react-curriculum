# 5. Shareable Reading Shelf

Keep the current category in the search params. Invalid values fall back to all topics. Refreshing the tab reloads the same selection without local storage.

```json file="package.json" bundle=reading-shelf
{
  "name": "reading-shelf-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5",
    "react-router": "7.18.7"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=reading-shelf
import { createRoot } from "react-dom/client";
import { BrowserRouter, useSearchParams } from "react-router";
const books = [
  { id: 1, title: "Layout lab", topic: "web" },
  { id: 2, title: "Query lab", topic: "data" },
];
function Shelf() {
  const [params, setParams] = useSearchParams();
  const raw = params.get("topic");
  const topic = raw === "web" || raw === "data" ? raw : "all";
  return <main><h1>Reading shelf</h1>
    {["all", "web", "data"].map(name => <button key={name} id={name}
      aria-pressed={topic === name}
      onClick={() => setParams(name === "all" ? {} : { topic: name })}>
      {name}
    </button>)}
    <ul>{books.filter(b => topic === "all" || b.topic === topic).map(b => (
      <li key={b.id}>{b.title}</li>
    ))}</ul>
  </main>;
}
createRoot(document.getElementById("root")).render(<BrowserRouter>
  <Shelf />
</BrowserRouter>);
```

```html file="index.html" bundle=reading-shelf page react spa steps="print ul | click #data | print ul | eval location.search | reload | print ul | click #all | print ul"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Shareable Reading Shelf</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Layout lab / Query lab
Query lab
?topic=data
Query lab
Layout lab / Query lab
```
