---
number: 06
title: Answer Key for React State, Events, and Forms
subtitle: Exercise solutions and runnable reference implementations
track: instructor
kind: instructor
label: INSTRUCTOR ANSWER KEY - SHEET 06
time: Do not distribute to students
edition: Instructor edition
goals:
  - Check exercise reasoning against verified examples
  - Run each reference implementation against fixed inputs
---

# 1. Exercise Solutions

Grade against the observed outcomes and the student's explanation. The code and browser outputs printed here are checked by the build validator.

## Set A. Comprehension

The setter queues an update. The handler remains a closure over the snapshot for the render that produced it. The closest parent of the cart list and badge should own the cart, pass it down, and pass a handler to any child that edits it.

## Set B. Output prediction

The log shows snapshot 1. The replacement queues 3, then the updater multiplies the pending 3 by 3, so the committed output is 9.

## Set C. Implementation

Use a controlled title for typing and a separate saved title for committed text. At submit, cancel navigation, trim the title and use Untitled if it becomes empty.

## Set D. Debugging

Create a new outer object and a new info object. Spreading info keeps capacity 2. Reading back the old object after a change should show the original title.

## Set E. Challenges

Use the updater to apply min(2, value + 1) or max(0, value - 1) to the pending count. Repeated clicks can never move it outside the permitted interval.

## Executed cases

```jsx file="src/main.jsx" bundle=key06 noemit
import { useState } from "react";
import { createRoot } from "react-dom/client";
const seed = { info: { title: "Draft", capacity: 2 } };
function App() {
  const [n, setN] = useState(1);
  const [draft, setDraft] = useState(seed);
  const [saved, setSaved] = useState("None");
  const [tickets, setTickets] = useState(0);
  function add() {
    console.log("snapshot", n);
    setN(n + 2);
    setN(previous => previous * 3);
  }
  function save(event) {
    event.preventDefault();
    setSaved(draft.info.title.trim() || "Untitled");
  }
  return <main>
    <button id="predict" onClick={add}>Predict</button><output id="n">{n}</output>
    <form onSubmit={save}>
      <label>Title <input id="title" value={draft.info.title}
        onChange={e => {
          const title = e.target.value;
          setDraft(prev => ({ ...prev, info: { ...prev.info, title } }));
        }} /></label>
      <button id="save">Save</button>
    </form>
    <p id="saved">{saved}</p><p id="capacity">{draft.info.capacity}</p>
    <button id="plus" onClick={() => setTickets(t => Math.min(2, t + 1))}>
      Reserve
    </button>
    <button id="minus" onClick={() => setTickets(t => Math.max(0, t - 1))}>
      Release
    </button>
    <output id="tickets">{tickets}</output>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=key06 noemit page react steps="click #predict | print #n | fill #title Study | press #title Enter | print #saved | fill #title | click #save | print #saved | print #capacity | click #plus | click #plus | click #plus | print #tickets | click #minus | click #minus | click #minus | print #tickets"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Exercise checks</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
snapshot 1
9
Study
Untitled
2
2
0
```
