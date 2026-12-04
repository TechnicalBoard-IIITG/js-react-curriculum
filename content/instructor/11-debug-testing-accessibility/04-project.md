# 5. Async Notice Tests

Inject an asynchronous fixture rather than testing against a live service. Await the user interaction and then await the resulting status or alert. Cover both branches with separate test cases.

```json file="package.json" bundle=async-notice-tests
{
  "name": "async-notice-tests-reference",
  "private": true,
  "type": "module",
  "scripts": {"test": "vitest run --environment jsdom"},
  "dependencies": {"react": "19.2.5", "react-dom": "19.2.5"},
  "devDependencies": {
    "vitest": "5.1.2",
    "jsdom": "31.0.1",
    "@testing-library/react": "16.3.3",
    "@testing-library/dom": "^10.4.1",
    "@testing-library/user-event": "^14.6.1"
  }
}
```

```jsx file="example.test.jsx" bundle=async-notice-tests vitest
import React, { useState } from "react";
import { afterEach, expect, test } from "vitest";
import { cleanup, render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
afterEach(cleanup);
function Notice({ load }) {
  const [state, setState] = useState({ kind: "idle" });
  async function read() {
    setState({ kind: "loading" });
    try { setState({ kind: "ready", text: await load() }); }
    catch { setState({ kind: "error" }); }
  }
  return <>
    <button onClick={read} disabled={state.kind === "loading"}>Load notice</button>
    {state.kind === "ready" && <p role="status">{state.text}</p>}
    {state.kind === "error" && <p role="alert">Server unavailable</p>}
  </>;
}
test("announces the loaded notice", async () => {
  const user = userEvent.setup();
  render(<Notice load={async () => "Room changed"} />);
  await user.click(screen.getByRole("button", { name: "Load notice" }));
  expect((await screen.findByRole("status")).textContent).toBe("Room changed");
});
test("announces a fallback on rejection", async () => {
  const user = userEvent.setup();
  const reject = async () => { throw new Error("Fixture failure"); };
  render(<Notice load={reject} />);
  await user.click(screen.getByRole("button", { name: "Load notice" }));
  expect((await screen.findByRole("alert")).textContent).toBe("Server unavailable");
});
```

```output
PASS announces the loaded notice
PASS announces a fallback on rejection
```
