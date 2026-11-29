---
description: Every change a person can see has a browser test that saves a screenshot of it
roles: [implementer, tester, reviewer]
---
# UI changes

- A change a person can see (a new element, a new state, a changed message) comes with a browser
  test that drives the page the way a person would and checks what they would see.
- That test saves a screenshot of the state it checks, into the folder `verify.screenshots` names
  in `.factory/factory.yaml`. The ui-screenshots skill shows how.
- Find elements by role and accessible name (`getByRole`, `getByLabel`), never by CSS class or
  position. A control a test can't find that way needs a label.
- Never commit screenshots, test results or reports.
