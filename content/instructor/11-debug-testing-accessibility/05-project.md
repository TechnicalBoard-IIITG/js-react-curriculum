# 6. Accessible Registration Errors

Use a visible label and an error description for the invalid input. Focus remains on the field after keyboard submit, giving the student a predictable recovery path. Both error and success are browser-checked.

```json file="package.json" bundle=accessible-errors
{
  "name": "accessible-errors-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=accessible-errors
import { useState } from "react";
import { createRoot } from "react-dom/client";
function App() {
  const [error, setError] = useState(false);
  const [saved, setSaved] = useState(false);
  function submit(event) {
    event.preventDefault();
    const field = event.currentTarget.elements.namedItem("email");
    const invalid = !field.validity.valid;
    setError(invalid);
    setSaved(!invalid);
    if (invalid) field.focus();
  }
  return <main><h1>Registration</h1>
    <form noValidate onSubmit={submit}>
      <label htmlFor="email">Email</label>
      <input id="email" name="email" type="email" required
        aria-invalid={error} aria-describedby={error ? "error" : undefined} />
      {error && <p id="error" role="alert">Enter a valid email</p>}
      <button>Submit</button>
    </form>
    {saved && <p role="status">Registered</p>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=accessible-errors page react steps="press body Tab | eval document.activeElement.id | press #email Enter | print #error | eval document.activeElement.id | fill #email a@example.com | press #email Enter | print [role=status] | eval document.querySelector('#error') === null"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Accessible Registration Errors</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
email
Enter a valid email
email
Registered
True
```
