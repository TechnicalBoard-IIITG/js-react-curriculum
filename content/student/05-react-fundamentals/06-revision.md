# 15. Revision

## Summary

Build a declarative view as a tree of JSX elements and reusable functions. Pass each component the data it needs. Derive displayed values from read-only inputs. Choose semantic HTML and keep data identity stable even when display order changes.

## Syntax reference

| Intent | Syntax |
|---|---|
| Mount an app | `createRoot(node).render(<App />)` |
| Insert a JS expression | `<p>{label}</p>` |
| Group without a wrapper | `<><h2>A</h2><p>B</p></>` |
| Destructure a default | `function Card({ role = "Guest" })` |
| Render a slot | `<section>{children}</section>` |
| Pass a Boolean | `<Badge active={false} />` |
| Render optionally | `count > 0 && <Badge />` |
| Choose between views | `active ? <Open /> : <Closed />` |
| Render an array | `rows.map(row => <Row key={row.id} />)` |

## Glossary

- **Element.** A React value describing what should appear in the tree.
- **Component.** A reusable function React evaluates to obtain a renderable result.
- **Props.** Read-only inputs passed to a component by its parent.
- **Children.** The prop holding content placed inside the caller's JSX tags.
- **Key.** Sibling identity used when React matches children across renders.
- **Fragment.** A group of children that creates no wrapper element in the DOM.
- **CSS Module.** A stylesheet whose exported class mapping uses locally scoped names.

## Mistakes checklist

- Check names, relative imports and closing tags when a file fails to transform.
- Inspect the console for objects used as text and Boolean flags passed as strings.
- Check that a block-bodied map returns an element and that its key comes from data.
- Exercise zero, null and empty inputs for each conditional.
- Find every wrapper's children slot and check semantic nesting in the Elements panel.

## Self-assessment

1. Draw the path from the module script tag to the mounted heading.
2. Explain why an array index can misidentify a child after sorting.
3. Write a component API that uses a title prop and a children slot.
4. Explain the value returned by `0 && <Notice />` and propose a Boolean comparison.
5. Name the first tool you would open for a JSX parse failure, a bad import, and a child render error.

## Completion checklist

- [ ] I can start, build and preview the Vite app.
- [ ] I completed exercises A to E and reran the fixtures after each fix.
- [ ] My three core projects meet their acceptance criteria.
- [ ] I can explain why each list key belongs to a record, not its current position.
- [ ] I can reproduce and repair a parse failure and a render failure.

## Official documentation

- [React Quick Start](https://react.dev/learn)
- [Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [Rendering Lists](https://react.dev/learn/rendering-lists)
- [Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [React DOM createRoot](https://react.dev/reference/react-dom/client/createRoot)
- [Getting Started with Vite](https://vite.dev/guide/)
- [Vite Static Asset Handling](https://vite.dev/guide/assets)
- [MDN details element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)
