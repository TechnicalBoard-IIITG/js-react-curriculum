# 3. Events, Controlled Inputs and Forms

Events are messages from the browser. A React handler receives an event object and decides how user input changes state. Giving an input both a value and an onChange handler makes state the source of truth. Keep what the user typed as text, then normalise or parse when submitting. A form's submit event covers clicking the button and keyboard submission.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson063
import { useState } from "react";
import { createRoot } from "react-dom/client";
function Registration() {
  const [draft, setDraft] = useState("");
  const [message, setMessage] = useState("");
  function submit(event) {
    event.preventDefault();
    const name = draft.trim();
    if (!name) {
      setMessage("Enter a name");
      return;
    }
    setMessage(`Registered: ${name}`);
    setDraft("");
  }
  return <main>
    <form onSubmit={submit}>
      <label htmlFor="name">Name</label>
      <input id="name" value={draft} onChange={e => setDraft(e.target.value)} />
      <button type="submit">Register</button>
    </form>
    <p role="status">{message}</p>
  </main>;
}
createRoot(document.getElementById("root")).render(<Registration />);
```

```html file="index.html" bundle=lesson063 page react steps="click button | print p | fill #name   Noor   | press #name Enter | print p | eval JSON.stringify(document.querySelector('input').value)"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Events, Controlled Inputs and Forms</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Enter a name
Registered: Noor
""
```

## Walk through the example

- The first state slot stores the draft, and the second stores the latest feedback message.
- The submit handler cancels browser navigation first. It trims the draft, publishes feedback for empty input, and otherwise records success before clearing the draft.
- The label identifies the controlled input. On each edit, the change handler reads the typed value and requests a state update. The form owns submission; the status paragraph announces feedback.

## Function deep dives

- `onChange(event)` on a React text input runs as the value changes. Read `event.target.value` as a string and update the controlled state synchronously. Use `checked` and `event.target.checked` for a controlled checkbox.
- `event.preventDefault()` returns undefined and requests that the browser skip a cancelable event's default action. It leaves propagation alone. In this form it prevents navigation after submit.
- `trim()` takes no parameters and returns a new string with boundary whitespace removed. Empty or whitespace-only strings become empty and are rejected.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Empty submit | draft empty | Enter a name |
| Typing | Noor with spaces in the controlled field | Draft reflects the event value |
| Enter | Trimmed Noor | Registered: Noor; draft clears |

## Common mistakes in form handling

```jsx bad
const field = <input value={draft} />;
const button = <button onClick={submit()}>Register</button>;
const form = <form onSubmit={() => setMessage("Saved")} />;
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| `value` with no change handler | The controlled field is effectively read-only and React warns. | Check the Console and add a change handler or make it intentionally read-only. |
| Calling `submit()` in JSX | It runs during render and receives no submit event. | Read the event argument error. Pass the function to the form. |
| Omitting `preventDefault()` | The browser may navigate, clearing in-memory input and feedback. | Check Network or the URL. Cancel the actual submit event. |
