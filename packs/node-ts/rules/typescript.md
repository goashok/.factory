---
description: Types, errors and async code in JavaScript and TypeScript
---
# JavaScript and TypeScript

- In TypeScript, no `any` in new code; use `unknown` and narrow it.
- Always `await` (or return) a promise; never leave one floating.
- Throw `Error` objects with a message that says what went wrong and with which value; never throw
  strings.
- Prefer the standard library (`node:` modules, `fetch`) to a new package.
