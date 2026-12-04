# 5. Exercises

## Exercises and how to check them

Write down a prediction before opening the browser or terminal. Use the same fixture after every edit so you can connect an observed change to one decision.

## Set A. Comprehension

1. Choose owners for the daily note draft, a sibling badge and shared high-contrast preference. **Accept when** you choose local, lifted and provider owners respectively and explain the trade-off. **Hint:** list the readers of each value.

2. Explain how an inner provider affects a child read. **Accept when** you distinguish nearest provider and outside fallback. **Hint:** trace the ancestor tree upward.

## Set B. Output prediction

1. Begin with 1, then dispatch inc three times to a reducer clamped at 3, then dec four times with a floor of zero. **Accept when** you predict the two displayed boundary values. **Hint:** apply transitions sequentially.

## Set C. Implementation

1. Build the clamped reducer and dispatch from two buttons. **Accept when** repeated actions respect both limits. **Hint:** return a complete state value for every action.

## Set D. Debugging

1. Repair a reducer that writes localStorage and stores into an array with push. **Accept when** the transition is pure and the storage write follows a commit. **Hint:** separate immutable calculation from the post-commit boundary.

## Set E. Challenges

1. Put the counter output and buttons in different components using one Context provider. **Accept when** the badge always tracks the latest dispatch. **Hint:** return state and dispatch from the owner.
