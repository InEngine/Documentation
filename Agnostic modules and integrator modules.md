# Agnostic modules and integrator modules

The rule for every InEngine module and for every PHP system and site built on InEngine.

## The rule

1. **An InEngine module knows no system.** No names, words, roles, brands or `App\` classes of one, also not in comments, examples and tests.
2. **What one system needs goes into an integrator module of that system**, not into the InEngine module and not into `app/`.
3. **Security rules that must always hold stay in the system itself**, such as who may sign in. A module can be switched off, and then its rules are gone.

| | InEngine module | Integrator module |
|---|---|---|
| Package | `inengine/{feature}` | `{system}/{topic}` |
| Knows | Laravel, libraries, contracts, other InEngine modules | The InEngine module and the system |
| Holds | Behavior, config, contracts, events, hooks, neutral screens | Views, menu items, words, roles, audiences, tools for the AI connector |
| Lives in | A repository of its own | `Modules/` of the system, as a sub repository where it is maintained on its own |

## Where integrator modules live on GitHub

- Has the system an organization of its own? Then each integrator module is a repository there, otherwise next to the repository of the system.
- **Private by default**, also when the other repositories of the organization are public. Making one public is a decision of its own.
- The system includes it as a Git submodule in `Modules/`. A server that gets its packages with Composer needs a read-only token for these repositories, and so does CI.

## How the two meet

- Config: views, layouts, routes, roles, models.
- Hooks: methods that take a closure, called in `callAfterResolving()`.
- Contracts that the system binds, and events that it listens to.

Does a module need a change for one system? Add a general option that is off by default, and set it in that system.

## Checks

- Every InEngine module has `tests/AgnosticTest.php` (from the Skeleton): no `App\` classes.
- Every system tests that the InEngine modules it uses do not name it. The names of systems are not listed in the modules, some of which are public.
- An integrator module is in the list of the integration tests of its system, and in the list of modules that a deployment switches on.
