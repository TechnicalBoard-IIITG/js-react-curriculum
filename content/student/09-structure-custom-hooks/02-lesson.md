# 3. Extract Custom Hooks with a Small Contract

A custom Hook names reusable stateful logic. Two components calling it create two independent instances. Lift the state or use Context when those components need shared data. Keep the Hook's inputs and outputs focused on the behavior its callers need.

## Syntax and worked example



```js file="src/hooks/useToggle.js" bundle=lesson093
import { useState } from "react";
export function useToggle(initial = false) {
  const [active, setActive] = useState(initial);
  return [active, () => setActive(value => !value)];
}
```

```jsx file="src/main.jsx" bundle=lesson093
import { createRoot } from "react-dom/client";
import { useToggle } from "./hooks/useToggle.js";
function Disclosure({ name, initial }) {
  const [open, toggle] = useToggle(initial);
  return <section>
    <button id={name} aria-expanded={open} onClick={toggle}>{name}</button>
    {open && <p>{name} details</p>}
  </section>;
}
function App() {
  return <main><Disclosure name="Travel" /><Disclosure name="Venue" initial />
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson093 page react steps="print main | click #Travel | print main | click #Venue | print main"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Extract Custom Hooks with a Small Contract</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Travel / Venue /  / Venue details
Travel /  / Travel details /  / Venue /  / Venue details
Travel /  / Travel details /  / Venue
```

## Walk through the example

- useToggle creates a state slot from its optional initial Boolean. Its returned callback inverts the pending state.
- Each Disclosure calls the hook once, passes its value to aria-expanded, and only renders details when open.
- The two Disclosure elements have independent state slots. Clicking Travel changes its slot only.

## Function deep dives

- `useToggle(initial = false)` returns an array of a Boolean and a no-argument toggler. The toggler schedules an update and returns undefined. Later changes to initial do not reset a mounted instance.
- An event handler closure can call setters returned from a Hook. Call the Hook during rendering at the top level of a component or another Hook.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Mount | Travel false, Venue true | Venue details only |
| Click Travel | Travel true, Venue true | Both details |
| Click Venue | Travel true, Venue false | Travel details only |

## Common mistakes in custom hooks

```jsx bad
const onClick = () => useToggle(false);
const [open] = reusableToggle();
const shared = useToggle();
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Call a hook from a click handler | React reports an invalid hook call. | Find the call site and move the hook to the component body. |
| Rename hook `reusableToggle` and call it from arbitrary code | The name hides its React dependency and breaks hook lint conventions. | Use a use-prefixed name and only call from React components or other hooks. |
| Put one hook call at module scope to share it | There is no component render context. | Lift state to a common parent or define a provider. |
