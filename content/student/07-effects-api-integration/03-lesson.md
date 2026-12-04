# 4. Debounce Input and Reset Pagination

A draft updates on every keystroke. A debounced query changes after a quiet interval. Changing the effective query resets pagination so a narrow search cannot leave the user stranded on a previously valid page. This practice uses local rows, so you can test it without an external connection.

## Syntax and worked example



```jsx file="src/main.jsx" bundle=lesson074
import { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
const titles = ["Tab Basics", "Array Basics", "Array Extras", "Array Practice"];
function App() {
  const [draft, setDraft] = useState("");
  const [view, setView] = useState({ query: "", page: 0 });
  useEffect(() => {
    const id = setTimeout(() => {
      const query = draft.trim().toLowerCase();
      setView(current => current.query === query ? current : { query, page: 0 });
    }, 180);
    return () => clearTimeout(id);
  }, [draft]);
  const matches = titles.filter(title => title.toLowerCase().includes(view.query));
  const pageSize = 2;
  const start = view.page * pageSize;
  const items = matches.slice(start, start + pageSize);
  return <main>
    <label>Search <input id="q" value={draft}
      onChange={e => setDraft(e.target.value)} /></label>
    <p id="current">Page {view.page + 1}</p>
    <button disabled={start + pageSize >= matches.length}
      onClick={() => setView(v => ({ ...v, page: v.page + 1 }))}>Next</button>
    {items.length ? <ul>{items.map(title => <li key={title}>{title}</li>)}</ul>
      : <p id="empty">No results</p>}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=lesson074 page react steps="print ul | click button | print #current | fill #q array | wait 220 | print #current | print ul | fill #q xyz | wait 220 | print #empty"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Debounce Input and Reset Pagination</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Tab Basics / Array Basics
Page 2
Page 1
Array Basics / Array Extras
No results
```

## Walk through the example

- App stores draft and a combined view object. After each draft change an Effect schedules query normalisation. Cleanup cancels the old timer.
- When a new effective query exists, the callback resets page to zero in the same update. When the normalised query stays the same, the existing view is returned.
- The filter derives matching titles. Slice selects two at a time from the calculated offset. The Next button stops at the end. An empty slice displays a message.

## Function deep dives

- `setTimeout(callback, delay)` asks the browser to schedule a callback no earlier than the supplied delay and returns a timer ID. `clearTimeout(id)` cancels a pending timer, returning undefined. Timers can fire later than requested.
- `slice(start, end)` returns a new array from start inclusive to end exclusive. The start can be beyond the available data, producing an empty array. Compute the offset from the updated query and zero-based page.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Initial | Empty query and page 0 | Tab Basics, Array Basics |
| Next | Empty query and page 1 | Page 2 |
| Query array after delay | array and page 0 | Array Basics, Array Extras |
| Query xyz after delay | xyz and page 0 | No results |

## Common mistakes in debounce and pages

```jsx bad
useEffect(() => { setTimeout(() => setQuery(draft), 180); }, [draft]);
const items = matches.slice(page, page + 2);
const view = { query: nextQuery, page: previousPage };
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Schedule but never clear previous timers | Intermediate queries can issue unnecessary requests. | Type quickly and log callback inputs. Clear the previous timer in cleanup. |
| Use the page number as the row offset | Adjacent pages overlap. | Trace the first row index. Multiply by page size. |
| Reuse the old page after a new query | Results can exist but the slice is empty. | Test a narrow query from the last page. Reset both values together. |
