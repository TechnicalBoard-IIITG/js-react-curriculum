# 2. Measurement Mode

A context contains the unit preference. Put both the toolbar and card inside one provider so a single state update changes the unit in both views.

```json file="package.json" bundle=unit-mode
{
  "name": "unit-mode-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=unit-mode
import { createContext, useContext, useState } from "react";
import { createRoot } from "react-dom/client";
const Unit = createContext("metric");
function UnitLabel({ id }) {
  return <output id={id}>{useContext(Unit)}</output>;
}
function App() {
  const [unit, setUnit] = useState("metric");
  return <Unit value={unit}><main><h1>Recipe units</h1>
    <button onClick={() => setUnit(u => u === "metric" ? "imperial" : "metric")}>
      Switch units
    </button>
    <header><UnitLabel id="toolbar" /></header>
    <article><UnitLabel id="card" /></article>
  </main></Unit>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=unit-mode page react steps="print #toolbar | print #card | click button | print #toolbar | print #card | click button | print #card"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Measurement Mode</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
metric
metric
imperial
imperial
metric
```
