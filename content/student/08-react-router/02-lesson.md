# 3. Nested Layouts, Parameters and Missing Records

A route branch can combine a shared layout and one child page. The layout renders an Outlet where the child appears. A dynamic segment such as :id captures a piece of the URL. Resolve it against your data and provide a meaningful missing-record view even when the route pattern matched.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson083
import { createRoot } from "react-dom/client";
import {
  BrowserRouter, Link, Outlet, Route, Routes, useParams,
} from "react-router";
const labs = [{ id: "react", name: "React lab" }];
function Layout() {
  return <main>
    <h1>Workshops</h1>
    <Link id="react" to="react">React</Link>{" "}
    <Link id="missing" to="unknown">Unknown</Link>
    <Outlet />
  </main>;
}
function Detail() {
  const { id } = useParams();
  const lab = labs.find(row => row.id === id);
  return <h2>{lab ? lab.name : "Workshop missing"}</h2>;
}
function App() {
  return <BrowserRouter><Routes>
    <Route path="/" element={<Layout />}>
      <Route index element={<h2>Choose a workshop</h2>} />
      <Route path=":id" element={<Detail />} />
    </Route>
    <Route path="*" element={<h1>Page not found</h1>} />
  </Routes></BrowserRouter>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson083 page react spa steps="print h2 | click #react | print h2 | reload | print h2 | click #missing | print h2"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Nested Layouts, Parameters and Missing Records</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Choose a workshop
React lab
React lab
Workshop missing
```

## Walk through the example

- Layout provides a persistent heading and relative links. Outlet renders the current child of the parent route.
- Detail reads the dynamic ID and looks up a known fixture. It turns a missing fixture into a separate message.
- The index route fills the layout at its exact path. The dynamic child inherits the parent layout. A URL outside that branch reaches the wildcard.

## Function deep dives

- `useParams()` takes no arguments and returns the matched parameter object. Values are strings when present. Keep ID format consistent when looking up records.
- `Outlet` returns the rendered child route or null when no child matches. Place it inside the parent layout in a logical reading order.
- `find(predicate)` scans rows in order and returns the first passing row or undefined. Make the missing condition observable.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Visit / | Index route | Choose a workshop |
| Visit /react | id equals react | React lab |
| Reload /react | Server returns app HTML | React lab |
| Visit /unknown | id equals unknown | Workshop missing |

## Common mistakes in nested route matching

```jsx bad
const hidden = <main><h1>Workshops</h1></main>;
const record = labs.find(row => row.id === Number(id));
const always = <Route index path=":id" element={<Detail />} />;
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Forget `Outlet` in the layout | The URL changes but the child content never appears. | Check the layout component rather than rewriting the route table. Add Outlet. |
| Convert the string parameter to number for string IDs | The fixture lookup fails for react. | Log the value and type, then match the stored data contract. |
| Combine an index route with a dynamic segment | The intended default child and parameter match are different roles. | Declare a separate index route and a separate relative :id child. |
