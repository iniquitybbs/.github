# Iniquity BBS

The modern reimagining of the iconic **Iniquity** Bulletin Board Software — a classic BBS experience on a pure **Node.js** and **TypeScript** stack.

![Iniquity 3](https://github.com/iniquitybbs/iniquity/raw/master/packages/core/src/assets/5m-iniquity3a.png?raw=true "Iniquity 3")

[![CI](https://github.com/iniquitybbs/iniquity/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/iniquitybbs/iniquity/actions/workflows/ci.yml)
[![Release](https://github.com/iniquitybbs/iniquity/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/iniquitybbs/iniquity/actions/workflows/release.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=iniquitybbs_iniquity&metric=alert_status)](https://sonarcloud.io/dashboard?id=iniquitybbs_iniquity)
[![Discord](https://img.shields.io/discord/499484963587096597?label=discord)](https://discord.gg/UsyvrSZ)
[![GitHub license](https://img.shields.io/github/license/iniquitybbs/iniquity)](https://github.com/iniquitybbs/iniquity/blob/master/LICENSE.md)

## Quick start

Requires **Node.js** v22+ (Node 26 LTS recommended). No Docker, Synchronet JS, or DOSemu.

```shell
npm install -g @iniquitybbs/cli
iq init
iq server start
```

Connect with SyncTERM, `iq term`, or any telnet client to **`127.0.0.1:2323`**. Use `--port 23` / `--host 0.0.0.0` only when you need them. While developing: `iq server --watch`.

## Packages

Shipped from [`iniquitybbs/iniquity`](https://github.com/iniquitybbs/iniquity):

| Package | Role |
| --- | --- |
| [`@iniquitybbs/core`](https://github.com/iniquitybbs/iniquity/tree/master/packages/core) | `bbs` and `screen` APIs — menus, ANSI/ASCII artwork, users, MCI |
| [`@iniquitybbs/cli`](https://github.com/iniquitybbs/iniquity/tree/master/packages/cli) | CLI (`iq` / `iniquity`) and telnet server |
| [`@iniquitybbs/templates`](https://github.com/iniquitybbs/iniquity/tree/master/packages/templates) | Example BBSs: **Euphoria** (modern layout/event bus) and **Eternity** (classic Iniquity-style flow, CP437/UTF-8) |

Minimal snippet:

```typescript
import { bbs, screen } from "@iniquitybbs/core"

screen.setResolution(80, 25)
bbs.start(async () => {
    bbs.say("Welcome to my BBS!")
    await bbs.pause()
})
```

## Repositories

- **[iniquity](https://github.com/iniquitybbs/iniquity)** — Iniquity 3 monorepo (core, CLI, templates). Start here.
- **[inq26src](https://github.com/iniquitybbs/inq26src)** — Original Pascal source (archived).

## Links

- [Full getting started guide](https://github.com/iniquitybbs/iniquity)
- [Security & CLI docs](https://github.com/iniquitybbs/iniquity/blob/master/packages/cli/README.md)
- [API documentation](https://iniquitybbs.com/modules.html)
- [Discord](https://discord.gg/UsyvrSZ)
- [Issues & feedback](https://github.com/iniquitybbs/iniquity/issues)
