# 6. Public Feed Configuration

Default to a bundled fixture when a public endpoint is missing. Pass the request implementation explicitly so a test can exercise the configured branch with no hosted API. A failed configured source remains visible.

```json file="package.json" bundle=source-switch
{
  "name": "source-switch-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```js file="src/services/clubs.js" bundle=source-switch
export async function getClubs({ endpoint, request = fetch }) {
  if (!endpoint) return [{ id: 1, title: "Practice club" }];
  const response = await request(endpoint);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const rows = await response.json();
  if (!Array.isArray(rows)) throw new Error("Expected clubs");
  return rows;
}
```

```text file=".env.example" bundle=source-switch
VITE_CLUB_FEED=
```

```jsx file="src/main.jsx" bundle=source-switch
import { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
import { getClubs } from "./services/clubs.js";
const sample = new URLSearchParams(location.search).get("fixture");
const endpoint = sample ? "/demo" : import.meta.env?.VITE_CLUB_FEED;
const request = sample === "error" ? async () => ({ ok: false, status: 503 })
  : sample ? async () => ({
    ok: true, json: async () => [{ id: 2, title: "Design club" }],
  }) : fetch;
function App() {
  const [view, setView] = useState({ status: "loading" });
  useEffect(() => {
    let current = true;
    getClubs({ endpoint, request }).then(rows => {
      if (current) setView({ status: "ready", rows });
    }).catch(error => {
      if (current) setView({ status: "error", message: error.message });
    });
    return () => { current = false; };
  }, []);
  return <main><h1>Club feed</h1>
    <a id="sample" href="?fixture=ok">Sample source</a>{" "}
    <a id="failure" href="?fixture=error">Sample failure</a>
    {view.status === "loading" && <p>Loading</p>}
    {view.status === "error" && <p role="alert">{view.message}</p>}
    {view.status === "ready" && <ul>{view.rows.map(row => (
      <li key={row.id}>{row.title}</li>
    ))}</ul>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=source-switch page react steps="print ul | click #sample | print ul | click #failure | print [role=alert]"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Public Feed Configuration</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Practice club
Design club
HTTP 503
```
