---
description: Every change comes with tests that would fail without it
roles: [implementer, tester, reviewer]
---
# Tests with every change

- A change in behaviour comes with a test that fails before the change and passes after it.
- A bug fix comes with a test for that bug.
- Don't duplicate an existing test; extend it, or add a case beside it.
- Run the whole test suite before finishing, not only the new tests.
