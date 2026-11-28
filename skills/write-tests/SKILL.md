---
name: write-tests
description: How to add tests that pin the behaviour a change is about, in any of our repositories
roles: [implementer, tester]
---
# Writing tests for a change

1. Find where the repository already tests the code you are changing, and put the new test beside
   those, in the same style and with the same helpers.
2. Write the test first for the behaviour the task asks for, and check it fails before your
   change (or would have).
3. Test through the public surface (an HTTP request, an exported function, a CLI call), not
   private helpers.
4. Cover the edge the task names (empty input, a missing field, a limit) with its own case.
5. Run the full suite with the repository's own test command; leave nothing skipped or focused.
