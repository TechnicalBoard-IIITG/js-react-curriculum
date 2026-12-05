# 4. Production Portfolio Card

The same source has a local Vite preview and a deployable output. Relative base works for this single-page document with ordinary fragment links. Copy the workflow into a repository only after generating and committing package-lock.json. The GitHub Pages job requires Pages to use GitHub Actions as its source and is provided for the learner's repository.

```json file="package.json" bundle=release-card
{
  "name": "release-card-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```js file="vite.config.js" bundle=release-card
import { defineConfig } from "vite";
export default defineConfig({ base: "./" });
```

```css file="src/assets/card.css" bundle=release-card
main { max-width: 48rem; margin: 2rem auto; padding-inline: 1rem; }
article { border: 2px solid #0e7490; padding: 1rem; }
```

```yaml file=".github/workflows/deploy.yml" bundle=release-card
name: Publish portfolio
on:
  workflow_dispatch:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: portfolio-pages
  cancel-in-progress: false
jobs:
  publish:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.site.outputs.page_url }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: "24"
          cache: "npm"
      - run: npm ci
      - run: npm run build
      - uses: actions/configure-pages@v6
      - uses: actions/upload-pages-artifact@v5
        with:
          path: dist
      - uses: actions/deploy-pages@v5
        id: site
```

```text file="README.md" bundle=release-card
# Portfolio demo

Requires Node 24 and npm. Run npm install the first time to create the lockfile.
Commit the lockfile. Run npm ci for a clean install once the lockfile exists.
Use npm run dev while editing. Use npm run build and npm run preview to check dist.

Try the Projects link and check that the project card keeps its border.
For GitHub Pages, set Pages Source to GitHub Actions, then run the workflow.
Verify the hosted URL in a fresh browser after the Pages job succeeds.
This project uses local fixtures and has no backend or browser credentials.
```

```jsx file="src/main.jsx" bundle=release-card
import { createRoot } from "react-dom/client";
import "./assets/card.css";
function App() {
  return <main><h1>Portfolio demo</h1><a href="#projects">Projects</a>
    <section id="projects"><h2>Projects</h2>
      <article><h3>Workshop planner</h3><p>Local data and keyboard controls.</p>
      </article>
    </section>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=release-card page react steps="print h1 | click a | eval location.hash | print h3 | eval getComputedStyle(document.querySelector('article')).borderTopWidth"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Production Portfolio Card</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Portfolio demo
#projects
Workshop planner
2px
```
