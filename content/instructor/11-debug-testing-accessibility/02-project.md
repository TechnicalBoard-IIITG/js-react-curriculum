# 3. Keyboard-Friendly Help Dialog

Use the native modal dialog for focus management and Escape. Use the label for a programmatic name. Test focus before opening, while open, and after closing.

```json file="package.json" bundle=dialog-lab
{
  "name": "dialog-lab-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=dialog-lab
import { useRef } from "react";
import { createRoot } from "react-dom/client";
function App() {
  const dialog = useRef(null);
  return <main><h1>Lab resources</h1>
    <button id="open" onClick={() => dialog.current.showModal()}>Open help</button>
    <dialog ref={dialog} aria-labelledby="help-title">
      <h2 id="help-title">Help</h2>
      <p>Bring a notebook.</p>
      <button id="close" onClick={() => dialog.current.close()}>Close</button>
    </dialog>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=dialog-lab page react steps="press body Tab | eval document.activeElement.id | press #open Enter | print h2 | eval document.activeElement.id | press #close Escape | eval document.querySelector('dialog').open | eval document.activeElement.id"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Keyboard-Friendly Help Dialog</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
open
Help
close
False
open
```
