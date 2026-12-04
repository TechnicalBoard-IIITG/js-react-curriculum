# 5. Exercises

## Exercises and how to check them

Write down a prediction before opening the browser or terminal. Use the same fixture after every edit so you can connect an observed change to one decision.

## Set A. Comprehension

1. Explain why a handler can still print its old count after a setter call. **Accept when** you distinguish the calling render's snapshot from the next committed view. **Hint:** consider the lifetime of the handler's bindings.

2. Identify the common owner for a cart list and its badge. **Accept when** both views refer to a single cart with an explicit update path. **Hint:** draw the component tree.

## Set B. Output prediction

1. The state starts at 1. The handler logs n, calls `setN(n + 2)`, then calls `setN(p => p * 3)`. Predict the console and the first committed value. **Accept when** you name the snapshot and both successive queue results. **Hint:** a replacement sets the pending value before the next updater.

## Set C. Implementation

1. Build a text field for a title and a form that publishes the trimmed title to a status field, using Untitled for a blank submission. **Accept when** typing does not change the saved title and Enter submits. **Hint:** give draft and saved values separate state slots.

## Set D. Debugging

1. Repair a handler that does `draft.info.title = next; setDraft(draft);`. Check a nested capacity field still reads 2 after editing. **Accept when** the view updates and previous snapshots keep their old title and capacity. **Hint:** copy the object at each modified level.

## Set E. Challenges

1. Implement a reservation counter for two seats. Reserve and release buttons must keep the number between 0 and 2 even after repeat clicks. **Accept when** three reservations show 2 and three releases show 0. **Hint:** clamp inside a functional update.
