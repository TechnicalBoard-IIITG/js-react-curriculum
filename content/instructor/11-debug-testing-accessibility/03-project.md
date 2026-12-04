# 4. Test a Named Toggle

Drive the toggle through its accessible name. By asserting the aria-pressed attribute and the visible result you verify both its semantics and what the user sees.

```json file="package.json" bundle=label-tested-toggle
{
  "name": "label-tested-toggle-reference",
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

```jsx file="example.test.jsx" bundle=label-tested-toggle vitest
import React, { useState } from "react";
import { afterEach, expect, test } from "vitest";
import { cleanup, render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
afterEach(cleanup);
function Captions() {
  const [active, setActive] = useState(false);
  return <><button aria-pressed={active} onClick={() => setActive(v => !v)}>
    Captions
  </button><p role="status">Captions {active ? "on" : "off"}</p></>;
}
test("toggles captions twice", async () => {
  const user = userEvent.setup();
  render(<Captions />);
  const toggle = screen.getByRole("button", { name: "Captions" });
  await user.click(toggle);
  expect(toggle.getAttribute("aria-pressed")).toBe("true");
  expect(screen.getByRole("status").textContent).toBe("Captions on");
  await user.click(toggle);
  expect(toggle.getAttribute("aria-pressed")).toBe("false");
  expect(screen.getByRole("status").textContent).toBe("Captions off");
});
```

```output
PASS toggles captions twice
```
