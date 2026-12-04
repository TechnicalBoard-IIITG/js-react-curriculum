# 5. Exercises

## Exercises and how to check them

Write down a prediction before opening the browser or terminal. Use the same fixture after every edit so you can connect an observed change to one decision.

## Set A. Comprehension

1. Classify document title updates, a Submit click and a subtotal calculation. **Accept when** you name one Effect, one handler and one derived calculation. **Hint:** ask what causes each operation.

2. Explain why dependencies include values used by setup. **Accept when** you can trace old cleanup and new setup after a value changes. **Hint:** remember that the prior cleanup sees old inputs.

## Set B. Output prediction

1. A root StrictMode Effect logs setup A and its cleanup logs cleanup A. Its prop is then changed from A to B. Predict the development log order. **Accept when** you distinguish the startup check from the later dependency change. **Hint:** write both parts of the extra mount cycle.

## Set C. Implementation

1. Build a controlled filter with a 100 ms pause before it affects the visible list. **Accept when** typing ui then data quickly ends with Data lab and Data clinic. **Hint:** use a draft and an effective query.

## Set D. Debugging

1. Repair a request Effect that runs with `[]` while reading query and omits its cleanup. **Accept when** a later query gets new rows and publishing an old response is prevented. **Hint:** tie invalidation to the request's own lifecycle.

## Set E. Challenges

1. Serve a local data fixture with no hosted API. Show No matches when the effective query matches no rows. **Accept when** typing none after a successful load shows the empty text. **Hint:** a valid empty list is a distinct UI outcome.
