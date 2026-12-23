---
description: "forge 组地图：代码托管提供方注册表、GitHub/GitLab 提供方以及会话绑定。"
kind: "package-group"
---

# packages/forge

[English](README.md) | 中文

## Summary

代码托管提供方与provider中立的变更请求注册表。注册表轮询变更请求状态；提供方通过宿主机 CLI 读取 GitHub 和 GitLab；会话绑定将变更请求关联到 Session。

## Table of Contents

- [Packages](#packages)
- [Related documentation](#related-documentation)
- [Dev Note](#dev-note)

-----

<a id="packages"></a>
## Packages

| Package | Role | ctx key |
|---|---|---|
| [`registry/`](registry/README.zh.md) | provider中立的变更请求注册表，带共享状态轮询 | `ctx.forge` |
| [`github/`](github/README.zh.md) | 通过宿主机 GitHub CLI 读取 pull request 的 GitHub 提供方 | 注册到 `ctx.forge` |
| [`gitlab/`](gitlab/README.zh.md) | 通过宿主机 GitLab CLI 读写 merge request 的 GitLab 提供方 | 注册到 `ctx.forge` |
| [`session/`](session/README.zh.md) | 将变更请求绑定到创建、推送或跟踪它们的 Session | `ctx.forgeSession` |

-----

<a id="related-documentation"></a>
## Related documentation

- [Forge 子系统](../../docs/subsystems/forge.zh.md)
- [Connector 组](../connector/README.zh.md)

-----

<a id="dev-note"></a>
## Dev Note

<details>
<summary>维护者工作上下文 — 点击展开</summary>

None.
</details>
