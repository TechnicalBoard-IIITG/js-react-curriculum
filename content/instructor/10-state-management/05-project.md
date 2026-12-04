# 6. One-Step Undo for Notes

A reducer with current and previous stores one reversible transition. No-op undo preserves the state. Draft typing remains local because it is independent of the saved note history.

```json file="package.json" bundle=undo-notes
{
  "name": "undo-notes-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=undo-notes
import { useReducer, useState } from "react";
import { createRoot } from "react-dom/client";
const initial = { current: null, previous: null, reversible: false };
function reducer(state, action) {
  if (action.type === "save") {
    return { current: action.text, previous: state.current, reversible: true };
  }
  if (action.type === "undo" && state.reversible) {
    return { ...initial, current: state.previous };
  }
  return state;
}
function App() {
  const [state, send] = useReducer(reducer, initial);
  const [draft, setDraft] = useState("");
  return <main><h1>Workshop notes</h1>
    <label>Draft <input id="draft" value={draft}
      onChange={e => setDraft(e.target.value)} /></label>
    <button id="save" onClick={() => send({ type: "save", text: draft })}>Save</button>
    <button id="undo" disabled={!state.reversible}
      onClick={() => send({ type: "undo" })}>Undo</button>
    <output>{state.current ?? "No note"}</output>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=undo-notes page react steps="print output | fill #draft First | click #save | fill #draft Second | click #save | print output | click #undo | print output | eval document.querySelector('#undo').disabled"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>One-Step Undo for Notes</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
No note
Second
First
True
```
