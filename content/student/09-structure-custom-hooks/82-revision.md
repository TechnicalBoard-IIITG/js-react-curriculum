# 7. Revision

## Summary

Use clear module boundaries to make state ownership and data flow explicit. Let custom hooks own React-specific reuse and keep pure transforms outside them. Read configuration as public input and practise against fixed service fixtures.

## Syntax reference

| Intent | Syntax |
| --- | --- |
| Default import | `import SchedulePage from './pages/SchedulePage.jsx'` |
| Named export | `export function useSchedule(day)` |
| Return a contract | `return { status, rows }` |
| Public Vite config | `import.meta.env.VITE_API_BASE` |
| Inject a service dependency | `getEvents({ request: fakeFetch })` |

## Glossary

- **Module boundary.** A deliberately small import and export surface.
- **Custom Hook.** A function with a use prefix that can compose Hooks.
- **Service.** A module that reads or adapts external data independently of React.
- **Fixture.** A fixed sample input with known outcomes.
- **Dependency injection.** Passing a replaceable dependency through a function argument.

## Mistakes checklist

- Avoid dependencies from services back into the view.
- Keep custom Hook calls unconditional within a component or Hook.
- Exercise empty and failed views through one service contract.
- Ship dummy env examples and keep actual credentials on a server.
- Check case-sensitive file paths before deployment.

## Self-assessment

1. Where should you validate raw event records?
2. Why do two useToggle calls retain separate values?
3. How does an injectable request make an HTTP error easier to test?

## Completion checklist

- [ ] I ran each worked example and can explain its trace.
- [ ] I completed Sets A to E and recorded how I checked each exercise.
- [ ] My three core projects meet their listed acceptance criteria.
- [ ] I reproduced and repaired at least three mistakes from this sheet.

## Official documentation

- [Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [Vite Env Variables and Modes](https://vite.dev/guide/env-and-mode)
- [MDN JavaScript Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
