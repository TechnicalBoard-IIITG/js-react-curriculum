# 2. Route Matching and Navigation

A client router selects which view to render from the current URL and updates browser history as users move. BrowserRouter uses normal paths like /help. The initial HTTP request still has to reach the application. On a static host configure an HTML fallback for application routes, while keeping missing asset URLs as genuine errors.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson082
import { createRoot } from "react-dom/client";
import { BrowserRouter, NavLink, Route, Routes } from "react-router";
function App() {
  return <BrowserRouter>
    <nav aria-label="Primary">
      <NavLink id="home" end to="/">Home</NavLink>{" "}
      <NavLink id="help" to="/help">Help</NavLink>
    </nav>
    <main><Routes>
      <Route path="/" element={<h1>Campus home</h1>} />
      <Route path="/help" element={<h1>Help centre</h1>} />
      <Route path="*" element={<h1>Page not found</h1>} />
    </Routes></main>
  </BrowserRouter>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson082 page react spa steps="print h1 | click #help | eval location.pathname | print h1 | eval document.querySelector('#help').getAttribute('aria-current') | reload | print h1"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Route Matching and Navigation</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Campus home
/help
Help centre
page
Help centre
```

## Walk through the example

- BrowserRouter supplies routing state to its descendants. The nav uses two NavLinks, which become accessible anchors.
- Routes selects a matching branch for the current location. The wildcard is a fallback for unknown routes. The main landmark stays visible as the inner route changes.
- Clicking Help updates history and renders Help centre. Reload works because the test server serves the same HTML at that URL.

## Function deep dives

- `BrowserRouter` holds location and navigation state using browser history. Optional `basename` scopes its paths to a deployment subpath. A router provider must wrap any route hook.
- `Routes` matches the current location against its Route children. `Route` declares a path and an element; the declaration itself supplies configuration.
- `NavLink` accepts a target `to`, optional `end` and normal link content. It renders an anchor and supplies `aria-current=page` when active. `Link` is the simpler navigation component without active matching.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Load root path | / | Campus home |
| Click Help | /help | Help centre, active link |
| Reload | /help | Help centre after fallback returns HTML |

## Common mistakes in route declarations

```jsx bad
const wrongRoute = <Route path="/help" element={Help} />;
const nav = <a href="/help">Help</a>;
const unmatched = <Route path="/hep" element={<Help />} />;
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Use `element={Help}` | The declaration passes a function instead of an element. | Inspect the router's element prop. Pass `<Help />`. |
| Use a plain anchor for an internal route by accident | The browser starts a new document request and can reset in-memory state. | Check Network for document requests. Use `Link` or `NavLink` for internal client navigation. |
| Misspell the route path | The link lands on the fallback screen. | Compare the location and route declaration. Use shared constants for repeated targets where helpful. |
