# 3. Inventory Reducer

The reducer clamps the result at zero and returns the previous numeric state for a boundary no-op. Event handlers describe add and remove transitions.

```json file="package.json" bundle=inventory-reducer
{
  "name": "inventory-reducer-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=inventory-reducer
import { useReducer } from "react";
import { createRoot } from "react-dom/client";
function reduce(n, action) {
  if (action.type === "add") return n + 1;
  if (action.type === "sell") return Math.max(0, n - 1);
  if (action.type === "clear") return 0;
  return n;
}
function App() {
  const [n, send] = useReducer(reduce, 0);
  return <main><h1>Inventory</h1>
    <output>{n}</output>
    {["add", "sell", "clear"].map(type => <button key={type} id={type}
      onClick={() => send({ type })}>{type}</button>)}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=inventory-reducer page react steps="click #sell | print output | click #add | click #add | print output | click #clear | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Inventory Reducer</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
0
2
0
```
