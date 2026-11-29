# goashok/.factory

The organisation's knowledge pack for the Cradleworks factory. Every repository the factory works on
in this organisation gets it, read at the newest commit of `main` on every run, before the
repository's own `.factory/` (which adds to it and can leave out what doesn't fit, except items
marked `required`).

| Part | What it gives |
| --- | --- |
| `rules/` | Org-wide rules: security (required), small focused changes, tests with every change |
| `skills/` | `write-tests` for implementers and testers; `security-review`, used by the security check |
| `prompts/reviewer.md` | What every reviewer checks first |
| `checks/security.yaml` | An advisory security check in Verify, with a drill case in `drill/security/` |
| `commands.yaml` | `no-conflict-markers`, run by Verify on every change |
| `read_only_repos.yaml` | `sample-bookings-api`, a small service built the house way, to read and copy from |
| `packs/node-ts/` | Rules for JavaScript and TypeScript files only, which this pack extends |

Other packs here are not part of the organisation's pack: a repository subscribes to the ones it
needs, pinned in its own `.factory/packs.lock`.

| Pack | For | Subscribe |
| --- | --- | --- |
| `packs/web-ui/` | Web front ends tested in a browser with Playwright, with screenshots for review | `factory packs add https://github.com/goashok/.factory --path packs/web-ui --ref main` |

A change here changes what the agents do in every repository at once: review it as carefully as a
change to the factory. Guide: `factory docs knowledge-packs`.
