# 7. Revision

## Summary

An Effect connects a committed view to its external environment. Cleanup mirrors setup. Distinguish the current request from outdated ones, convert responses into UI states, and reset pagination when the effective filter changes.

## Syntax reference

| Intent | Syntax |
| --- | --- |
| Synchronise | `useEffect(setup, [input])` |
| Cancel | `const ctrl = new AbortController()` |
| Pass a signal | `fetch(url, { signal: ctrl.signal })` |
| Check status | `if (!response.ok) throw new Error()` |
| Schedule a timer | `const id = setTimeout(work, 200)` |

## Glossary

- **Effect.** React synchronisation after a commit.
- **Cleanup.** A function that stops or reverses the matching setup.
- **Race.** A result that depends on which concurrent operation finishes first.
- **Debounce.** Wait for a quiet interval before processing the latest input.
- **Offset.** Zero-based position of the first item on a page.

## Mistakes checklist

- Keep derived values in render.
- Check that old setup cleans up before new setup.
- Handle HTTP status before parsing a success body.
- Make loading, empty and failure observable in fixtures.
- Clear timeouts and reset page for changed filters.

## Self-assessment

1. When is a click handler sufficient?
2. How would you prove a slow response cannot replace a new one?
3. What changes together when a learner narrows the query from the final page?

## Completion checklist

- [ ] I ran each worked example and can explain its trace.
- [ ] I completed Sets A to E and recorded how I checked each exercise.
- [ ] My three core projects meet their listed acceptance criteria.
- [ ] I reproduced and repaired at least three mistakes from this sheet.

## Official documentation

- [useEffect](https://react.dev/reference/react/useEffect)
- [StrictMode](https://react.dev/reference/react/StrictMode)
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [MDN Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
