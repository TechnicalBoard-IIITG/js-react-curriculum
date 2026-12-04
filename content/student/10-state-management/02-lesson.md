# 3. Model State Transitions with a Reducer

A reducer is a pure function that decides the next state from the current state and an action. Use it when a feature has several related transitions worth naming, such as adding an item, toggling it, or resetting the feature. An event describes what happened. The reducer applies the rules.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson103
import { useReducer } from "react";
import { createRoot } from "react-dom/client";
const initial = { booked: 0, limit: 2 };
function reduce(state, action) {
  switch (action.type) {
    case "reserve":
      return state.booked < state.limit ? { ...state, booked: state.booked + 1 }
        : state;
    case "release":
      return state.booked > 0 ? { ...state, booked: state.booked - 1 } : state;
    case "reset":
      return initial;
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}
function App() {
  const [state, dispatch] = useReducer(reduce, initial);
  return <main>
    <output>{state.booked} / {state.limit}</output>
    <button id="reserve" onClick={() => dispatch({ type: "reserve" })}>Reserve</button>
    <button id="release" onClick={() => dispatch({ type: "release" })}>Release</button>
    <button id="reset" onClick={() => dispatch({ type: "reset" })}>Reset</button>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson103 page react steps="print output | click #reserve | click #reserve | click #reserve | print output | click #release | print output | click #reset | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Model State Transitions with a Reducer</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
0 / 2
2 / 2
1 / 2
0 / 2
```

## Walk through the example

- The initial value keeps current booking and limit together. A switch handles three named action types.
- Reserve and release create an object only when the transition changes a value. Reset returns the valid initial object. Unknown action types fail explicitly in this example.
- The component reads the state snapshot and sends action objects from click handlers.

## Function deep dives

- `useReducer(reducer, initialArg, init?)` returns the current state and a dispatch function. If init is provided, React calls it with the initial argument to calculate initial state. The reducer receives state and action and returns the next state.
- `dispatch(action)` queues a transition and returns undefined. React may call reducer or initialiser twice during development StrictMode, so computation should be pure and free of writes or random generation.
- Return the old object for deliberate no-ops to let React skip unnecessary work. Return complete new state objects for changes.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Mount | initial | 0 / 2 |
| Reserve three times | 0 -> 1 -> 2 -> 2 | 2 / 2 |
| Release | 2 -> 1 | 1 / 2 |
| Reset | initial | 0 / 2 |

## Common mistakes in reducer transitions

```jsx bad
state.booked++;
return state;
const next = { booked: state.booked + 1 };
const action = { kind: "reserve" };
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Mutate and return state | The same reference is reused and the old snapshot is corrupted. | Freeze the input when testing. Return a copied object. |
| Return only a patched field | The limit disappears and the boundary check can fail. | Assert the complete next-state shape. Spread preserved fields. |
| Dispatch with kind instead of type | The reducer receives undefined for action.type and throws. | Read the action log. Standardise and test the action contract. |
