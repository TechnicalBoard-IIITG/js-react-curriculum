# 2. Course Price Cards

Keep parsing and formatting in a plain function that accepts integer cents. The reusable CourseCard renders the output, while the entry selects which fixtures appear.

```json file="package.json" bundle=course-price
{
  "name": "course-price-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```js file="src/utils/price.js" bundle=course-price
const usd = new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" });
export function priceLabel(cents) {
  return Number.isInteger(cents) && cents >= 0
    ? usd.format(cents / 100) : "Price unavailable";
}
```

```jsx file="src/components/CourseCard.jsx" bundle=course-price
import { priceLabel } from "../utils/price.js";
export function CourseCard({ title, cents }) {
  return <article><h2>{title}</h2><p>{priceLabel(cents)}</p></article>;
}
```

```jsx file="src/main.jsx" bundle=course-price
import { createRoot } from "react-dom/client";
import { CourseCard } from "./components/CourseCard.jsx";
const courses = [["HTML", 0], ["React", 1250], ["Design", null]];
createRoot(document.getElementById("root")).render(<main>
  <h1>Course prices</h1>
  {courses.map(([title, cents]) => <CourseCard key={title} {...{ title, cents }} />)}
</main>);
```

```html file="index.html" bundle=course-price page react steps="print article:nth-of-type(1) | print article:nth-of-type(2) | print article:nth-of-type(3)"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Course Price Cards</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
HTML /  / $0.00
React /  / $12.50
Design /  / Price unavailable
```
