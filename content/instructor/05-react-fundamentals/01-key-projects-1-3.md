# 3. Profile Card Generator

Keep data separate from the card. Normalise blank names before computing initials. Slice words before taking the first character, so a long name contributes at most two initials. The avatar repeats information in the heading, so hide it from assistive technology. The fixture check includes the two-letter, single-letter, blank-role, and missing-bio cases.

```json file="package.json" bundle=profile
{
  "name": "profile-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```js file="src/profiles.js" bundle=profile
export const profiles = [
  { id: "a", name: "Ava Shah", role: "Mentor", bio: "Runs the makers lab." },
  { id: "k", name: "Ken", role: "  " },
];
```

```css file="src/style.css" bundle=profile
body { font: 1rem system-ui; margin: 2rem; }
.card { border: 1px solid #617883; padding: 1rem; margin-block: 1rem; }
.avatar { background: #d9eff1; padding: .25rem .5rem; }
```

```jsx file="src/main.jsx" bundle=profile
import { createRoot } from "react-dom/client";
import { profiles } from "./profiles.js";
import "./style.css";
function ProfileCard({ name, role, bio }) {
  const displayName = name?.trim() || "Member";
  const initials = displayName.split(/\s+/).slice(0, 2)
    .map(word => word[0].toUpperCase()).join("");
  return (
    <article className="card">
      <span className="avatar" aria-hidden="true">{initials}</span>
      <h2>{displayName}</h2>
      <p>{role?.trim() || "Guest"}</p>
      {Boolean(bio?.trim()) && <p className="bio">{bio}</p>}
    </article>
  );
}
createRoot(document.getElementById("root")).render(
  <main><h1>Mentor profiles</h1>
    {profiles.map(profile => <ProfileCard key={profile.id} {...profile} />)}
  </main>
);
```

```html file="index.html" bundle=profile page react steps="print article:nth-of-type(1) | print article:nth-of-type(2) | eval document.querySelectorAll('.bio').length"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Profile Card Generator</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
AS / Ava Shah /  / Mentor /  / Runs the makers lab.
K / Ken /  / Guest
1
```

# 4. Product Catalogue

Keep prices in cents while filtering and display prices consistently using Intl.NumberFormat. The first case shows two stocked items and a zero price. The fixture link passes an empty list to the same component without changing its logic.

```json file="package.json" bundle=catalogue
{
  "name": "catalogue-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```css file="src/style.css" bundle=catalogue
body { font: 1rem system-ui; margin: 2rem; }
ul { display: grid; gap: 1rem; padding: 0; list-style: none; }
li { border: 1px solid #767676; padding: 1rem; }
@media (min-width: 42rem) { ul { grid-template-columns: repeat(2, 1fr); } }
```

```jsx file="src/main.jsx" bundle=catalogue
import { createRoot } from "react-dom/client";
import "./style.css";
const currency = new Intl.NumberFormat("en-US", {
  style: "currency", currency: "USD",
});
const products = [
  { id: "n", name: "Notebook", cents: 350, stocked: true },
  { id: "s", name: "Sticker", cents: 0, stocked: true },
  { id: "p", name: "Sold out", cents: 125, stocked: false },
];
function ProductCard({ name, cents }) {
  return <li><h2>{name}</h2><p>{currency.format(cents / 100)}</p></li>;
}
function Catalogue({ items }) {
  const visible = items.filter(item => item.stocked);
  if (visible.length === 0) return <p id="empty">No products available</p>;
  return (
    <>
      <p id="count">{visible.length} products</p>
      <ul>{visible.map(item => <ProductCard key={item.id} {...item} />)}</ul>
    </>
  );
}
const empty = new URLSearchParams(location.search).has("empty");
createRoot(document.getElementById("root")).render(
  <main>
    <h1>Campus catalogue</h1>
    <a id="empty-fixture" href={empty ? "?" : "?empty"}>
      {empty ? "Show stocked catalogue" : "Try empty catalogue"}
    </a>
    <Catalogue items={empty ? [] : products} />
  </main>
);
```

```html file="index.html" bundle=catalogue page react steps="print #count | print ul | click #empty-fixture | print #empty"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Product Catalogue</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
2 products
Notebook /  / $3.50 /  / Sticker /  / $0.00
No products available
```

# 5. FAQ Accordion

The browser owns the details element's disclosure state. Enter on the summary toggles open. Verify both the state property and the answer's rendered visibility. The last case activates the empty fixture.

```json file="package.json" bundle=faq
{
  "name": "faq-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=faq
import { createRoot } from "react-dom/client";
const questions = [
  { id: "join", question: "Can I join?", answer: "Anyone can join." },
  { id: "visit", question: "Can I visit?", answer: "Visits are on Friday." },
];
function FAQItem({ question, answer }) {
  return <details><summary>{question}</summary><p>{answer}</p></details>;
}
function FAQ({ entries }) {
  if (entries.length === 0) return <p id="empty">No questions yet</p>;
  return entries.map(entry => <FAQItem key={entry.id} {...entry} />);
}
const empty = new URLSearchParams(location.search).has("empty");
createRoot(document.getElementById("root")).render(
  <main><h1>Club FAQ</h1>
    <a id="empty-fixture" href={empty ? "?" : "?empty"}>
      {empty ? "Show questions" : "Try empty FAQ"}
    </a>
    <FAQ entries={empty ? [] : questions} />
  </main>
);
```

```html file="index.html" bundle=faq page react steps="eval document.querySelector('details').open | press details:first-of-type>summary Enter | eval document.querySelector('details').open | print details:first-of-type>p | press details:first-of-type>summary Enter | eval document.querySelector('details').open | click #empty-fixture | print #empty"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>FAQ Accordion</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
False
True
Anyone can join.
False
No questions yet
```
