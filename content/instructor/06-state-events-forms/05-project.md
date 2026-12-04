# 6. Workshop Survey Builder

Keep nested inputs in a single draft object so one submission can validate both together. Make a new draft on reset and keep the survey snapshot separate. Reset is a button with an explicit type.

```json file="package.json" bundle=survey-builder
{
  "name": "survey-builder-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=survey-builder
import { useState } from "react";
import { createRoot } from "react-dom/client";
const initial = { attendee: { name: "", mode: "In person" } };
function App() {
  const [draft, setDraft] = useState(initial);
  const [saved, setSaved] = useState(null);
  const [notice, setNotice] = useState("");
  function change(field, value) {
    setDraft(previous => ({
      attendee: { ...previous.attendee, [field]: value },
    }));
  }
  function submit(event) {
    event.preventDefault();
    const name = draft.attendee.name.trim();
    if (!name) return setNotice("Enter a name");
    setSaved({ ...draft.attendee, name });
    setNotice("Saved");
  }
  function reset() {
    setDraft(initial);
    setSaved(null);
    setNotice("");
  }
  return <main><h1>Workshop survey</h1>
    <form onSubmit={submit}>
      <label>Name <input id="name" value={draft.attendee.name}
        onChange={e => change("name", e.target.value)} /></label>
      <label>Attendance <select id="mode" value={draft.attendee.mode}
        onChange={e => change("mode", e.target.value)}>
        <option>In person</option><option>Remote</option>
      </select></label>
      <button id="save">Submit</button>
      <button id="reset" type="button" onClick={reset}>Reset</button>
    </form>
    <p id="notice" role="status">{notice}</p>
    <output>{saved ? `${saved.name}: ${saved.mode}` : "No submission"}</output>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=survey-builder page react steps="click #save | print #notice | fill #name Ren | select #mode Remote | click #save | print output | fill #name Nora | print output | click #reset | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Workshop Survey Builder</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Enter a name
Ren: Remote
Ren: Remote
No submission
```
