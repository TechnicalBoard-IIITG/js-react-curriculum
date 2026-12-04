# 3. Campus Feed Reader

Use a bundled data fixture so both Vite and the test browser can reproduce each outcome. A fixed missing endpoint is an intentional error case. The bundled fallback remains available after a failed fetch.

```json file="package.json" bundle=campus-feed
{
  "name": "campus-feed-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```json file="public/feed.json" bundle=campus-feed
[
  {"id":"robotics","title":"Robotics"},
  {"id":"film","title":"Film night"}
]
```

```jsx file="src/main.jsx" bundle=campus-feed
import { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";

const offline = [{ id: "offline", title: "Offline notices" }];
function App() {
  const [source, setSource] = useState("feed");
  const [view, setView] = useState({ status: "loading" });
  useEffect(() => {
    if (source === "offline") return;
    const controller = new AbortController();
    const url = source === "feed" ? "/feed.json" : "/does-not-exist.json";
    setView({ status: "loading" });
    fetch(url, {
      signal: controller.signal, headers: { Accept: "application/json" },
    }).then(async response => {
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();
      if (!controller.signal.aborted) setView({ status: "ready", data });
    }).catch(error => {
      if (!controller.signal.aborted) setView({ status: "error", error });
    });
    return () => controller.abort();
  }, [source]);
  const current = source === "offline" ? { status: "ready", data: offline } : view;
  return <main><h1>Campus feed</h1>
    <button id="error" onClick={() => setSource("error")}>Try failure</button>
    <button id="local" onClick={() => setSource("offline")}>Use offline</button>
    {current.status === "loading" && <p role="status">Loading</p>}
    {current.status === "error" && <p role="alert">{current.error.message}</p>}
    {current.status === "ready" && <ul>{current.data.map(row => (
      <li key={row.id}>{row.title}</li>
    ))}</ul>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=campus-feed page react steps="print ul | click #error | print [role=alert] | click #local | print ul"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Campus Feed Reader</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Robotics / Film night
Failed to load resource: the server responded with a status of 404 (Not Found)
HTTP 404
Offline notices
```
