# 7. Revision

## Summary

A render sees one snapshot. Event handlers schedule replacements or pure updaters. Controlled fields mirror state. Lift shared state to a common parent, replace changed objects, and calculate simple derived values during rendering.

## Syntax reference

| Intent | Syntax |
| --- | --- |
| Declare a state slot | `const [n, setN] = useState(0)` |
| Update from previous | `setN(n => n + 1)` |
| Handle submit | `<form onSubmit={save}>` |
| Control input | `value={draft}` and `onChange={edit}` |
| Control checkbox | `checked={done}` and `onChange={toggle}` |
| Copy records | `rows.map(row => ({ ...row }))` |

## Glossary

- **Snapshot.** The state values available to one evaluation.
- **Controlled field.** A field whose current value or checked status comes from React state.
- **Updater.** A function computing the next state from pending state.
- **Derived data.** A value computed from already available inputs.
- **Lifting state.** Moving the owner to a common parent so several children use the same value.

## Mistakes checklist

- Avoid running a setter during render.
- Use functional updates when the next result depends on pending state.
- Bind checkbox state through checked.
- Prevent navigation in the submit handler.
- Copy each changed level of a nested value.

## Self-assessment

1. What will the original handler read directly after a setter call?
2. Why does spreading only the outer array leave nested records shared?
3. When should a draft and a saved value be distinct state slots?

## Completion checklist

- [ ] I ran each worked example and can explain its trace.
- [ ] I completed Sets A to E and recorded how I checked each exercise.
- [ ] My three core projects meet their listed acceptance criteria.
- [ ] I reproduced and repaired at least three mistakes from this sheet.

## Official documentation

- [useState](https://react.dev/reference/react/useState)
- [useRef](https://react.dev/reference/react/useRef)
- [State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [Responding to Events](https://react.dev/learn/responding-to-events)
- [React input](https://react.dev/reference/react-dom/components/input)
- [Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
