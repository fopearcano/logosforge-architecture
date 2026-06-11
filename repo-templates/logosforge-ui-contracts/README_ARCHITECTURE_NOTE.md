<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Shared Contracts
- **Role:** the shared language of the ecosystem — TypeScript types, API
  contracts, project/document models, scene/outline/PSYKE types, command
  names, and event names, mirroring the `storyplanner` API.
- **Owns:** every shape and name that frontends must agree on.
- **Must not own:** runtime app logic, UI components, Python code,
  platform-specific code. Types and declarative constants only.
- **Consumed by:** both shared UI packages and all four apps.
- **Depends on:** nothing in the ecosystem (zero runtime dependencies).

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`. This
package follows the core: update it when the `storyplanner` API changes,
never ahead of it.
