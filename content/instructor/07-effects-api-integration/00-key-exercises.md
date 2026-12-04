---
number: 07
title: Answer Key for React Effects and API Integration
subtitle: Exercise solutions and runnable reference implementations
track: instructor
kind: instructor
label: INSTRUCTOR ANSWER KEY - SHEET 07
time: Do not distribute to students
edition: Instructor edition
goals:
  - Check exercise reasoning against verified examples
  - Run each reference implementation against fixed inputs
---

# 1. Exercise Solutions

Grade against the observed outcomes and the student's explanation. The code and browser outputs printed here are checked by the build validator.

## Set A. Comprehension

The component synchronises title with an Effect. Submit is user-triggered, so a handler owns it. Derive the subtotal during render. Listing the captured dependency lets React clean up the old value's setup and register the new one.

## Set B. Output prediction

Setup A, cleanup A, setup A, cleanup A, setup B. The first cleanup and repeat setup are the development mount test.

## Set C. Implementation

Keep input responsive by setting draft immediately. Its Effect schedules an update of the normalised query and cancels the old timer during cleanup.

## Set D. Debugging

Track query and create a controller per run. The previous cleanup aborts its request. Check the signal before applying the result, even when an underlying routine ignores cancellation.

## Set E. Challenges

This reference uses a data URL for the fetch fixture, so it exercises Response parsing with fixed browser data. Render a dedicated message when the filtered array is empty.

## Checked browser fixture

```jsx file="src/main.jsx" bundle=key07 noemit
import { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
const data = ["UI lab", "Data lab", "Data clinic"];
const json = encodeURIComponent(JSON.stringify(data));
function App() {
  const [draft, setDraft] = useState("");
  const [query, setQuery] = useState("");
  const [list, setList] = useState([]);
  useEffect(() => {
    const timer = setTimeout(() => setQuery(draft.trim().toLowerCase()), 100);
    return () => clearTimeout(timer);
  }, [draft]);
  useEffect(() => {
    const controller = new AbortController();
    const url = "data:application/json," + json;
    fetch(url, { signal: controller.signal }).then(async response => {
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const all = await response.json();
      if (!controller.signal.aborted) {
        setList(all.filter(name => name.toLowerCase().includes(query)));
      }
    }).catch(error => {
      if (!controller.signal.aborted) console.log(error.message);
    });
    return () => controller.abort();
  }, [query]);
  return <main><label>Search <input id="q" value={draft}
    onChange={e => setDraft(e.target.value)} /></label>
    {list.length ? <ul>{list.map(name => <li key={name}>{name}</li>)}</ul>
      : <p>No matches</p>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=key07 noemit page react steps="print ul | fill #q ui | fill #q data | wait 150 | print ul | fill #q none | wait 150 | print p"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Effect exercise lab</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
UI lab / Data lab / Data clinic
Data lab / Data clinic
No matches
```
