---
number: 05
title: React Fundamentals and Components
subtitle: Build a view from JavaScript data with JSX, function components, props, and composition
track: react
time: 26 to 30 hours for the core path
edition: Student edition
goals:
  - Build and run a Vite React project from a blank folder
  - Turn objects and arrays into reusable components
  - Explain and debug what React renders for a given input
---

# 1. Study Guide

This sheet assumes you can write functions, use imports and array methods, and recognise HTML semantics. Make a fresh project and keep the browser console and terminal side by side. Each example asks you to predict the rendered result before you check it.

## Learning objectives

- Explain which work belongs to React, React DOM, Vite, and the browser.
- Mount a function component and trace values from a data object into the DOM.
- Pass props and children, use safe defaults, and preserve stable list identity.
- Compare three strategies for deciding what is visible and diagnose common build and render errors.

| Work | Plan | Evidence |
|---|---|---|
| Study and type sections 2 to 12 | 9 to 10 hours | Run examples, collect mistakes, explain the traces aloud |
| Exercise sets A to E | 6 to 7 hours | Record predictions before running and explain each fix |
| Core projects 1 to 3 | 10 to 11 hours | Demonstrate acceptance cases on fixtures |
| Revision | 1 to 2 hours | Rebuild a component from memory |
| Optional projects 4 and 5 | 8 to 12 extra hours | Verify layout, semantics, and empty cases |

These are planning estimates. If setup takes longer, continue the study guide after the first project runs and adjust your schedule.

# 2. What React Does

In Sheet 03 you found DOM nodes and changed them. React gives you another way to express the same intent. Write a function that describes the view for given data. In the browser, React DOM applies the resulting description to real DOM nodes. A component can run repeatedly, so calculate its result from its inputs and leave external mutations out of the calculation.

| Layer | Example of its job |
|---|---|
| JavaScript | Calculate the label from a string |
| JSX transform | Convert tag syntax to calls that create React elements |
| React | Evaluate the component tree and determine what UI it describes |
| React DOM | Mount or update elements in the browser's DOM |
| Browser | Apply CSS and make the link usable with a keyboard |
| Vite | Serve modules in development and bundle an app for deployment |

# 3. Set Up and Mount a Vite App

Use a supported Node.js release. The listings target React 19 and a Vite 8 workspace. Check the Vite guide under Documentation for its Node.js requirement before running the commands.

```bash
npm create vite@8 component-lab -- --template react
cd component-lab
npm install
npm run dev
```

Open the address the terminal prints. Replace the template's `index.html` and `src/main.jsx` with the files below. Press Ctrl+C in the terminal to stop the server. Use `npm run build` to produce deployable files in `dist/` and `npm run preview` to inspect that production build locally.

```jsx file="src/main.jsx" bundle=mount
import { createRoot } from "react-dom/client";
function App() {
  return <main><h1>Component lab</h1><p>First render</p></main>;
}
const node = document.getElementById("root");
if (!node) throw new Error("Expected a #root element in index.html");
const root = createRoot(node);
root.render(<App />);
```

```html file="index.html" bundle=mount page react steps="print main"
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Component lab</title></head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Component lab /  / First render
```

## Walk through each statement

- The import makes React DOM's browser-root function available.
- The function declaration defines `App`. Its return expression describes a main landmark with a title and a paragraph.
- The DOM lookup reads the element whose ID is `root`. The guard throws a targeted error when the expected markup is missing.
- `createRoot(node)` associates React with that element. `root.render(<App />)` requests a render of the component tree.
- In HTML the doctype enables standards mode, the language identifies English, and the head declares UTF-8 and the title. The body supplies the mount node and loads the entry as a module.

## Function deep dive

`createRoot(container, options?)` creates a React root for an existing DOM container, optionally with root configuration such as an error callback. It returns a root object. Call `root.render(reactNode)` to schedule its display. The method returns `undefined`. React evaluates the tree, commits DOM changes, and the browser can then display the change. DOM reads immediately after the call can still see old content. Create one root per container and reuse that root during the life of the application. If you need to remove an independent widget from a page entirely, `root.unmount()` cleans up React's ownership of the container.

| Step | Input | Result |
|---|---|---|
| Find the mount node | ID `root` | Existing empty div |
| Create a root | That div | A root object |
| Request render | `<App />` | React can evaluate `App` |
| Commit | Returned main element | Heading and paragraph inside the div |

## Common mistakes with setup

```jsx bad
const node = document.getElementById("#root");
root.render(App);
root.render(<App />);
console.log(node.textContent);
```

| Wrong code | Why and symptom | Diagnose and fix |
|---|---|---|
| `getElementById("#root")` | The hash belongs to CSS selectors. The lookup yields null. | Evaluate the lookup in DevTools. Use `getElementById("root")` or `querySelector("#root")`. |
| `root.render(App)` | The function itself is the child. No component element was passed. | Inspect the argument. Use `root.render(<App />)` so React calls the component. |
| Reading the node immediately after `render` | Scheduling a render can return before the DOM commit. The text may be empty or stale. | Inspect the Elements panel after the commit. For browser tests, wait for the expected element. |

If Vite commands fail before the app loads, run `node --version` and check the Node requirement. Run `npm run` in the folder containing the project's `package.json` to verify the available scripts.
