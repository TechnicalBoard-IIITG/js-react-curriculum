# 3. Fetch, Response States and Cancellation

A network view needs a state for loading, success and failure. Empty results are a successful response with a different presentation. When a filter changes, cancel yesterday's request and ignore a response that belongs to old inputs. Browser API calls in this example target the Sheet 04 mock, so the network behavior and sample data are reproducible.

## Syntax and worked example

Start the Sheet 04 `mock-server.mjs` with Node before trying the network cases. To work offline with no mock server, try Use offline data. The base URL is public configuration. Keep authentication secrets on a backend.


```jsx file="src/main.jsx" bundle=todo07
import { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
const server = "http://localhost:3001";
const offline = [{ id: 101, title: "Offline reading", completed: false }];
function App() {
  const [path, setPath] = useState("/todos");
  const [result, setResult] = useState({ kind: "loading", rows: [] });
  useEffect(() => {
    if (path === "offline") {
      setResult({ kind: "ready", rows: offline });
      return;
    }
    const controller = new AbortController();
    let current = true;
    setResult({ kind: "loading", rows: [] });
    async function load() {
      try {
        const response = await fetch(server + path, { signal: controller.signal });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const rows = await response.json();
        if (current) setResult({ kind: "ready", rows });
      } catch (error) {
        if (current && error.name !== "AbortError") {
          setResult({ kind: "error", message: error.message });
        }
      }
    }
    load();
    return () => {
      current = false;
      controller.abort();
    };
  }, [path]);
  return <main>
    <button id="fail" onClick={() => setPath("/missing")}>Try error</button>
    <button id="local" onClick={() => setPath("offline")}>Use offline data</button>
    {result.kind === "loading" && <p role="status">Loading</p>}
    {result.kind === "error" && <p role="alert">{result.message}</p>}
    {result.kind === "ready" && (result.rows.length ? <ul>
      {result.rows.map(row => <li key={row.id}>{row.title}</li>)}
    </ul> : <p>No tasks</p>)}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=todo07 page react mock steps="print ul | click #fail | print [role=alert] | click #local | print ul"
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Task service</title></head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Buy milk / Write report / Call Asha
Failed to load resource: the server responded with a status of 404 (Not Found)
HTTP 404
Offline reading
```

## Walk through the example

- The two state slots store the source choice and the current result. The offline branch publishes a frozen sample view and returns without issuing a request.
- The online branch creates a controller and a validity flag. It clears prior data, starts an asynchronous fetch, checks the HTTP status and parses the JSON body.
- Only the still-current request can publish rows or an error. Cleanup invalidates that request and signals cancellation. The view selects loading, alert, empty or list content.

## Function deep dives

- `fetch(url, options)` returns a promise for a Response. HTTP errors usually fulfil with `ok` false. Network errors and aborts reject. Pass a signal through options. `response.json()` returns a promise for parsed data and rejects invalid JSON.
- `new AbortController()` creates an independent controller. Its `signal` is passed to fetch, and `abort()` signals cancellation and returns undefined. Use a fresh controller per request.
- The `current` Boolean guards publish operations even if a transport ignores cancellation or a callback is already waiting to run.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Mount | /todos | Loading, then three rows |
| Select Try error | /missing | Prior cleanup, then HTTP 404 |
| Select Use offline data | offline | One row: Offline reading |

## Common mistakes in request lifecycles

```js bad
const rows = await fetch(server + path);
setResult({ kind: "ready", rows });
fetch(server + path).then(r => r.json()).then(setRows);
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Treat a Response as the result array | Rendering tries to map a Response object. | Inspect the returned object and await `response.json()`. |
| Parse before checking status | Error JSON can be treated as rows. | Force a 404 and branch on `response.ok` first. |
| Publish every response | An old slow result can overwrite the newer screen. | Throttle a request and change the filter. Cancel and guard each result. |
