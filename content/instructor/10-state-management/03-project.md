# 4. Workshop Cart and Summary

The reducer tracks quantities by stable seat identifier. Both the button panel and the badge share the provider, and the item count is derived each time from the same snapshot.

```json file="package.json" bundle=cart-badge
{
  "name": "cart-badge-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=cart-badge
import { createContext, useContext, useReducer } from "react";
import { createRoot } from "react-dom/client";
const Cart = createContext(null);
function reduce(items, action) {
  if (action.type === "clear") return {};
  if (action.type !== "add") return items;
  const n = items[action.id] ?? 0;
  return { ...items, [action.id]: n + 1 };
}
function Badge() {
  const { items } = useContext(Cart);
  const count = Object.values(items).reduce((sum, n) => sum + n, 0);
  return <output>{count}</output>;
}
function Buttons() {
  const { send } = useContext(Cart);
  return <section>
    <button id="design" onClick={() => send({ type: "add", id: "design" })}>
      Add design
    </button>
    <button id="js" onClick={() => send({ type: "add", id: "js" })}>Add JS</button>
    <button id="clear" onClick={() => send({ type: "clear" })}>Clear</button>
  </section>;
}
function App() {
  const [items, send] = useReducer(reduce, {});
  return <Cart value={{ items, send }}>
    <main><h1>Workshop cart</h1><Badge /><Buttons /></main>
  </Cart>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=cart-badge page react steps="print output | click #design | click #design | print output | click #js | print output | click #clear | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Workshop Cart and Summary</title>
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
3
0
```
