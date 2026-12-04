# 13. Exercises

Keep separate files for each implementation or debugging exercise. Use the same Vite mount files from Section 3. Record what you expect to see, what you actually see, and the smallest code change that explains a difference.

## Exercises by objective

Use sets A and B to check predictions, sets C and D to build and repair views, and set E to test the same design against reordered or unusual data.

## Set A. Comprehension

1. Describe how an HTML mount node, Vite, a JSX element and React DOM cooperate to show a heading. **Accept when** you can order the four parts and explain what each contributes. **Hint:** start with the script tag.
2. Explain the difference between a component function, an element created using that component, and the result of evaluating it. **Accept when** you can point to each in the roster example. **Hint:** examine the call site and the return.
3. Explain why sibling keys differ from visible text and what happens when list order changes. **Accept when** your example includes two people with the same name but unique IDs. **Hint:** think about the view before and after sorting.
4. Compare a composition slot with an explicit prop. **Accept when** your example explains how the wrapper receives both a heading and inner markup. **Hint:** trace the tags at the call site.
5. Explain when a destructuring default applies and how null reaches a component. **Accept when** you consider omitted, undefined, null and an empty string. **Hint:** repeat the experiment in ordinary JavaScript first.

## Set B. Output prediction

For each prompt, write exact visible strings in DOM order and indicate how many elements of the requested type exist. Then assemble a page and compare your predictions. The key supplies the executed cases.

### B1. Defaults and explicit values

```jsx
function Label({ name = "Guest", active }) {
  return <p>{name} / {active ? "open" : "closed"}</p>;
}
const view = (
  <>
    <Label active />
    <Label name="Maya" active={false} />
    <Label name="" active />
  </>
);
```

**Accept when** you account for all three paragraphs including the empty name. **Hint:** an empty string is a provided value.

### B2. Logical operators

```jsx
function Receipt({ count }) {
  return <p>{count && <strong>{count} units</strong>}</p>;
}
const view = <><Receipt count={0} /><Receipt count={2} /></>;
```

**Accept when** you predict both text values and the count of `strong` elements. **Hint:** evaluate the JavaScript expression before reasoning about React.

### B3. Filtering and identity

```jsx
const tags = [
  { id: "01", text: "UI", visible: true },
  { id: "02", text: "API", visible: false },
  { id: "03", text: "UI", visible: true },
];
const view = <ul>{tags.filter(t => t.visible).map(t => (
  <li key={t.id}>{t.text}</li>
))}</ul>;
```

**Accept when** you predict the ordered list texts and the keys of both JSX elements. **Hint:** a key never appears as list item text unless you print it separately.

## Set C. Implementation

1. **Session badge.** Build `SessionBadge` taking `title` and `seats`. Use `Untitled` for a missing or whitespace-only title, `Full` for zero seats and `N seats left` otherwise. **Accept when** fixtures with undefined title and 0, blank title and 2, and `"React"` with 4 show the prescribed strings in headings and paragraphs. **Hint:** normalise the string before selecting a view.
2. **Notice panel.** Make a `Notice` with a heading prop and a children slot. Use it for two views, one containing a paragraph and one an unordered list. **Accept when** both titles appear, the list items remain list items, and the content appears once per notice. **Hint:** treat the notice as the layout and the caller as the content owner.

## Set D. Debugging

### D1. A list with no children

```jsx bad
function Roster({ people }) {
  return (
    <ul>{people.map(person => {
      <li key={person.id}>{person.name}</li>;
    })}</ul>
  );
}
```

**Accept when** two records produce two named list items in order and you explain the previous return value. **Hint:** temporarily log the result of the map.

### D2. A component rejecting its child

```jsx bad
function Teacher({ person }) {
  return <h2>{person}</h2>;
}
const input = <Teacher person={{ name: "Nia" }} />;
```

**Accept when** the heading says `Nia` and you explain which value caused the error. **Hint:** inspect the object shape using the component's inputs.

## Set E. Challenges

1. **Feature sections.** Write `SectionList` for an array of objects with stable IDs, labels and visibility flags. Visible sections use a `Section` wrapper that accepts children. With no visible sections, show `No sections`. **Accept when** the same label can appear twice, reversing data reverses display order, and empty input shows the fallback without an empty list. **Hint:** store the filtered array before choosing a branch.
2. **Zero is a score.** Render grades from records where a score is either a number from 0 to 100 or `null`. Use `Pending` for null, `0/100` at zero and `N/100` elsewhere. **Accept when** pending tries, zero and 100 all display distinctly and both duplicates and name order are preserved. **Hint:** give absent data an explicit sentinel.
