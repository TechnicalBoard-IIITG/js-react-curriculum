# 7. Styling and Assets

A plain CSS import applies global selectors. Keep selectors scoped by a class or use a CSS Module when you want local names. An inline `style` prop accepts a JavaScript object whose ordinary CSS properties are camelCased. Prefer CSS for responsive rules and focus styles. For an imported asset Vite provides a URL. To use a public file directly, put it in the project's `public/` folder and use the documented public URL convention.

```css file="src/badge.css" bundle=style05
.badge { border: 2px solid teal; padding: .25rem; }
```

```jsx file="src/main.jsx" bundle=style05
import { createRoot } from "react-dom/client";
import "./badge.css";
function App() {
  const level = 18;
  return <p className="badge" style={{ fontSize: level }}>Mentor</p>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=style05 page react steps="print p | eval getComputedStyle(document.querySelector('p')).fontSize | eval getComputedStyle(document.querySelector('p')).borderTopWidth"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Style lab</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Mentor
18px
2px
```

The CSS import makes the badge rule available. In App, `level` is a number. `className` selects the rule, and the style object supplies the dynamic font size. The final line mounts the view. In the browser, React DOM supplies the px unit for a numeric `fontSize`. Unitless properties such as `lineHeight` have different rules.

| Input | Applied declaration | Browser result |
|---|---|---|
| `badge` class | `border: 2px solid teal` | 2px border |
| `fontSize: 18` | Inline `font-size` | 18px |


## Common mistakes with styles and assets

```jsx bad
const inline = <p style="font-size: 18px">Status</p>;
const wrongClass = <section className="panel">Duty roster</section>;
const broken = <img src="./src/assets/mark.png" alt="Club mark" />;
```

| Wrong code | Why and symptom | Diagnose and fix |
|---|---|---|
| HTML-style string for `style` | React expects an object and raises an error. | Inspect the prop value and pass `style={{ fontSize: 18 }}`. |
| Hard-coded local CSS Module class | The built class name differs, so the selector misses. | Inspect the DOM class and CSS rule. Import the module and use `styles.panel`. |
| Source asset as a relative HTML URL | The browser resolves it against the page and a production build may not ship that path. | Check the Network tab for a failed request. Import the asset or put it under `public/` with the documented URL. |

# 8. Compose Components with Children

Composition puts smaller UI blocks together. A wrapper defines shared structure, while the caller chooses the content between its opening and closing tags. React delivers that content through the `children` prop. Use explicit props for named data or slots such as `heading` and use children for the main content.

```jsx file="src/main.jsx" bundle=composition05
import { createRoot } from "react-dom/client";
function Panel({ title, children }) {
  return <section><h2>{title}</h2>{children}</section>;
}
function App() {
  return <main>
    <Panel title="Today"><p>Read JSX</p></Panel>
    <Panel title="Tomorrow"><ul><li>Build a card</li></ul></Panel>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=composition05 page react steps="print section:first-child | print section:last-child"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Composition lab</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Today /  / Read JSX
Tomorrow / Build a card
```

`Panel` accepts a title and any renderable children. It places the title and supplied content in a section. `App` uses the wrapper twice with two different child structures. The mount statement displays both. Omitted children produce an empty slot. When a panel must contain meaningful content, make that requirement explicit in its component contract.

| Caller | title | children | Result |
|---|---|---|---|
| First Panel | Today | p saying Read JSX | Heading and paragraph |
| Second Panel | Tomorrow | ul containing Build a card | Heading and list |


## Common mistakes with composition

```jsx bad
function Panel({ heading }) {
  return <section><h1>{heading}</h1></section>;
}
const usage = <Panel heading="On duty"><p>Nia</p></Panel>;
```

| Wrong usage | Why and symptom | Diagnose and fix |
|---|---|---|
| Wrapper omits `children` | Caller content is accepted but never appears. | Inspect the wrapper return. Insert `{children}` at the content position. |
| Wrapper renders `children` in two slots | The same description appears twice. | Count rendered elements and keep one body slot. Pass explicit named props when the slots differ. |
| Place `<section>` inside a wrapper that returns `<p>` | Invalid nesting can produce an unexpected tree or a development warning. | Inspect DOM ancestry, then use a block-level container such as `section`. |

# 9. Render Arrays with Stable Keys

An array of records can drive an array of elements. Filter first to choose records, then map to JSX. The element returned directly by `map` needs a key unique to its siblings. Use an ID from the data that remains stable when you sort or remove records. React uses it to track identity across renders. A child that needs the ID must receive it as a separate prop.

## Complete example

```css file="src/panel.module.css" bundle=cards
.panel { border: 2px solid teal; padding: 1rem; }
```

```jsx file="src/main.jsx" bundle=cards
import { createRoot } from "react-dom/client";
import styles from "./panel.module.css";
const roster = [
  { id: "nia", name: "Nia", active: true },
  { id: "omar", name: "Omar", active: false },
  { id: "maya", name: "Maya", active: true },
];
function Panel({ heading, children }) {
  return <section className={styles.panel}><h1>{heading}</h1>{children}</section>;
}
function MemberList({ members }) {
  const active = members.filter(member => member.active);
  return <ul>{active.map(member => <li key={member.id}>{member.name}</li>)}</ul>;
}
function App() {
  return <Panel heading="On duty"><MemberList members={roster} /></Panel>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=cards page react steps="print h1 | print ul | eval getComputedStyle(document.querySelector('section')).borderTopWidth"
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Duty roster</title></head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
On duty
Nia / Maya
2px
```

- Import the root function and the CSS Module mapping. The one CSS rule styles the wrapper, including the checked border width.
- The array declares stable IDs, names and Boolean activity flags. `Panel` puts the title and caller's children inside a styled section.
- `MemberList` filters by activity and maps each surviving record to a list item. The record's ID becomes the key, while the name becomes text.
- `App` puts `MemberList` inside `Panel` and supplies the full roster. The final statement mounts the application. The HTML provides its root and module entry.

## Function deep dives

- `Panel({ heading, children })` returns a section containing a heading and the supplied content. React prepares nested JSX as child values before evaluating the wrapper. Children may include text, nodes or a list of nodes. An omitted child contributes no body. When content is required, handle that case at the call site or show a fallback.
- `filter(predicate)` returns a new array of the source values for which the predicate is truthy. It visits present indices in order and calls the predicate with item, index and source array. It preserves each selected object reference. Here an empty roster yields an empty array.
- `map(transform)` returns a new array with the matching result at each present index. Here the transform builds one keyed JSX element per active member. A block body needs an explicit return. When no members match, add an empty-state message where the list would go.

| Record | Active? | Kept by filter? | map result |
|---|---|---|---|
| nia | true | Yes | li keyed nia, text Nia |
| omar | false | No | No callback for Omar |
| maya | true | Yes | li keyed maya, text Maya |



## Common mistakes with lists

```jsx bad
const blank = roster.map(member => { <li>{member.name}</li>; });
const unstable = roster.map(member => <li key={Math.random()}>{member.name}</li>);
const duplicates = roster.map(member => <li key="member">{member.name}</li>);
```

| Wrong code | Why and symptom | Diagnose and fix |
|---|---|---|
| Block-bodied callback omits `return` | The result is an array of undefined values and no items show. | Log the array before returning it. Use an expression body or add `return`. |
| `Math.random()` as key | Identity changes each render, causing remounts and possible loss of user input. | Log keys for two renders of the same data. Use `member.id`. |
| Every sibling gets the same key | React cannot reliably identify distinct siblings and warns. | Verify uniqueness beside the array that creates the siblings. Use each record's stable ID. |
