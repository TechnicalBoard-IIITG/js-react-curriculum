# 6. Independent Workshop Planner

The planner delivers one useful task: a learner can search the local sample schedule and keep a short shortlist during the visit. Notes in the README describe how to run and assess the initial scope. Later persistence and routing are independent extensions.

```json file="package.json" bundle=workshop-planner
{
  "name": "workshop-planner-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```text file="README.md" bundle=workshop-planner
# Workshop planner

Run with Node 24: npm install, then npm run dev.
To inspect production output use npm run build and npm run preview.

Type Design and choose Add next to Design Lab. Search for none and confirm
that Design Lab remains in Shortlist. Remove it and confirm the empty message.
Use Tab to reach the search and action buttons.
The sample list is fixed and the shortlist only lasts while this page is open.
```

```jsx file="src/main.jsx" bundle=workshop-planner
import { useState } from "react";
import { createRoot } from "react-dom/client";
const data = [
  { id: "design", title: "Design Lab" }, { id: "testing", title: "Testing Clinic" },
];
function App() {
  const [query, setQuery] = useState("");
  const [saved, setSaved] = useState([]);
  const matches = data.filter(row =>
    row.title.toLowerCase().includes(query.trim().toLowerCase()));
  function toggle(id) {
    setSaved(previous => previous.includes(id)
      ? previous.filter(value => value !== id) : [...previous, id]);
  }
  const shortlist = data.filter(row => saved.includes(row.id));
  return <main><h1>Workshop planner</h1>
    <label>Search <input id="query" value={query}
      onChange={e => setQuery(e.target.value)} /></label>
    <section id="schedule"><h2>Schedule</h2>
      {matches.length ? <ul>{matches.map(row => <li key={row.id}>
        {row.title} <button onClick={() => toggle(row.id)}>
          {saved.includes(row.id) ? "Remove" : "Add"} {row.title}
        </button>
      </li>)}</ul> : <p>No workshops match</p>}
    </section>
    <section id="saved"><h2>Shortlist</h2>
      {shortlist.length ? <ul>{shortlist.map(row => <li key={row.id}>
        {row.title} <button onClick={() => toggle(row.id)}>Remove</button>
      </li>)}</ul> : <p>Shortlist is empty</p>}
    </section>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=workshop-planner page react steps="fill #query Design | click #schedule button | print #saved li | fill #query none | print #schedule p | print #saved li | click #saved button | print #saved p"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Independent Workshop Planner</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Design Lab Remove
No workshops match
Design Lab Remove
Shortlist is empty
```
