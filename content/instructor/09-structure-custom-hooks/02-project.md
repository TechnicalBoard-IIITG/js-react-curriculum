# 3. Independent Draft Fields

A hook owns draft and reset logic, while each caller controls rendering. Starting a second instance with its own initial value makes the independence visible.

```json file="package.json" bundle=independent-drafts
{
  "name": "independent-drafts-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```js file="src/hooks/useDraft.js" bundle=independent-drafts
import { useState } from "react";
export function useDraft(initial) {
  const [value, setValue] = useState(initial);
  return { value, setValue, reset: () => setValue(initial) };
}
```

```jsx file="src/main.jsx" bundle=independent-drafts
import { createRoot } from "react-dom/client";
import { useDraft } from "./hooks/useDraft.js";
function Field({ id, label, initial }) {
  const draft = useDraft(initial);
  return <section>
    <label htmlFor={id}>{label}</label>
    <input id={id} value={draft.value} onChange={e => draft.setValue(e.target.value)} />
    <button id={`${id}-reset`} onClick={draft.reset}>Reset {label}</button>
    <output id={`${id}-text`}>{draft.value}</output>
  </section>;
}
createRoot(document.getElementById("root")).render(<main><h1>Edit note</h1>
  <Field id="title" label="Title" initial="Workshop" />
  <Field id="subtitle" label="Subtitle" initial="Notes" />
</main>);
```

```html file="index.html" bundle=independent-drafts page react steps="fill #title React | print #title-text | print #subtitle-text | click #title-reset | print #title-text"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Independent Draft Fields</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
React
Notes
Workshop
```
