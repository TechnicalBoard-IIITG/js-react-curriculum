# 5. Exercises

## Exercises and how to check them

Write down a prediction before opening the browser or terminal. Use the same fixture after every edit so you can connect an observed change to one decision.

## Set A. Comprehension

1. Explain why a client navigation can work even when a hard refresh on the same path fails. **Accept when** you distinguish the host's first request from the router's in-browser match. **Hint:** look at document requests in Network.

2. Compare an unknown path and an unknown ID matching a valid path. **Accept when** you can explain why a wildcard is insufficient for the second case. **Hint:** inspect whether the route pattern itself matched.

## Set B. Output prediction

1. A parent route at / has index Choose a room and a rooms/:room child. Predict the headings for / and /rooms/a when a exists. **Accept when** you name the persistent heading and each selected child. **Hint:** the layout remains across child matches.

## Set C. Implementation

1. Build that nested room route using local room data. **Accept when** opening room a shows Design room and refreshing keeps that view. **Hint:** store records independently of URLs.

## Set D. Debugging

1. A layout renders navigation and a heading, but the URL changes without showing the child. **Accept when** adding the missing rendering location restores both the index and dynamic view. **Hint:** inspect the layout's return.

## Set E. Challenges

1. Build a Friday filter using ?day=fri on a room detail. **Accept when** a refresh keeps Friday and an unrecognised day has an explicit default. **Hint:** derive the filter from search params.
