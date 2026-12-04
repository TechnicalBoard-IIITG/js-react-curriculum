# 5. Latest Request Wins

The local fake transport intentionally ignores abort. A closure-level current flag still ensures only the latest request publishes. The contrasting delays make the race visible with predictable fixtures.

```json file="package.json" bundle=predictable-race
{
  "name": "predictable-race-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=predictable-race
import { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
function request(name) {
  const delay = name === "Slow" ? 350 : 10;
  return new Promise(resolve => {
    setTimeout(() => resolve(`${name} result`), delay);
  });
}
function App() {
  const [name, setName] = useState("Fast");
  const [label, setLabel] = useState("Loading");
  useEffect(() => {
    let current = true;
    setLabel("Loading");
    request(name).then(value => { if (current) setLabel(value); });
    return () => { current = false; };
  }, [name]);
  return <main><h1>Latest request</h1>
    <button id="slow" onClick={() => setName("Slow")}>Slow</button>
    <button id="fast" onClick={() => setName("Fast")}>Fast</button>
    <p role="status">{label}</p>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=predictable-race page react steps="click #slow | click #fast | wait 400 | print p"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Latest Request Wins</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Fast result
```
