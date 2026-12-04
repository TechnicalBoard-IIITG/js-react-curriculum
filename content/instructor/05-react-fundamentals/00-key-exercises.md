---
number: 05
title: Answer Key for React Fundamentals and Components
subtitle: Exercise reasoning, tested solutions, and Vite reference projects
track: instructor
kind: instructor
label: INSTRUCTOR ANSWER KEY - SHEET 05
time: Do not distribute to students
edition: Instructor edition
goals:
  - Check reasoning and browser outputs for exercises A to E
  - Diagnose JSX and component mistakes using concrete observations
  - Run five standalone reference implementations
---

# 1. Using the Key

Treat the fixtures as observable requirements. A different decomposition is acceptable when it preserves semantics and stable identity. The examples use local data and function components. The browser checks use esbuild to bundle JSX and run the result in Chromium. The emitted project folders include npm scripts for Vite.

# 2. Exercise Answers

## Set A. Comprehension

1. The HTML exposes a mount node and loads the module managed by Vite. Vite transforms JSX to JavaScript. The entry creates a root from the mount node and supplies a component element. React DOM commits the heading to the browser DOM.
2. `MemberList` is the component function. `<MemberList members={roster} />` is an element describing an instance with props. The function returns the `ul` element with its mapped children.
3. Display text can repeat. IDs such as `"u1"` and `"u2"` distinguish two people both named Alex. Sorting changes positions but preserves the ID belonging to each record.
4. The `heading` prop names a string slot for the title. The element inside the opening and closing `Panel` tags becomes `children` and appears where the panel renders it.
5. Omitted and explicitly undefined values activate destructuring defaults. Explicit `null` and `""` pass through. If all empty inputs need a fallback, make the rule explicit.

## Set B. Predictions

The first three paragraphs contain Guest / open, Maya / closed, and / open after trimming browser text. The receipt prints 0 and 2 units, with one strong element. The two list texts are UI and UI, with the element keys 01 and 03.

```jsx file="src/main.jsx" bundle=b05 noemit
import { createRoot } from "react-dom/client";
function Label({ name = "Guest", active }) {
  return <p>{name} / {active ? "open" : "closed"}</p>;
}
function Receipt({ count }) {
  return <p>{count && <strong>{count} units</strong>}</p>;
}
const tags = [
  { id: "01", text: "UI", visible: true },
  { id: "02", text: "API", visible: false },
  { id: "03", text: "UI", visible: true },
];
const visible = tags.filter(t => t.visible).map(t => <li key={t.id}>{t.text}</li>);
console.log(visible.map(element => element.key).join(","));
createRoot(document.getElementById("root")).render(
  <main>
    <div id="labels">
      <Label active />
      <Label name="Maya" active={false} />
      <Label name="" active />
    </div>
    <div id="receipts"><Receipt count={0} /><Receipt count={2} /></div>
    <ul>{visible}</ul>
  </main>
);
```

```html file="index.html" bundle=b05 page react noemit steps="print #labels | print #receipts | eval document.querySelectorAll('strong').length | print ul"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Set B</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
01,03
Guest / open /  / Maya / closed /  / / open
0 /  / 2 units
1
UI / UI
```

## Sets C to E. Implementation, debugging and challenges

C1 trims the input before assigning the fallback and treats zero as an explicit boundary. C2 places each input element at the same slot. D1's block-bodied map callback returned undefined because it never executed a return. The expression body below supplies its result. D2 passed the entire object as a child. Read the name field to get a renderable value.

For E1, filter once before both the empty check and the map. Repeat labels are fine because each record has its own ID. For E2 a null check separates pending grades from valid zero. The tests render the same fixtures in different orders to make these cases observable.

```jsx file="src/main.jsx" bundle=cde05 noemit
import { createRoot } from "react-dom/client";
function SessionBadge({ title, seats }) {
  const name = title?.trim() || "Untitled";
  const label = seats === 0 ? "Full" : `${seats} seats left`;
  return <article><h2>{name}</h2><p>{label}</p></article>;
}
function Notice({ heading, children }) {
  return <section><h2>{heading}</h2>{children}</section>;
}
function Roster({ people }) {
  return <ul>{people.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
function Teacher({ person }) {
  return <h2>{person.name}</h2>;
}
function Section({ label, children }) {
  return <section><h2>{label}</h2>{children}</section>;
}
function SectionList({ records }) {
  const visible = records.filter(record => record.visible);
  if (visible.length === 0) return <p>No sections</p>;
  return visible.map(record => (
    <Section key={record.id} label={record.label}><p>{record.id}</p></Section>
  ));
}
function Grades({ records }) {
  return <ul>{records.map(({ id, name, score }) => (
    <li key={id}>{name}: {score === null ? "Pending" : `${score}/100`}</li>
  ))}</ul>;
}
const people = [{ id: "a", name: "Nia" }, { id: "b", name: "Maya" }];
const sections = [
  { id: "a", label: "News", visible: true },
  { id: "b", label: "News", visible: true },
];
const grades = [
  { id: "a", name: "Nia", score: 0 },
  { id: "b", name: "Nia", score: null },
  { id: "c", name: "Maya", score: 100 },
];
createRoot(document.getElementById("root")).render(
  <main>
    <div id="badges">
      <SessionBadge seats={0} />
      <SessionBadge title=" " seats={2} />
      <SessionBadge title="React" seats={4} />
    </div>
    <Notice heading="Today"><p>Study JSX</p></Notice>
    <Notice heading="Next"><Roster people={people} /></Notice>
    <div id="teacher"><Teacher person={people[0]} /></div>
    <div id="forward"><SectionList records={sections} /></div>
    <div id="reverse"><SectionList records={[...sections].reverse()} /></div>
    <div id="empty"><SectionList records={[]} /></div>
    <div id="grades"><Grades records={grades} /></div>
  </main>
);
```

```html file="index.html" bundle=cde05 page react noemit steps="print #badges | print main>section:nth-of-type(1) | print main>section:nth-of-type(2) | print #teacher | eval [...document.querySelectorAll('#forward p')].map(p=>p.textContent).join(',') | eval [...document.querySelectorAll('#reverse p')].map(p=>p.textContent).join(',') | print #empty | print #grades"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Sets C to E</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Untitled /  / Full /  / Untitled /  / 2 seats left /  / React /  / 4 seats left
Today /  / Study JSX
Next / Nia / Maya
Nia
a,b
b,a
No sections
Nia: 0/100 / Nia: Pending / Maya: 100/100
```
