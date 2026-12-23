---
description: "The forge group map: code host provider registry, GitHub/GitLab providers, and session bindings."
kind: "package-group"
---

# packages/forge

English | [中文](README.zh.md)

## Summary

Code host providers and the provider-neutral change request registry. The registry polls change request status; providers read GitHub and GitLab through the host CLI; session bindings attach change requests to Sessions.

## Table of Contents

- [Packages](#packages)
- [Related documentation](#related-documentation)
- [Dev Note](#dev-note)

-----

<a id="packages"></a>
## Packages

| Package | Role | ctx key |
|---|---|---|
| [`registry/`](registry/README.md) | Code host provider registry with shared change request polling | `ctx.forge` |
| [`github/`](github/README.md) | GitHub provider that reads pull requests through the host GitHub CLI | registers on `ctx.forge` |
| [`gitlab/`](gitlab/README.md) | GitLab provider that reads and writes merge requests through the host GitLab CLI | registers on `ctx.forge` |
| [`session/`](session/README.md) | Binds change requests to the Sessions that created, pushed, or tracked them | `ctx.forgeSession` |

-----

<a id="related-documentation"></a>
## Related documentation

- [Forge subsystem](../../docs/subsystems/forge.md)
- [Connector group](../connector/README.md)

-----

<a id="dev-note"></a>
## Dev Note

<details>
<summary>Working context for maintainers — click to expand</summary>

None.
</details>
