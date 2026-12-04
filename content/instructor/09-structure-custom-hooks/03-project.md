# 4. Event Board with a Fixture Service

The page owns the choice, the hook owns the request result, and the service exposes stable row values. Associating responses with the triggering filter keeps stale data away from the new view.

```json file="package.json" bundle=event-board
{
  "name": "event-board-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```js file="src/services/events.js" bundle=event-board
export async function loadEvents(venue) {
  const data = {
    studio: [{ id: 1, name: "Colour lab" }],
    hall: [{ id: 2, name: "Community talk" }],
  };
  return data[venue] ?? [];
}
```

```js file="src/hooks/useEvents.js" bundle=event-board
import { useEffect, useState } from "react";
import { loadEvents } from "../services/events.js";
export function useEvents(venue) {
  const [view, setView] = useState({ venue: null });
  useEffect(() => {
    let current = true;
    loadEvents(venue).then(rows => {
      if (current) setView({ venue, rows });
    });
    return () => { current = false; };
  }, [venue]);
  return view.venue === venue ? view.rows : null;
}
```

```jsx file="src/components/Events.jsx" bundle=event-board
import { useEvents } from "../hooks/useEvents.js";
export function Events({ venue }) {
  const rows = useEvents(venue);
  if (!rows) return <p>Loading</p>;
  if (!rows.length) return <p>No events</p>;
  return <ul>{rows.map(row => <li key={row.id}>{row.name}</li>)}</ul>;
}
```

```jsx file="src/pages/EventPage.jsx" bundle=event-board
import { useState } from "react";
import { Events } from "../components/Events.jsx";
export function EventPage() {
  const [venue, choose] = useState("studio");
  return <main><h1>Event board</h1>
    <label>Venue <select id="venue" value={venue}
      onChange={e => choose(e.target.value)}>
      <option value="studio">Studio</option><option value="hall">Hall</option>
      <option value="garden">Garden</option>
    </select></label>
    <Events venue={venue} />
  </main>;
}
```

```jsx file="src/main.jsx" bundle=event-board
import { createRoot } from "react-dom/client";
import { EventPage } from "./pages/EventPage.jsx";
createRoot(document.getElementById("root")).render(<EventPage />);
```

```html file="index.html" bundle=event-board page react steps="print ul | select #venue garden | print p | select #venue studio | print ul"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Event Board with a Fixture Service</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Colour lab
No events
Colour lab
```
