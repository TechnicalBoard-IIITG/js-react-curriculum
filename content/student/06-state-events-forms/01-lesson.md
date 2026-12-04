# 2. State, Snapshots and Update Queues

Props are supplied by a caller. State is information React retains for a component across renders, such as the current count. Each evaluation sees a snapshot. Calling a setter requests a future render and leaves this handler's bindings as they were. When several updates depend on previous values, queue updater functions so each receives the preceding result.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson062
import { StrictMode, useState } from "react";
import { createRoot } from "react-dom/client";
function Counter() {
  const [count, setCount] = useState(0);
  function addTwo() {
    console.log("handler snapshot", count);
    setCount(previous => previous + 1);
    setCount(previous => previous + 1);
  }
  return <main>
    <output>{count}</output>
    <button onClick={addTwo}>Add two</button>
  </main>;
}
createRoot(document.getElementById("root")).render(
  <StrictMode><Counter /></StrictMode>
);
```

```html file="index.html" bundle=lesson062 page react steps="print output | click button | print output | click button | print output"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>State, Snapshots and Update Queues</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
0
handler snapshot 0
2
handler snapshot 2
4
```

## Walk through the example

- The imports provide StrictMode, the state hook and the browser mount API. Counter asks React to retain an initial numeric count.
- The handler reads the current render's value and queues two independent updater functions. The output displays the current count and the button passes the handler reference.
- The final expression mounts Counter under root-level StrictMode. Development React may call pure rendering or updater logic twice to detect impurities. The click handler still runs once per click.

## Function deep dives

- `useState(initialValue)` is a top-level Hook. It returns a pair of the current snapshot and its setter. A function initialiser receives no arguments and must return the initial value without side effects. An initial value passed on later renders does not reset mounted state.
- A setter accepts a replacement value or a pure updater with one argument, the pending state. It returns undefined. React queues updates and can batch them. React can skip a replacement if the result is identical under `Object.is`.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Mount | Initial 0 | Output 0 |
| First click | Snapshot 0, queue +1 then +1 | 1 then 2, output 2 |
| Second click | Snapshot 2, queue +1 then +1 | 3 then 4, output 4 |

## Common mistakes in state updates

```jsx bad
setCount(count + 1);
setCount(count + 1);
const discard = count++;
const runNow = <button onClick={setCount(5)}>Add</button>;
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Two replacements using `count + 1` | Both values are based on the same snapshot. The count rises by one. | Log the snapshot and queue functional updates. |
| `count++` | Attempting to assign to a const can throw. Even a mutable local has no state setter. | Read the assignment error and update via `setCount`. |
| `onClick={setCount(5)}` | The setter runs while rendering. Repeated renders can raise Too many re-renders. | Read the stack and pass a function such as `() => setCount(5)`. |
