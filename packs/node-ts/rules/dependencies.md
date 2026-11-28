---
description: Adding or upgrading npm packages
applies_to: ["**/package.json"]
---
# npm dependencies

- Pin new dependencies to an exact version, as the repository does, and update the lockfile with
  the repository's own package manager.
- Runtime code goes in `dependencies`, tools and test helpers in `devDependencies`.
- After an upgrade, run `npm audit` (or the repository's equivalent) and fix what it reports as
  critical.
