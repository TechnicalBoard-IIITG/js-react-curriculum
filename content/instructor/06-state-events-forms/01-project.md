# 2. Guest Counter

Use a pure updater for every count change. Clamp the subtraction at zero. Disable Remove at the lower boundary and expose the limit through the button state.

```json file="package.json" bundle=guest-counter
{
  "name": "guest-counter-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=guest-counter
import { useState } from "react";
import { createRoot } from "react-dom/client";
function App() {
  const [n, setN] = useState(0);
  return <main>
    <h1>Workshop guests</h1>
    <output>{n}</output>
    <button id="add" onClick={() => setN(x => x + 1)}>Add</button>
    <button id="pair" onClick={() => setN(x => x + 2)}>Add pair</button>
    <button id="remove" disabled={n === 0}
      onClick={() => setN(x => Math.max(0, x - 1))}>Remove</button>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=guest-counter page react steps="print output | click #add | click #pair | print output | click #remove | click #remove | click #remove | print output | eval document.querySelector('#remove').disabled"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Guest Counter</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
0
3
0
True
```
