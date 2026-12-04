# 2. Campus Guide

Use persistent navigation with route views. The active destination is visible through NavLink's aria-current, and each page has a unique heading for verification.

```json file="package.json" bundle=campus-guide
{
  "name": "campus-guide-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5",
    "react-router": "7.18.7"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=campus-guide
import { createRoot } from "react-dom/client";
import { BrowserRouter, NavLink, Route, Routes } from "react-router";
function App() {
  return <BrowserRouter>
    <nav aria-label="Campus guide">
      <NavLink to="/" end>Home</NavLink>{" "}
      <NavLink to="/visit" id="visit">Visit</NavLink>
    </nav>
    <main><Routes>
      <Route path="/" element={<h1>Welcome</h1>} />
      <Route path="/visit" element={<h1>Lab visits</h1>} />
      <Route path="*" element={<h1>Page not found</h1>} />
    </Routes></main>
  </BrowserRouter>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=campus-guide page react spa steps="print h1 | click #visit | print h1 | reload | print h1 | eval document.querySelector('[aria-current=page]').textContent"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Campus Guide</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Welcome
Lab visits
Lab visits
Visit
```
