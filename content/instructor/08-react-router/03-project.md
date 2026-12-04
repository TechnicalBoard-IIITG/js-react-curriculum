# 4. Nested Member Area

The parent layout owns persistent navigation and an Outlet. Relative child paths keep layout links aligned with the route branch. An index route supplies the overview at the base path.

```json file="package.json" bundle=member-area
{
  "name": "member-area-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5",
    "react-router": "7.18.7"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=member-area
import { createRoot } from "react-dom/client";
import { BrowserRouter, Link, Outlet, Route, Routes } from "react-router";
function Layout() {
  return <main><h1>Member area</h1>
    <nav aria-label="Members">
      <Link id="index" to=".">Overview</Link>{" "}
      <Link id="contact" to="contact">Contact</Link>
    </nav>
    <Outlet />
  </main>;
}
createRoot(document.getElementById("root")).render(<BrowserRouter><Routes>
  <Route path="/" element={<Layout />}>
    <Route index element={<h2>Overview</h2>} />
    <Route path="contact" element={<h2>Member contact</h2>} />
  </Route>
</Routes></BrowserRouter>);
```

```html file="index.html" bundle=member-area page react spa steps="print h2 | click #contact | print h1 | print h2 | reload | print h2 | click #index | print h2"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Nested Member Area</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Overview
Member area
Member contact
Member contact
Overview
```
