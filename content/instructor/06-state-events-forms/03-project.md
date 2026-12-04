# 4. Reading Queue

Create record IDs inside the submit handler with a ref, then pass the finished record to a pure updater. Removal filters by ID so two books with the same title remain independent.

```json file="package.json" bundle=reading-queue
{
  "name": "reading-queue-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=reading-queue
import { useRef, useState } from "react";
import { createRoot } from "react-dom/client";
function App() {
  const [draft, setDraft] = useState("");
  const [books, setBooks] = useState([]);
  const nextId = useRef(0);
  function add(event) {
    event.preventDefault();
    const title = draft.trim();
    if (!title) return;
    const book = { id: nextId.current++, title };
    setBooks(list => [...list, book]);
    setDraft("");
  }
  return <main><h1>Reading queue</h1>
    <form onSubmit={add}>
      <label htmlFor="title">Title</label>
      <input id="title" value={draft} onChange={e => setDraft(e.target.value)} />
      <button>Add</button>
    </form>
    {books.length === 0 ? <p>Queue is empty</p> : <ul>
      {books.map(book => <li key={book.id}>{book.title}{" "}
        <button type="button"
          onClick={() => setBooks(list => list.filter(b => b.id !== book.id))}>
          Remove
        </button>
      </li>)}
    </ul>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=reading-queue page react steps="print p | fill #title Notes | press #title Enter | fill #title Notes | press #title Enter | print ul | click li:first-child>button | print ul | click li:first-child>button | print p"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Reading Queue</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Queue is empty
Notes Remove / Notes Remove
Notes Remove
Queue is empty
```
