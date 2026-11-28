---
name: security-review
description: Review a change for the organisation's security rules only
roles: [reviewer]
---
# Security review

Look only at security. Send the change back (rework) when it:

- puts a secret, token, password or key in code, tests, fixtures, config or a commit;
- logs a secret, a token, a full request header, or personal data;
- takes input at a boundary without validating it;
- adds a dependency with a known critical advisory.

Pass anything else, even code you would write differently. Give each reason as
{"reason": "...", "rule": "goashok-org/rules/security.md", "file": "<the file>"}.
