---
number: 09
title: Answer Key for Folder Structure, Custom Hooks, and Clean Code
subtitle: Exercise solutions and runnable reference implementations
track: instructor
kind: instructor
label: INSTRUCTOR ANSWER KEY - SHEET 09
time: Do not distribute to students
edition: Instructor edition
goals:
  - Check exercise reasoning against verified examples
  - Run each reference implementation against fixed inputs
---

# 1. Exercise Solutions

Grade against the observed outcomes and the student's explanation. The code and browser outputs printed here are checked by the build validator.

## Set A. Comprehension

A pure utility formats labels. The page assembles the screen. The hook manages the pending and completed request states, while a service checks the transport response. Browser JavaScript includes VITE_ values used by client code, so anyone with the app can read them.

## Set B. Output prediction

Monday gives Design lab and Untitled session. Tuesday gives No sessions. Closed gives Schedule closed.

## Set C. Implementation

Capture the initial argument in the returned reset callback and keep a state slot in each invocation. Each Field renders one independent instance.

## Set D. Debugging

Remove the page import from the service. Return a promise for rows or throw a typed error. The hook awaits the service and owns React state. The panel reads only the hook's public result.

## Set E. Challenges

An empty publicBase takes the fixture branch and returns Practice session. Inject a response with ok false and status 503 to verify the adapter reports HTTP 503 before trying to parse JSON.

## Executed hook example

```jsx file="src/main.jsx" bundle=key09 noemit
import { useState } from "react";
import { createRoot } from "react-dom/client";
function usePreference(initial) {
  const [value, setValue] = useState(initial);
  return { value, setValue, reset: () => setValue(initial) };
}
function Field({ id, label, initial }) {
  const { value, setValue, reset } = usePreference(initial);
  return <section>
    <label htmlFor={id}>{label}</label>
    <input id={id} value={value} onChange={e => setValue(e.target.value)} />
    <button onClick={reset}>Reset {label}</button>
    <output id={`${id}-text`}>{value}</output>
  </section>;
}
createRoot(document.getElementById("root")).render(<main>
  <Field id="a" label="First" initial="One" />
  <Field id="b" label="Second" initial="Two" />
</main>);
```

```html file="index.html" bundle=key09 noemit page react steps="fill #a Changed | print #a-text | print #b-text | click section:first-child>button | print #a-text"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Hook exercise lab</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Changed
Two
One
```
