# 3. Course Detail Finder

The route parameter identifies a record independently of the list order. A missing ID keeps an accessible recovery link back to the catalogue.

```json file="package.json" bundle=course-catalogue
{
  "name": "course-catalogue-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5",
    "react-router": "7.18.7"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=course-catalogue
import { createRoot } from "react-dom/client";
import { BrowserRouter, Link, Route, Routes, useParams } from "react-router";
const courses = [{ id: "css", title: "CSS clinic" }, { id: "js", title: "JS lab" }];
function List() {
  return <main><h1>Courses</h1><ul>{courses.map(course => (
    <li key={course.id}><Link to={`/course/${course.id}`}>{course.title}</Link></li>
  ))}</ul><Link id="unknown" to="/course/nope">Try unknown course</Link></main>;
}
function Course() {
  const { id } = useParams();
  const course = courses.find(item => item.id === id);
  return <main><h1>{course?.title ?? "Course missing"}</h1>
    <Link id="back" to="/">Catalogue</Link>
  </main>;
}
createRoot(document.getElementById("root")).render(<BrowserRouter><Routes>
  <Route path="/" element={<List />} />
  <Route path="/course/:id" element={<Course />} />
</Routes></BrowserRouter>);
```

```html file="index.html" bundle=course-catalogue page react spa steps="print h1 | click li:first-child>a | print h1 | click #back | click #unknown | print h1"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Course Detail Finder</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Courses
CSS clinic
Course missing
```
