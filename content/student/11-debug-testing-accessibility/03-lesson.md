# 4. Accessibility and Keyboard Operation

Semantic HTML gives browsers and assistive technologies control meaning and keyboard behavior. A button performs a local action and an anchor navigates. A visible label names an input. An error should be discoverable near the field, with the recovery step written plainly. Use a real browser for keyboard order, focus and responsive checks.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson114
import { useState } from "react";
import { createRoot } from "react-dom/client";
function App() {
  const [value, setValue] = useState("");
  const [invalid, setInvalid] = useState(false);
  const [saved, setSaved] = useState("");
  function submit(event) {
    event.preventDefault();
    const name = value.trim();
    setInvalid(!name);
    if (!name) return;
    setSaved(`Saved ${name}`);
  }
  return <main><h1>Join the workshop</h1>
    <form onSubmit={submit}>
      <label htmlFor="member">Name</label>
      <input id="member" value={value} onChange={e => setValue(e.target.value)}
        aria-invalid={invalid} aria-describedby={invalid ? "hint" : undefined} />
      {invalid && <p id="hint" role="alert">Enter a name</p>}
      <button type="submit">Join</button>
    </form>
    <p role="status">{saved}</p>
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson114 page react steps="press body Tab | eval document.activeElement.id | press #member Enter | print #hint | eval document.querySelector('input').getAttribute('aria-describedby') | fill #member Asha | press #member Enter | print [role=status]"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Accessibility and Keyboard Operation</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
member
Enter a name
hint
Saved Asha
```

## Walk through the example

- App stores the draft, invalid state and published feedback. On submit it prevents navigation and trims the input.
- The visible label connects to the input ID. aria-describedby points to the error sentence only while it exists. The alert and status expose the respective feedback.
- A real browser test keyboards into the input, submits an empty value, checks the relationship, then completes the happy path.

## Function deep dives

- `htmlFor` on a React label becomes HTML for. The associated control ID must be unique. Use native label and button behavior first.
- `aria-invalid` indicates an invalid value. `aria-describedby` takes IDs of elements that supply a description and neither moves focus nor creates a visible label.
- `role="status"` is an advisory live region. `role="alert"` is more urgent. Keep messages concise and put them where a sighted and keyboard user can locate them.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Press Tab | Initial document focus | member input |
| Press Enter with empty draft | Invalid true | Enter a name, described by hint |
| Enter Asha and submit | Invalid false | Saved Asha |

## Common mistakes in accessible controls

```jsx bad
const action = <div onClick={submit}>Join</div>;
const field = <input placeholder="Name" />;
const lost = <input aria-describedby="missing" />;
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Clickable div used as button | Native keyboard activation is missing. | Tab and use Enter or Space. Use a real button. |
| Placeholder as the only label | The hint disappears while typing and the name can be unclear. | Inspect the accessibility tree and add a visible label. |
| Reference an absent description ID | The field has no connected explanation. | Validate the DOM IDs and remove the reference when the description is absent. |
