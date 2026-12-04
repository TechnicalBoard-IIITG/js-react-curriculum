---
number: 11
title: Answer Key for Debugging, Testing, and Accessibility
subtitle: Exercise solutions and runnable reference implementations
track: instructor
kind: instructor
label: INSTRUCTOR ANSWER KEY - SHEET 11
time: Do not distribute to students
edition: Instructor edition
goals:
  - Check exercise reasoning against verified examples
  - Run each reference implementation against fixed inputs
---

# 1. Exercise Solutions

Grade against the observed outcomes and the student's explanation. The code and browser outputs printed here are checked by the build validator.

## Set A. Comprehension

A unit test checks a calculation such as cents times quantity. A component test renders a form and interacts with it. A real browser can check the document's native tab order, focus restoration and layout. A name identifies a control to a user; tab order describes how the user gets to it.

## Set B. Output prediction

Tea at 150 times 2 gives 300 cents. Lunch at 450 times 2 gives 900 cents.

## Set C. Implementation

A real button owns its click action without extra keyboard handlers. Render a paragraph from the current Boolean and pass that Boolean to aria-expanded.

## Set D. Debugging

Use getByRole with its accessible name. Await user.click before making an assertion against the expanded control and paragraph.

## Set E. Challenges

Create a user instance and use tab and keyboard. The DOM check demonstrates focus moving to the named button in jsdom. Repeat the interaction in a browser for real focus behavior.

## Executed keyboard interaction test

```json file="package.json" bundle=testing-exercises11 noemit
{
  "name": "testing-exercises11-reference",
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

```jsx file="example.test.jsx" bundle=testing-exercises11 noemit vitest
import React, { useState } from "react";
import { afterEach, expect, test } from "vitest";
import { cleanup, render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
afterEach(cleanup);
function ShowHelp() {
  const [open, setOpen] = useState(false);
  return <>
    <button aria-expanded={open} onClick={() => setOpen(v => !v)}>
      Show help
    </button>
    {open && <p>Use Tab to move between controls.</p>}
  </>;
}
test("expands help using the keyboard", async () => {
  const user = userEvent.setup();
  render(<ShowHelp />);
  const button = screen.getByRole("button", { name: "Show help" });
  expect(button.getAttribute("aria-expanded")).toBe("false");
  await user.tab();
  expect(document.activeElement).toBe(button);
  await user.keyboard("{Enter}");
  expect(button.getAttribute("aria-expanded")).toBe("true");
  expect(screen.getByText("Use Tab to move between controls.")).toBeTruthy();
});
```

```output
PASS expands help using the keyboard
```
