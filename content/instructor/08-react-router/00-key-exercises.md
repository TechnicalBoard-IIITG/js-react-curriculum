---
number: 08
title: Answer Key for React Router and Multi-page Applications
subtitle: Exercise solutions and runnable reference implementations
track: instructor
kind: instructor
label: INSTRUCTOR ANSWER KEY - SHEET 08
time: Do not distribute to students
edition: Instructor edition
goals:
  - Check exercise reasoning against verified examples
  - Run each reference implementation against fixed inputs
---

# 1. Exercise Solutions

Grade against the observed outcomes and the student's explanation. The code and browser outputs printed here are checked by the build validator.

## Set A. Comprehension

A client link changes browser history and lets the mounted router match the path. A refresh requests a document from the host, which must serve the app HTML. A wildcard covers an unmatched pattern. A matched pattern with an unknown ID needs lookup handling inside that page.

## Set B. Output prediction

Rooms remains the parent heading. The root index shows Choose a room. The detail shows Design room.

## Set C. Implementation

Give the relative child route rooms/:room and resolve its string param in a data lookup. Link to /rooms/a and render the found title.

## Set D. Debugging

Add an Outlet inside the parent. The route can match correctly while the parent forgets to render the active child.

## Set E. Challenges

Read day through useSearchParams. Use the setter to write fri and derive the Friday label only when it is present. The same location works after a hard refresh with the host fallback.

## Browser-verified room lab

```jsx file="src/main.jsx" bundle=key08 noemit
import { createRoot } from "react-dom/client";
import {
  BrowserRouter, Link, Outlet, Route, Routes, useParams, useSearchParams,
} from "react-router";
const rooms = { a: "Design room", b: "Testing room" };
function Layout() {
  return <main><h1>Rooms</h1>
    <Link id="a" to="/rooms/a">Room A</Link>{" "}
    <Link id="bogus" to="/rooms/nope">Unknown</Link>
    <Outlet />
  </main>;
}
function Detail() {
  const { room } = useParams();
  const [params, setParams] = useSearchParams();
  const day = params.get("day") === "fri" ? "Friday" : "Today";
  return <section><h2>{rooms[room] ?? "Room missing"}</h2>
    <p>{day}</p>
    <button onClick={() => setParams({ day: "fri" })}>Friday</button>
  </section>;
}
createRoot(document.getElementById("root")).render(<BrowserRouter><Routes>
  <Route path="/" element={<Layout />}>
    <Route index element={<h2>Choose a room</h2>} />
    <Route path="rooms/:room" element={<Detail />} />
  </Route>
  <Route path="*" element={<h1>Not found</h1>} />
</Routes></BrowserRouter>);
```

```html file="index.html" bundle=key08 noemit page react spa steps="print h2 | click #a | print h2 | click button | print p | reload | print p | click #bogus | print h2"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Router exercise lab</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Choose a room
Design room
Friday
Friday
Room missing
```
