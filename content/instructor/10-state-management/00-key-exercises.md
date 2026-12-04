---
number: 10
title: Answer Key for State Management and Application Patterns
subtitle: Exercise solutions and runnable reference implementations
track: instructor
kind: instructor
label: INSTRUCTOR ANSWER KEY - SHEET 10
time: Do not distribute to students
edition: Instructor edition
goals:
  - Check exercise reasoning against verified examples
  - Run each reference implementation against fixed inputs
---

# 1. Exercise Solutions

Grade against the observed outcomes and the student's explanation. The code and browser outputs printed here are checked by the build validator.

## Set A. Comprehension

Keep the note draft in its owning panel. Lift data for siblings to a common parent. A widely used contrast preference can live in a provider. The closest provider overrides a farther ancestor. Outside all providers React reads the context default.

## Set B. Output prediction

The increments go 2, 3, 3. The decrements go 2, 1, 0, 0.

## Set C. Implementation

Clamp inside the reducer using min for the limit and max for the floor. Each event dispatches a named action.

## Set D. Debugging

Create a new array with spread or map and keep the previous array unchanged. Put the write in an Effect, which can safely rerun with the same serialised data.

## Set E. Challenges

Provide one value holding the state and dispatcher. Separate readers and controls can subscribe to it without shadowing or duplicating state.

## Executed boundary transitions

```jsx file="src/main.jsx" bundle=key10 noemit
import { createContext, useContext, useReducer } from "react";
import { createRoot } from "react-dom/client";
const Counter = createContext(null);
function reducer(state, action) {
  if (action.type === "inc") return Math.min(3, state + 1);
  if (action.type === "dec") return Math.max(0, state - 1);
  return state;
}
function Label() {
  const { state } = useContext(Counter);
  return <output>{state}</output>;
}
function Controls() {
  const { send } = useContext(Counter);
  return <div>
    <button id="inc" onClick={() => send({ type: "inc" })}>Increment</button>
    <button id="dec" onClick={() => send({ type: "dec" })}>Decrement</button>
  </div>;
}
function App() {
  const [state, send] = useReducer(reducer, 1);
  return <Counter value={{ state, send }}><main>
    <Label /><Controls />
  </main></Counter>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=key10 noemit page react steps="print output | click #inc | click #inc | click #inc | print output | click #dec | click #dec | click #dec | click #dec | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Reducer exercise lab</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
1
3
0
```
