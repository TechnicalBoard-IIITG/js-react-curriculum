# 2. Effects Synchronise with External Systems

Rendering calculates a view. An Effect synchronises that view with an external system such as the document title, a subscription, or a timer. React runs setup after commit. With changed dependencies it runs the previous cleanup before the new setup. A click that submits an order belongs in its handler. A label derived from state belongs in render.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson072
import { StrictMode, useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
function Room({ name }) {
  useEffect(() => {
    const oldTitle = document.title;
    document.title = `Room: ${name}`;
    console.log("connect", name);
    return () => {
      document.title = oldTitle;
      console.log("disconnect", name);
    };
  }, [name]);
  return <p>{name}</p>;
}
function App() {
  const [name, setName] = useState("Quiet");
  return <main>
    <button onClick={() => setName("Open")}>Open room</button>
    <Room name={name} />
  </main>;
}
createRoot(document.getElementById("root")).render(
  <StrictMode><App /></StrictMode>
);
```

```html file="index.html" bundle=lesson072 page react steps="eval document.title | click button | eval document.title"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Effects Synchronise with External Systems</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
connect Quiet
disconnect Quiet
connect Quiet
Room: Quiet
disconnect Quiet
connect Open
Room: Open
```

## Walk through the example

- Room renders the given name and registers setup tied to that name. Setup saves the old title, assigns the new one and records a connection.
- The returned function restores the previous title and records disconnection. Each cleanup closes over the same inputs as its own setup.
- App uses a button event to choose the displayed room. StrictMode at the root adds a development setup and cleanup cycle on mount to reveal missing cleanup.

## Function deep dives

- `useEffect(setup, dependencies?)` returns undefined. Setup accepts no arguments and may return one cleanup function. React compares listed dependencies using Object.is on each commit. An omitted array runs after every commit, while an empty array tracks the component's mount lifecycle.
- The cleanup closes over the previous render. It also runs when the component is removed. If a script changes the same document title independently, coordinate ownership to avoid restoring an outdated value.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| First development setup | Quiet | connect Quiet |
| Development cleanup and setup | Quiet | disconnect Quiet, connect Quiet |
| Read document title | Mounted Quiet | Room: Quiet |
| Click Open room | Quiet to Open | disconnect Quiet, connect Open; Room: Open |

## Common mistakes in effect setup and cleanup

```jsx bad
useEffect(() => { document.title = name; }, []);
useEffect(() => { setCount(count + 1); }, [count]);
useEffect(async () => { await loadRoom(name); }, [name]);
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Empty dependencies while reading `name` | Updates leave the previous room in the title. | Change the input and inspect the title. Include name. |
| Update count in an Effect triggered by count | A cycle schedules another render after each update. | Record commits and remove the loop. Derive missing values or update in the initiating event. |
| Declare setup as async | It returns a promise where React expects cleanup or undefined. | Inspect setup's return. Start an inner async function and return a synchronous cleanup. |
