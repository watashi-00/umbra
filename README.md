# Lua variant (work in progress)

This repository is a fork of [Lua](https://github.com/lua/lua) where a
general purpose variant of the language is being developed, starting from
Lua 5.5.1. It is not the official Lua distribution, and it is not affiliated
with or endorsed by the Lua team. For official releases, documentation and
support, visit [Lua.org](https://www.lua.org/).

## Status

No language changes have been made yet. The current tree tracks upstream Lua
development, and the base used for this work is pinned to commit
`7579fc9d7ed90240487251dfb69168f8e64e9294`, the exact commit of the upstream
`v5.5.1` tag. Anything beyond that base will be described here only after it
exists and has been measured.

## Direction

The goal is a standalone language variant that any project can use, not a
private runtime for one application. Native additions and optimizations are
meant as general improvements that serve any embedder or standalone program,
in the same spirit as Lua itself.

The working rules are:

- Same semantics first. Existing Lua programs should keep working, and any
  new surface should be an addition, not a replacement.
- Measured gains only. A patch enters after a reproducible benchmark on an
  identical protocol shows it pays for its maintenance cost.
- Small, reviewable changes on top of upstream, so security fixes and new
  upstream releases can be rebased without drama.

## Relationship with Aither

[Aither](https://github.com/watashi-00/Aither) is one consumer of this fork,
not its owner. Aither keeps supporting stock Lua as the default path, and
this variant is an optional choice for users who want the extra performance.
Nothing in Aither requires this variant to run.

## Credit and license

Lua is designed and implemented by the Lua team at PUC-Rio, Brazil, and is
distributed under the MIT license. This fork keeps that license and credit.
The copyright notice in `lua.h` applies to the upstream code.
