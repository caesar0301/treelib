# Core Conventions for treelib

> Binding rules for this repository. Compliance is mandatory.

You're working on **treelib**, a pure-Python tree data structure library.

## CODE OF CONDUCT

- After generating or modifying code, always make sure formatting and linting are done (`make format`, `make lint`, `make format-check`, or `make check`).
- Always DO NOT change unrelated parts beyond the user's requirements. Keep changes minimal and reviewable.
- Verify changes with the existing test suite and examples (`make test`, `make run-examples`); add or update tests when behavior is touched.

## CODE STYLE

- Always prefer a modularized design for each module.
- Always consider compatibility with the Python versions declared in the supported range (`pyproject.toml`, currently `python = "^3.7"`) and those exercised by CI.

## API COMPATIBILITY (GENERAL RULE)

- Always keep 100% compatibility of the existing API and functionalities. We should not introduce surprises or unexpected behaviors for users, in all future releases.
- Preserve public signatures, defaults, return values, exceptions, warnings, attribute names, and documented behavior. Deprecated APIs (e.g. `Node.bpointer`, `Node.fpointer`, `Node.update_successors`) must keep working with their existing warnings.
- New features must be additive and opt-in, defaulting to existing behavior. Bug fixes must not alter the observable behavior of valid existing usage.
- Any intentional behavior change requires explicit user approval and must be called out clearly.
