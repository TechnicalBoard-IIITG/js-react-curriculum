# 4. Query Parameters and Programmatic Navigation

A shareable filter belongs in the URL when the user should be able to bookmark or revisit it. A query string is independent of the path. Read one parameter with useSearchParams. Use explicit links for visible choices and programmatic navigation after an action such as a successful local form submission.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson084
import { createRoot } from "react-dom/client";
import {
  BrowserRouter, Route, Routes, useNavigate, useSearchParams,
} from "react-router";
function Form() {
  const navigate = useNavigate();
  function submit(event) {
    event.preventDefault();
    const term = new FormData(event.currentTarget).get("q").trim();
    const search = new URLSearchParams({ q: term }).toString();
    navigate({ pathname: "/browse", search });
  }
  return <form onSubmit={submit}>
    <label>Topic <input id="q" name="q" /></label><button>Search</button>
  </form>;
}
function Browse() {
  const [params, setParams] = useSearchParams();
  const q = params.get("q") || "All";
  return <main><h1>Showing {q}</h1>
    <button onClick={() => setParams({})}>Clear search</button>
  </main>;
}
createRoot(document.getElementById("root")).render(<BrowserRouter><Routes>
  <Route path="/" element={<Form />} />
  <Route path="/browse" element={<Browse />} />
</Routes></BrowserRouter>);
```

```html file="index.html" bundle=lesson084 page react spa steps="fill #q UI Basics | press #q Enter | print h1 | eval new URLSearchParams(location.search).get('q') | reload | print h1 | click button | print h1"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Query Parameters and Programmatic Navigation</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Showing UI Basics
UI Basics
Showing UI Basics
Showing All
```

## Walk through the example

- The form collects its named field with FormData at submit time. The handler prevents browser submission, trims the value and encodes it with URLSearchParams.
- Navigate changes location to the browse path and encoded search. Browse reads the current query and falls back to All when missing or empty.
- The Clear search button sets new parameters and causes another navigation. Reloading the old search reproduces the same filter from the URL.

## Function deep dives

- `useNavigate()` provides a navigate function. In declarative mode, call it with a path string or location parts and optional options. `replace: true` replaces the current history entry instead of pushing one.
- `useSearchParams()` returns a URLSearchParams object and setter. The setter accepts new values and navigates. Avoid mutating the existing object without a setter call.
- `URLSearchParams` accepts text, key-value entries, or an object of string values. `get(name)` returns the first string value or null. `toString()` returns encoded text without a leading question mark.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Form submit | UI Basics | /browse with q encoded |
| Browse | params.get returns UI Basics | Showing UI Basics |
| Reload | Same query | Showing UI Basics |
| Clear | Empty query | Showing All |

## Common mistakes in URL-driven state

```jsx bad
params.set("q", "new");
navigate("/browse?q=" + term);
const label = params.get("Q");
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Mutate current search params directly | The browser address and displayed state can drift. | Inspect the address after the mutation. Call the setter with a replacement. |
| Concatenate raw input | Ampersands or hashes can change parsing. | Test a compound term with ampersands. Encode it using URLSearchParams. |
| Read `Q` instead of `q` | The requested param is absent and the default appears. | Inspect the exact parameter names in the URL. |
