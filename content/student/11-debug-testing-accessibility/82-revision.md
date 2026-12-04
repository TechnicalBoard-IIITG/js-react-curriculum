# 7. Revision

## Summary

Start debugging with expected and actual outcomes. Trace the smallest relevant behavior with appropriate tools. Use fixed fixture data and user-facing queries. Verify that a person can name, reach, activate and recover from errors in key controls.

## Syntax reference

| Intent | Syntax |
| --- | --- |
| Mount test input | `render(<Counter limit={2} />)` |
| Find an accessible control | `screen.getByRole('button', { name: 'Save' })` |
| Simulate user action | `await user.click(button)` |
| Assert a value | `expect(actual).toBe(expected)` |
| Give a field its label | `<label htmlFor='name'>Name</label>` |

## Glossary

- **Reproduction.** A fixed sequence that consistently shows a failure.
- **Assertion.** A check comparing observed behavior with an expectation.
- **Accessible name.** The name exposed to assistive technology for a control.
- **Focus.** The element currently receiving keyboard interaction.
- **Fixture.** Known inputs that make a test repeatable.

## Mistakes checklist

- Prefer semantic selectors in UI tests.
- Await asynchronous interactions and assertions.
- Use visible labels and real buttons.
- Check keyboard flow and focus restoration in a real browser.
- Keep private values out of diagnostic output.

## Self-assessment

1. Why can a test pass in jsdom and still miss a layout problem?
2. When should you use findByRole instead of getByRole?
3. How would you diagnose a control visible on screen but absent from keyboard order?

## Completion checklist

- [ ] I ran each worked example and can explain its trace.
- [ ] I completed Sets A to E and recorded how I checked each exercise.
- [ ] My three core projects meet their listed acceptance criteria.
- [ ] I reproduced and repaired at least three mistakes from this sheet.

## Official documentation

- [Chrome DevTools JavaScript debugging](https://developer.chrome.com/docs/devtools/javascript)
- [React Developer Tools](https://react.dev/learn/react-developer-tools)
- [Vitest guide](https://vitest.dev/guide/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [W3C Forms Labels](https://www.w3.org/WAI/tutorials/forms/labels/)
- [W3C Keyboard Accessibility](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)
