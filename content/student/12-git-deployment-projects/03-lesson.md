# 4. Build, Publish and Verify a Static React App

Vite's dev server is a development tool. Deploy the production build generated under dist. A separate preview lets you see the production asset paths on your machine. A project deployed under a repository subpath needs a matching Vite base, and BrowserRouter deployments must support HTML fallback for deep URLs. GitHub Pages project sites without a rewrite can use React Router 7 HashRouter or simple links.

## Syntax and worked example

Give a static host the build command and output directory. For GitHub Pages choose GitHub Actions as the Pages source and follow the Vite guide for its workflow. For project sites at a path like /workshop-demo/, configure `base: "/workshop-demo/"` in vite.config.js. For a site at the origin root, use `base: "/"`. Use the same prefix in BrowserRouter's basename on hosts with supported fallback. A Vite relative base can be convenient for a single standalone page.

```bash
npm ci
npm run build
npm run preview
```

Commit package-lock.json first. npm ci uses the committed lock and fails when it disagrees with package.json. Open the address printed by preview and verify headings, links, and dynamic content. Repeat on the deployed URL after the workflow succeeds.

```css file="src/assets/release.css" bundle=lesson124
.checks { border-left: 3px solid #0e7490; padding-inline-start: 1rem; }
```

```jsx file="src/main.jsx" bundle=lesson124
import { createRoot } from "react-dom/client";
import "./assets/release.css";
const checks = ["Page loads", "Assets resolve", "Keyboard works"];
function App() {
  return <main>
    <h1>Release smoke test</h1>
    <a href="#checks">Jump to checks</a>
    <section id="checks" className="checks">
      <h2>Release checks</h2>
      <ul>{checks.map(check => <li key={check}>{check}</li>)}</ul>
    </section>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson124 page react steps="print h1 | click a | eval location.hash | print ul | eval getComputedStyle(document.querySelector('section')).borderLeftWidth"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Build, Publish and Verify a Static React App</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Release smoke test
#checks
Page loads / Assets resolve / Keyboard works
3px
```

## Walk through the example

- The entry imports React's browser root and a CSS asset. The list data is fixed so the rendered acceptance outcomes are easy to repeat.
- App supplies one main landmark and a working anchor target. The section renders the three documented checks, each as a list item.
- When the app is built, Vite bundles the CSS and JS and points the HTML at generated assets. Verify the target hash and CSS styling from the preview or deployed site.

## Function deep dives

- `npm ci` installs the versions in the lockfile into a clean dependency tree, requires a lockfile and exits when it disagrees with the manifest.
- `vite build` transforms and bundles modules into static release files. The `base` setting controls public asset URL prefixes. `vite preview` serves that output locally for a smoke check.
- `location.hash` reads the URL fragment including its leading #. A fragment identifies a document destination and is not sent to the server as the request path.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Open smoke page | Production build or harness | Release smoke test |
| Follow Jump to checks | Anchor fragment | URL ends in #checks |
| Read checklist | Three data records | Page loads, Assets resolve, Keyboard works |
| Inspect computed CSS | Bundled rule | 3px border |

## Common mistakes in deployment and release verification

```bash bad
npm run dev
npm run build -- --base=/
git add .env
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Deploy the development server output | Static hosts expect built files and a stable asset graph. | Check the host's published folder. Deploy dist from a production build. |
| Use root asset paths for a project subpath | CSS and JS requests can fail with 404s. | Inspect Network on the deployed URL, correct Vite base, rebuild and redeploy. |
| Commit an env file containing credentials | History retains the value and browser-prefixed keys can ship to clients. | Use a dummy .env.example, keep credentials on a server, and rotate any exposed value. |
