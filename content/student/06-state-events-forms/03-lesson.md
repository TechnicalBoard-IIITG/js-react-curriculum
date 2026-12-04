# 4. Immutable Updates, Derived Data and Shared State

When two views depend on the same value, keep it in their closest common parent. Pass the current value down and give each child a callback to request a change. Treat previous objects and arrays as snapshots. Copy the path you change and compute simple derived values from the new snapshot.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson064
import { useState } from "react";
import { createRoot } from "react-dom/client";
const seed = [
  { id: "a", label: "Read", done: false },
  { id: "b", label: "Practise", done: false },
];
function TaskList({ tasks, onToggle }) {
  return <ul>{tasks.map(task => (
    <li key={task.id}>
      <label><input type="checkbox" checked={task.done}
        onChange={() => onToggle(task.id)} />{task.label}</label>
    </li>
  ))}</ul>;
}
function App() {
  const [tasks, setTasks] = useState(seed);
  const remaining = tasks.filter(task => !task.done).length;
  function toggle(id) {
    setTasks(previous => previous.map(task => (
      task.id === id ? { ...task, done: !task.done } : task
    )));
  }
  return <main>
    <p>{remaining} left</p>
    <TaskList tasks={tasks} onToggle={toggle} />
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson064 page react steps="print p | check li:nth-child(1)>label>input | print p | check li:nth-child(2)>label>input | print p | click li:nth-child(1)>label>input | print p"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Immutable Updates, Derived Data and Shared State</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
2 left
1 left
0 left
1 left
```

## Walk through the example

- The seed gives each task a stable ID. TaskList renders controlled checkboxes and calls onToggle with the ID of the edited item.
- App owns the array, derives the remaining count from unchecked records and declares an immutable update.
- The map copies only the matching record and returns a new array. App renders that snapshot into both the summary and the list.

## Function deep dives

- `toggle(id)` accepts one task ID and returns undefined after scheduling the update. Its pure updater maps the previous array. An unknown ID leaves displayed records unchanged, though the example still returns a new array.
- `map(callback)` invokes the callback for each populated slot and returns a new array. Object spread copies own enumerable properties shallowly. Nested changes require copying the nested object too.
- `filter(predicate)` returns a new array of existing records that pass. Deriving the count during rendering avoids coordinating a duplicate state variable.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Initial | a false, b false | 2 left |
| Check a | a true, b false | 1 left |
| Check b | a true, b true | 0 left |
| Uncheck a | a false, b true | 1 left |

## Common mistakes in lists and ownership

```jsx bad
tasks[0].done = true;
setTasks(tasks);
setTasks(previous => previous.push(nextTask));
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Mutate a record and set the old array | The old reference can cause a bailout and corrupt other snapshots. | Compare references with `Object.is`. Map to a new array and copy the changed record. |
| Return `previous.push(nextTask)` | push mutates the previous array and returns a number, breaking later array calls. | Log the type of the next state. Use `[...previous, nextTask]`. |
| Separate summary state from task state | Two updates can drift after a toggle or delete. | Trace state ownership. Calculate the count from the rendered task array. |
