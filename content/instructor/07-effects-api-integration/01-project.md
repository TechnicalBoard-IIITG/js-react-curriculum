# 2. Document Title Switcher

The displayed project controls the document title only while the preview is mounted. Cleanup restores the caller's title. A parent toggle gives a simple way to verify cleanup.

```json file="package.json" bundle=title-switcher
{
  "name": "title-switcher-reference",
  "private": true,
  "type": "module",
  "scripts": {"dev": "vite", "build": "vite build", "preview": "vite preview"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {"vite": "^8.0.0"}
}
```

```jsx file="src/main.jsx" bundle=title-switcher
import { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
function Preview({ topic }) {
  useEffect(() => {
    const original = document.title;
    document.title = `Preview: ${topic}`;
    return () => { document.title = original; };
  }, [topic]);
  return <p>{topic}</p>;
}
function App() {
  const [topic, setTopic] = useState("React");
  const [visible, setVisible] = useState(true);
  return <main><h1>Preview</h1>
    <label>Topic <select id="topic" value={topic}
      onChange={e => setTopic(e.target.value)}>
      <option>React</option><option>Testing</option>
    </select></label>
    <button onClick={() => setVisible(v => !v)}>
      {visible ? "Hide preview" : "Show preview"}
    </button>
    {visible && <Preview topic={topic} />}
  </main>;
}
createRoot(document.getElementById("root")).render(<App />);
```

```html file="index.html" bundle=title-switcher page react steps="eval document.title | select #topic Testing | eval document.title | click button | eval document.title"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Document Title Switcher</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

```output
Preview: React
Preview: Testing
Document Title Switcher
```
