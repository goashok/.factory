---
description: Secrets, tokens and personal data never go in code, tests, logs or commits
required: true
---
# Security

- Never put a secret, token, password or key in code, tests, fixtures, config files or commit
  messages. Read it from the environment, and leave an example value out or obviously fake.
- Never log a secret, a token, a full request header, or personal data (emails, names, addresses).
  Log an id instead.
- Validate input at the boundary (HTTP handlers, CLI arguments, message consumers) and reject what
  doesn't fit; don't pass it on and hope.
- Don't add a dependency to do something a few lines of code can do. A new dependency must be
  maintained and have no known critical advisory.
