# 7. Revision

## Summary

Context allows scoped values to reach distant descendants. A reducer describes legal state transitions and supports focused tests. Keep only authoritative values in state, compute summaries from them and persist a validated slice outside render and reducers.

## Syntax reference

| Intent | Syntax |
| --- | --- |
| Create a context | `const UserContext = createContext(null)` |
| Supply a value | `<UserContext value={user}>…` |
| Read context | `const user = useContext(UserContext)` |
| Declare a reducer | `const [state, send] = useReducer(reduce, init)` |
| Request a transition | `send({ type: 'reset' })` |

## Glossary

- **Context.** A scoped channel for a value shared through a tree.
- **Provider.** An ancestor supplying the channel's value.
- **Reducer.** A pure function producing the next state for a named action.
- **Dispatch.** The function that requests a transition.
- **Persistence.** Saving values beyond the life of one mounted tree.

## Mistakes checklist

- Keep a reducer free of browser writes and mutations.
- Test the fallback outside a provider deliberately.
- Validate both type and value before accepting saved data.
- Keep duplicate summaries out of state.
- Handle unsupported or unknown action types explicitly.

## Self-assessment

1. What makes reducers easy to test as plain functions?
2. How can an explicit undefined provider differ from no provider?
3. Where should writes happen when persisting a reducer-owned array?

## Completion checklist

- [ ] I ran each worked example and can explain its trace.
- [ ] I completed Sets A to E and recorded how I checked each exercise.
- [ ] My three core projects meet their listed acceptance criteria.
- [ ] I reproduced and repaired at least three mistakes from this sheet.

## Official documentation

- [createContext](https://react.dev/reference/react/createContext)
- [useContext](https://react.dev/reference/react/useContext)
- [useReducer](https://react.dev/reference/react/useReducer)
- [Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context)
- [MDN localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
