# 2. Structure a Feature Across Modules

Split a growing feature by responsibility. A page composes the view, a component renders and handles its local interaction, a hook owns reusable React logic, and a service obtains or adapts data. Keep utilities independent of the browser and React when they only transform values. Follow the call chain from page to component to hook to service, then trace the result back to the screen.

## Syntax and worked example

```diagram
flow
Schedule page -> Schedule panel -> useSchedule -> schedule service
```

```tree
src/
  main.jsx
  assets/schedule.css
  components/SchedulePanel.jsx
  pages/SchedulePage.jsx
  hooks/useSchedule.js
  services/schedule.js
  utils/label.js
```

The service below uses resolved local promises. Replace its implementation with a real client later without changing the panel's view contract.

```css file="src/assets/schedule.css" bundle=lesson092
.schedule { border-left: 3px solid teal; padding-inline-start: 1rem; }
```

```js file="src/utils/label.js" bundle=lesson092
export function labelFor(record) {
  const title = record.title.trim();
  return title || "Untitled session";
}
```

```js file="src/services/schedule.js" bundle=lesson092
import { labelFor } from "../utils/label.js";
const sessions = [{ id: "ui", title: "  Design lab " }, { id: "qa", title: "" }];
export async function loadSchedule(day) {
  if (day === "closed") throw new Error("Schedule closed");
  if (day !== "monday") return [];
  return sessions.map(record => ({ id: record.id, label: labelFor(record) }));
}
```

```js file="src/hooks/useSchedule.js" bundle=lesson092
import { useEffect, useState } from "react";
import { loadSchedule } from "../services/schedule.js";
export function useSchedule(day) {
  const [result, setResult] = useState({ day: null, status: "loading" });
  useEffect(() => {
    let current = true;
    loadSchedule(day).then(rows => {
      if (current) setResult({ day, status: "ready", rows });
    }).catch(error => {
      if (current) setResult({ day, status: "error", message: error.message });
    });
    return () => { current = false; };
  }, [day]);
  return result.day === day ? result : { status: "loading" };
}
```

```jsx file="src/components/SchedulePanel.jsx" bundle=lesson092
import { useSchedule } from "../hooks/useSchedule.js";
export default function SchedulePanel({ day }) {
  const view = useSchedule(day);
  if (view.status === "loading") return <p role="status">Loading</p>;
  if (view.status === "error") return <p role="alert">{view.message}</p>;
  if (!view.rows.length) return <p id="empty">No sessions</p>;
  return <ul className="schedule">{view.rows.map(row => (
    <li key={row.id}>{row.label}</li>
  ))}</ul>;
}
```

```jsx file="src/pages/SchedulePage.jsx" bundle=lesson092
import { useState } from "react";
import SchedulePanel from "../components/SchedulePanel.jsx";
export default function SchedulePage() {
  const [day, setDay] = useState("monday");
  return <main><h1>Club schedule</h1>
    <label>Day <select id="day" value={day} onChange={e => setDay(e.target.value)}>
      <option value="monday">Monday</option>
      <option value="tuesday">Tuesday</option>
      <option value="closed">Closed day</option>
    </select></label>
    <SchedulePanel day={day} />
  </main>;
}
```

```jsx file="src/main.jsx" bundle=lesson092
import { createRoot } from "react-dom/client";
import SchedulePage from "./pages/SchedulePage.jsx";
import "./assets/schedule.css";
createRoot(document.getElementById("root")).render(<SchedulePage />);
```

```html file="index.html" bundle=lesson092 page react steps="print ul | select #day tuesday | print #empty | select #day closed | print [role=alert] | select #day monday | print ul"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Structure a Feature Across Modules</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Design lab / Untitled session
No sessions
Schedule closed
Design lab / Untitled session
```

## Walk through the example

- The entry imports the page and shared CSS, then mounts the page. The page owns the selected day and hands it to SchedulePanel.
- The panel asks useSchedule for a view and chooses loading, alert, empty or list content. The hook starts the service when day changes and invalidates old results on cleanup.
- The service chooses fixed rows by day, calls labelFor for each record, and resolves normalised records. The utility trims titles and supplies a fallback. Rendering never sees the service's raw fields.

## Function deep dives

- `loadSchedule(day)` returns a promise for normalised rows. Monday returns two objects, Tuesday returns an empty array, and Closed rejects with an error. It does not access React.
- `useSchedule(day)` takes a selected day and returns a view object. It associates a result with its initiating day so the next view never displays stale rows while waiting.
- `labelFor(record)` requires a title string, trims it and returns a display string. Validate the shape in the service when using an external payload.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Open Monday | loadSchedule('monday') | Design lab and Untitled session |
| Choose Tuesday | loadSchedule('tuesday') | No sessions |
| Choose Closed | Service rejects | Schedule closed |
| Return Monday | Trigger new request | Two normalised titles |

## Common mistakes in module boundaries

```jsx bad
function Page() {
  const rows = loadSchedule("monday");
  return <main>{rows}</main>;
}
function panel(config) {
  return config.fail ? null : useSchedule(config.day);
}
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Call and render the service promise during render | The view receives asynchronous data where it expects renderable rows. | Inspect the value. Let a hook own the request lifecycle. |
| Call a hook conditionally | Hook order can change between renders. | Keep calls at top level and put the guard inside the hook or split the component. |
| Import the page from the service | Data depends on presentation and may create a cycle. | Inspect imports. Keep the dependency direction from view toward data. |
