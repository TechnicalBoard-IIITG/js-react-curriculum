# 5. Exercises

## Exercises and how to check them

Write down a prediction before opening the browser or terminal. Use the same fixture after every edit so you can connect an observed change to one decision.

## Set A. Comprehension

1. Compare a unit test, a component test and a real-browser check. **Accept when** you name one good example of each and explain which checks focus. **Hint:** start from what the observer needs to see.

2. Explain why tab order and accessible names provide different evidence. **Accept when** you describe both target discovery and keyboard flow. **Hint:** think about the same button when reaching it and when announcing it.

## Set B. Output prediction

1. With tea at 150 cents and two units, predict the result before and after selecting lunch at 450 cents. **Accept when** you name both input records and both outputs. **Hint:** multiply cents before doing any formatting.

## Set C. Implementation

1. Build a named help toggle that owns one Boolean and displays instructional text when expanded. **Accept when** it uses a native button and updates aria-expanded. **Hint:** start with a labelled button and a conditional paragraph.

## Set D. Debugging

1. Repair an assertion that clicks a class selector without awaiting and immediately reads internal state. **Accept when** the repaired test awaits a named interaction and checks visible behavior. **Hint:** query the rendered button by role.

## Set E. Challenges

1. Test the help toggle with keyboard only in Testing Library, then repeat by hand in the browser. **Accept when** Tab focuses the help button and Enter exposes the text. **Hint:** check document.activeElement before activation.
