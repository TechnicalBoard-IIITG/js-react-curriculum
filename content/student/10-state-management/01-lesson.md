# 2. Choose Local State, Props or Context

Use local state for a single view and lift state when a few nearby views share it. Context makes one value available to descendants that are far apart in a component tree. A provider owns what it supplies, and consumers read from the nearest matching provider. An explicit prop is still useful when it documents a component's inputs clearly.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson102
import { createContext, useContext, useState } from "react";
import { createRoot } from "react-dom/client";
const Density = createContext("comfortable");
function Readout({ id }) {
  const mode = useContext(Density);
  return <p id={id}>{mode}</p>;
}
function Toolbar() {
  return <header><Readout id="toolbar" /></header>;
}
function App() {
  const [mode, setMode] = useState("compact");
  return <main>
    <Density value={mode}>
      <Toolbar />
      <button onClick={() => setMode(v => v === "compact" ? "wide" : "compact")}>
        Change density
      </button>
      <Density value="preview"><Readout id="preview" /></Density>
    </Density>
    <Readout id="outside" />
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson102 page react steps="print #toolbar | print #preview | print #outside | click button | print #toolbar | print #preview | print #outside"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Choose Local State, Props or Context</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
compact
preview
comfortable
wide
preview
comfortable
```

## Walk through the example

- Density declares a context with a fallback. Readout reads it from the closest provider and displays one paragraph.
- Toolbar has no density props. App controls the outer provider using state and gives the nested preview its own value.
- A readout outside both providers sees the static fallback. Changing the outer provider updates Toolbar but leaves the overridden preview unchanged.

## Function deep dives

- `createContext(defaultValue)` returns a context object and should be called once outside components. With React 19 the context object itself can be rendered as a provider taking a `value` prop.
- `useContext(Context)` reads and subscribes to the closest ancestor provider for that context. If there is no provider, it returns the default. An explicit undefined value on a provider overrides the default.
- React compares old and new provider values with Object.is. Creating a fresh object on each parent render can update consumers even when its fields are unchanged. Measure before optimising and keep providers scoped.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Mount | Outer compact; nested preview | compact, preview, comfortable |
| Click change | Outer wide; nested preview | wide, preview, comfortable |

## Common mistakes in context wiring

```jsx bad
const density = useContext("Density");
const missingValue = <Density><Toolbar /></Density>;
const outside = <Toolbar value="compact" />;
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Pass a string to useContext | React expects the same context object supplied by the provider. | Trace the import and pass Density itself. |
| Declare the provider without value | Consumers read undefined, even if a default was defined. | Inspect the provider's props. Pass a value explicitly. |
| Assume a child prop changes a context read | Toolbar's nested read still uses its nearest provider. | Trace the ancestor tree and place the provider above the target consumer. |
