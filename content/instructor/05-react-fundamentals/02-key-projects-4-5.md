# 6. Team Directory

Render the official team list even when a team has no members. Use a link only when local sample contact data exists and let the card own the fallback message. A person assigned to an unlisted team stays outside the listed groups.

```json file="package.json" bundle=directory
{
  "name": "directory-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```js file="src/roster.js" bundle=directory
export const teams = [
  { id: "design", name: "Design" },
  { id: "engineering", name: "Engineering" },
  { id: "support", name: "Support" },
];
export const members = [
  { id: "ari1", team: "design", name: "Ari", email: "ari@example.com" },
  { id: "ari2", team: "engineering", name: "Ari" },
  { id: "visitor", team: null, name: "Visitor" },
];
```

```jsx file="src/main.jsx" bundle=directory
import { createRoot } from "react-dom/client";
import { members, teams } from "./roster.js";
function MemberCard({ name, email }) {
  return (
    <li><h3>{name}</h3>
      {email ? <a href={`mailto:${email}`}>{email}</a> : <p>Contact unavailable</p>}
    </li>
  );
}
function Team({ team, people }) {
  return (
    <section><h2>{team.name}</h2>
      {people.length > 0
        ? <ul>{people.map(person => <MemberCard key={person.id} {...person} />)}</ul>
        : <p>No members</p>}
    </section>
  );
}
createRoot(document.getElementById("root")).render(
  <main><h1>Team directory</h1>
    {teams.map(team => (
      <Team key={team.id} team={team}
        people={members.filter(member => member.team === team.id)} />
    ))}
  </main>
);
```

```html file="index.html" bundle=directory page react steps="print section:nth-of-type(1) | print section:nth-of-type(2) | print section:nth-of-type(3) | eval document.querySelector('li a').getAttribute('href')"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Team Directory</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Design / Ari / ari@example.com
Engineering / Ari /  / Contact unavailable
Support /  / No members
mailto:ari@example.com
```

# 7. Dashboard Layout

Keep navigation tied to stable section IDs. A Panel owns its heading and children position, so both metrics and activities share the same layout. Test the zero metric and the empty view using the fixture link. Check the wide and narrow arrangements in your browser.

```json file="package.json" bundle=dashboard
{
  "name": "dashboard-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```css file="src/style.css" bundle=dashboard
body { font: 1rem system-ui; margin: 1rem; }
main { display: grid; grid-template-columns: minmax(0, 1fr); gap: 1rem; }
section { border: 1px solid #767676; padding: 1rem; overflow-wrap: anywhere; }
@media (min-width: 44rem) {
  main { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
```

```jsx file="src/main.jsx" bundle=dashboard
import { createRoot } from "react-dom/client";
import "./style.css";
const metrics = [
  { id: "tasks", label: "Tasks open", value: 0 },
  { id: "study", label: "Study sessions", value: 3 },
];
const activities = [{ id: "lab", label: "Finished the component lab" }];
function Panel({ id, title, children }) {
  return <section><h2 id={id}>{title}</h2>{children}</section>;
}
function ActivityList({ items }) {
  if (!items.length) return <p id="empty">No activity yet</p>;
  return <ul>{items.map(item => <li key={item.id}>{item.label}</li>)}</ul>;
}
function Dashboard({ entries }) {
  return (
    <>
      <header><h1>Study group dashboard</h1>
        <nav aria-label="Dashboard">
          <a href="#metrics">Metrics</a>{" "}<a href="#recent">Recent activity</a>
        </nav>
      </header>
      <main>
        <Panel id="metrics" title="Metrics">
          <ul>{metrics.map(metric => (
            <li key={metric.id}>{metric.label}: {metric.value}</li>
          ))}</ul>
        </Panel>
        <Panel id="recent" title="Recent activity"><ActivityList items={entries} />
        </Panel>
      </main>
      <footer><a id="empty-fixture" href="?empty">Try empty activity</a></footer>
    </>
  );
}
const empty = new URLSearchParams(location.search).has("empty");
createRoot(document.getElementById("root")).render(
  <Dashboard entries={empty ? [] : activities} />
);
```

```html file="index.html" bundle=dashboard page react steps="print main>section:first-child | print main>section:last-child | eval [...document.querySelectorAll('nav a')].every(a=>document.querySelector(a.hash)) | click #empty-fixture | print #empty"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dashboard Layout</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Metrics / Tasks open: 0 / Study sessions: 3
Recent activity / Finished the component lab
True
No activity yet
```
