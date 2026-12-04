# 3. Character Note

Use the draft string as the single source of truth. Derive the live count and submit validity from it. Keep the previous saved message intact until a new valid submission succeeds.

```json file="package.json" bundle=character-note
{
  "name": "character-note-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=character-note
import { useState } from "react";
import { createRoot } from "react-dom/client";
function App() {
  const [draft, setDraft] = useState("");
  const [message, setMessage] = useState("");
  function save(event) {
    event.preventDefault();
    const clean = draft.trim();
    setMessage(clean && draft.length <= 40 ? `Saved: ${clean}` : "Invalid note");
  }
  return <main><h1>Campus notice</h1>
    <form onSubmit={save}>
      <label htmlFor="note">Note</label>
      <textarea id="note" value={draft} onChange={e => setDraft(e.target.value)} />
      <output>{draft.length} / 40</output>
      <button>Save</button>
    </form>
    <p role="status">{message}</p>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=character-note page react steps="click button | print p | fill #note Hello | print output | click button | print p"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Character Note</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Invalid note
5 / 40
Saved: Hello
```
