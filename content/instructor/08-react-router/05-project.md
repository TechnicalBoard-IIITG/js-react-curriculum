# 6. Enrolment Navigation Flow

A valid form event programmatically opens confirmation. The confirmation uses a public workshop ID rather than storing personal information in the URL. Unknown paths render a reusable recovery view.

```json file="package.json" bundle=enrolment-flow
{
  "name": "enrolment-flow-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5",
    "react-router": "7.18.7"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=enrolment-flow
import { useState } from "react";
import { createRoot } from "react-dom/client";
import {
  BrowserRouter, Link, Route, Routes, useNavigate, useParams,
} from "react-router";
const workshops = new Map([["ux", "UX"], ["react", "React"]]);
function NotFound() {
  return <main><h1>Not found</h1><Link to="/">Go home</Link></main>;
}
function Enrol() {
  const [id, setId] = useState("");
  const [message, setMessage] = useState("");
  const navigate = useNavigate();
  function submit(event) {
    event.preventDefault();
    if (!workshops.has(id)) return setMessage("Select a workshop");
    navigate(`/confirmed/${id}`);
  }
  return <main><h1>Enrol</h1><form onSubmit={submit}>
    <label>Workshop <select id="course" value={id}
      onChange={e => setId(e.target.value)}>
      <option value="">Choose</option><option value="ux">UX</option>
      <option value="react">React</option>
    </select></label><button>Submit</button>
    <p role="status">{message}</p>
  </form><Link id="missing" to="/missing/route">Try unknown path</Link></main>;
}
function Confirm() {
  const { id } = useParams();
  return workshops.has(id) ? <main><h1>Enrolled in {workshops.get(id)}</h1></main>
    : <NotFound />;
}
createRoot(document.getElementById("root")).render(<BrowserRouter><Routes>
  <Route path="/" element={<Enrol />} />
  <Route path="/confirmed/:id" element={<Confirm />} />
  <Route path="*" element={<NotFound />} />
</Routes></BrowserRouter>);
```

```html file="index.html" bundle=enrolment-flow page react spa steps="click button | print p | select #course ux | click button | print h1 | back | click #missing | print h1"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Enrolment Navigation Flow</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Select a workshop
Enrolled in UX
Not found
```
