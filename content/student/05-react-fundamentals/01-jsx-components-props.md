# 4. JSX Describes a Tree

JSX looks like HTML but is parsed as part of JavaScript. Use braces for expressions such as `price * quantity`. Wrap block-sized markup in parentheses after `return`. Use a fragment when multiple children belong together without an extra DOM element. HTML attributes such as `class` become JSX props such as `className`. Data and ARIA attributes keep their hyphens.

```jsx file="src/main.jsx" bundle=jsx05
import { createRoot } from "react-dom/client";
const credits = 2;
const fragment = (
  <>
    <h1 className="title">Workshop</h1>
    <p>{credits * 3} practice hours</p>
  </>
);
createRoot(document.getElementById("root")).render(fragment);
```

```html file="index.html" bundle=jsx05 page react steps="print #root"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>JSX lab</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Workshop /  / 6 practice hours
```

The import prepares mounting. `credits` is a number. The fragment groups the heading and paragraph without adding a DOM node. The braces evaluate multiplication, and React inserts the number into the paragraph. The final statement mounts the fragment directly.

| Step | Expression | Result |
|---|---|---|
| Create the heading | `className="title"` | HTML class is title |
| Evaluate the paragraph | `credits * 3` | 6 |
| Mount | `fragment` | Two sibling DOM elements |


## Common mistakes with JSX

```text
return <h2>Nia</h2><p>Mentor</p>;
return <img src="/avatar.png">;
return <p>{if (online) "online"}</p>;
```

| Wrong code | Why and symptom | Diagnose and fix |
|---|---|---|
| Adjacent elements on return | JSX needs one containing expression. Transform fails. | Count roots. Wrap the elements in a fragment or semantic parent. |
| Opening `img` with no closing syntax | The JSX parser expects a close. | Read from the first XML-like parser error. Write `<img src="/avatar.png" />`. |
| `if` between JSX braces | `if` is a statement and braces expect an expression here. | Check what fits on the right side of `const result =`. Compute above JSX or use a ternary. |

# 5. Function Components

A component is a function React can call to obtain a renderable result. Use a capitalised identifier in JSX to refer to that function. Lowercase names describe intrinsic browser elements. Functions may return one JSX expression, a string, a number, an array of nodes, or `null` for no visible content. Place component definitions at module scope so their identity stays the same across renders.

```jsx file="src/main.jsx" bundle=component05
import { createRoot } from "react-dom/client";
function Greeting() {
  return <h1>Hello, lab</h1>;
}
function App() {
  return <main><Greeting /></main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=component05 page react steps="print main"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Component lab</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Hello, lab
```

The `Greeting` declaration defines a function with a heading as its result. The `App` declaration places a `Greeting` element inside a landmark. Rendering `<App />` asks React to evaluate App and Greeting as separate component boundaries. React then commits the one main landmark with its heading.

| Step | React receives | Next result |
|---|---|---|
| Root renders | App element | main element holding Greeting |
| App's child renders | Greeting element | h1 containing Hello, lab |
| Commit | main and h1 descriptions | One nested heading |


## Common mistakes with components

```jsx bad
const badge = () => <strong>Mentor</strong>;
const wrongTag = <badge />;
const directCall = badge();
function EmptyCard() {
  return;
  <article>Hidden card</article>;
}
```

| Wrong code | Why and symptom | Diagnose and fix |
|---|---|---|
| `<badge />` | JSX uses the literal tag name. The component is never evaluated. | Inspect Elements for `<badge>`. Rename the function and tag to `Badge`. |
| Calling `badge()` and inserting its result | A plain function call skips a component boundary. Later hooks and ownership become hard to reason about. | Look for parentheses at a component call site. Use `<Badge />`. |
| A newline immediately after bare `return` | JavaScript inserts a semicolon before the JSX. The UI is empty. | Log the function result. Use `return (` on the same line and close the parentheses after JSX. |

# 6. Props Are Inputs

Props are the values a caller passes to a component. They arrive in one object. Destructure that object to name the inputs and give missing or `undefined` values a default. An explicit `null` bypasses an ordinary destructuring default. Treat the props and their nested data as read-only. Compute display values from them or make a copy when you need a transformed object.

## Complete example

Keep the mount example's `index.html` and replace `src/main.jsx` as below. Run the page with Vite.

```jsx file="src/main.jsx" bundle=props
import { createRoot } from "react-dom/client";
function Member({ name, role = "Guest", online }) {
  const status = online ? "online" : "offline";
  return (
    <>
      <h2 className="name">{name}</h2>
      <p>{role} is {status}.</p>
    </>
  );
}
function App() {
  return (
    <main>
      <Member name="Nia" role="Mentor" online />
      <Member name="Omar" online={false} />
    </main>
  );
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=props page react steps="print main"
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Members</title></head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Nia /  / Mentor is online. /  / Omar /  / Guest is offline.
```

- The import supplies React DOM's root factory. The declaration of `Member` accepts one object and binds three local names from it.
- `status` converts the Boolean into a word. The parenthesised return contains a fragment with a named heading and a status paragraph.
- `App` returns the main landmark. The first call site passes a name and role string and the Boolean shorthand `online`. The second passes an explicit false and lets `role` default.
- The last statement looks up the mount node, creates a root, and gives it an `App` element. The HTML loads that statement after declaring the node.

## Function deep dive

`Member({ name, role, online })` renders a reusable member profile from a string name, an optional role string, and a Boolean. React passes the props object when it evaluates the element. The function derives a status, creates a fragment and returns it. The fragment groups two children with no wrapper. The JSX expression `{name}` renders the string as text. Passing whitespace leaves the heading visually blank, so validate names before building the input or use an explicit fallback. A value such as the string `"false"` is truthy and would produce `online`.

| Call site | name | role after default | online | status |
|---|---|---|---|---|
| First Member | Nia | Mentor | true | online |
| Second Member | Omar | Guest | false | offline |



## Common mistakes with props

```jsx bad
function Card(props, role) {
  props.name = props.name.trim();
  return <p>{props.name}: {role}</p>;
}
const input = <Member name="Nia" online="false" />;
```

| Wrong code | Why and symptom | Diagnose and fix |
|---|---|---|
| Second positional parameter for `role` | Caller props arrive in one object. The label is missing. | Log the received object. Destructure `role` from it. |
| Assigning back to `props.name` | Development React freezes the top-level props object. An assignment in a module can throw. | Read the first TypeError. Derive `const name = props.name.trim()`. |
| `online="false"` | A nonempty string is truthy. The card says online. | Inspect the prop's type. Pass `online={false}`. |
