# 3. Write Tests Around User-Visible Behavior

A unit test checks a function or module in isolation. A component test renders a small view and exercises it through controls. A browser smoke test checks a deployed or built app in an actual browser. Pick the smallest level that reproduces the problem and cover a normal case plus a boundary. Test what a person can perceive or do.

## Syntax and worked example

In a Vite React project add Vitest, jsdom, and React Testing Library, then save the two files below. Run `npx vitest run --environment jsdom`. The checked output lists passing test names. The ordinary Vitest terminal output also reports timing and counts.

```bash
npm install -D vitest jsdom
npm install -D @testing-library/react @testing-library/dom @testing-library/user-event
```


```jsx file="src/Counter.jsx" bundle=tests11 noemit
import React, { useState } from "react";
export function Counter({ limit }) {
  const [value, setValue] = useState(0);
  return <main>
    <p role="status">{value} registered</p>
    <button disabled={value >= limit}
      onClick={() => setValue(n => Math.min(limit, n + 1))}>Register</button>
  </main>;
}
```

```jsx file="example.test.jsx" bundle=tests11 vitest noemit
import React from "react";
import { afterEach, expect, test } from "vitest";
import { cleanup, render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Counter } from "./src/Counter.jsx";
afterEach(cleanup);

test("registers one seat", async () => {
  const user = userEvent.setup();
  render(<Counter limit={2} />);
  await user.click(screen.getByRole("button", { name: "Register" }));
  expect(screen.getByRole("status").textContent).toBe("1 registered");
});

test("starts disabled with zero seats", () => {
  render(<Counter limit={0} />);
  expect(screen.getByRole("button", { name: "Register" }).disabled).toBe(true);
});
```

```output
PASS registers one seat
PASS starts disabled with zero seats
```

## Walk through the example

- Counter uses local state, a named button and a status element. A limit of zero disables the button from the first render.
- The test imports Vitest assertions and registers cleanup after each case. The first case creates a user instance, renders the counter, awaits the click and checks the new visible status.
- The second tests a boundary without interaction. It looks for the same accessible button name and checks the browser property directly.

## Function deep dives

- `test(name, callback)` registers a Vitest case. An async callback returns a promise and Vitest waits for it. `expect(actual).toBe(expected)` makes an identity comparison suitable for a string or Boolean.
- `render(element)` mounts a React element and returns helpers for that render. `screen.getByRole(role, { name })` returns exactly one matching accessible element and throws when there are none or several. Prefer `queryByRole` for intentional absence and `findByRole` for asynchronous appearance.
- `userEvent.setup()` creates an input interaction session. `user.click(element)` returns a promise. Await it so assertions observe the result after the interaction. `cleanup()` removes mounted views between cases.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| Case 1 arrange | limit 2 | Enabled Register |
| Case 1 act | User clicks once | 1 registered |
| Case 2 arrange | limit 0 | Register disabled |

## Common mistakes in component test design

```jsx bad
render(<Counter limit={2} />);
user.click(document.querySelector(".button-primary"));
expect(state.count).toBe(1);
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Select a styling class | A rename breaks the test even though the control works. | Query by role and accessible name. |
| Forget to await user interaction | The assertion may see pre-click state. | Await the promise and assert visible behavior after it resolves. |
| Inspect implementation state | The test can fail after a harmless refactor and misses what the user sees. | Assert the published status and availability of the control. |
