---
name: test-like-a-user
description: "Test an app or website the way a real person uses it, screen by screen and button by button, and report what breaks. Use it to test my app screen by screen before launch and report what breaks."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Test like a user

1. List every screen from the product itself: the menu, the router, the sitemap. Never guess an address. The count is the number the report is measured against.
2. Write down what a person comes to do. Five tasks at most, in their words.
3. Do each task from the start, signed out and signed in, on a phone size and a desk size, with the real product and no pretend data in between.
4. Press every button on every screen. Anything that deletes, sends, buys or publishes is pressed only on a test record made for this, or left and listed.
5. Try the awkward cases: nothing there yet, a very long name, no connection, the back button, a second tab, a refresh halfway through.
6. Look at each screenshot. Does it make sense? Is it the same as its neighbours? Is anything cut off, covered or empty that should not be?
7. Find the cause of each fault before naming it. Show the steps, the picture and what should have happened.
8. After a fix, do the same steps again on the product people use, not on a copy.

## Verification

State the count: "21 of 23 screens, 88 of 94 buttons, 2 screens need a paid account." A screen nobody opened is listed as not tested. A page that answers is not a task that works.

## Failure and fix

| Failure | Fix |
| --- | --- |
| A screen cannot be reached | Record the exact sign-in or data it needs and ask for that once. |
| It breaks only sometimes | Record the time, device, connection and account each time, then repeat on the same ones. |
| The page looks empty | Check whether the data exists before calling it empty or broken. |
| Two screens disagree on a number | Find where each reads it and report both sources. |

The idea of counting from the product's own list is from Off Grid AI's MIT-licensed testing guides. The words are ours.
