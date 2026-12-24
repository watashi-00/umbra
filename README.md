# Umbra

Umbra is a standalone language derived from [Lua](https://github.com/lua/lua),
developed in this fork starting from Lua 5.5.1. It is a Lua variant, not the
official Lua distribution, and it is not affiliated with or endorsed by the
Lua team. For official releases, documentation and support, visit
[Lua.org](https://www.lua.org/).

## Status

No language changes have been made yet. Syntax and semantics are still exactly
Lua 5.5.1, and the binary still reports itself as Lua. The current tree tracks
upstream Lua development, and the base used for this work is pinned to commit
`7579fc9d7ed90240487251dfb69168f8e64e9294`, the exact commit of the upstream
`v5.5.1` tag. Anything beyond that base will be described here only after it
exists and has been measured.

## Direction

The goal is a standalone language that any project can use, not a private
runtime for one application. Native additions and optimizations are meant as
general improvements that serve any embedder or standalone program, in the
same spirit as Lua itself.

The working rules are:

- Same semantics first. Existing Lua programs should keep working, and any
  new surface should be an addition, not a replacement.
- Measured gains only. A patch enters after a reproducible benchmark on an
  identical protocol shows it pays for its maintenance cost.
- Small, reviewable changes on top of upstream, so security fixes and new
  upstream releases can be rebased without drama.

## Build from source

Umbra is plain C and builds with one compiler invocation. On Linux:

```sh
git checkout 7579fc9d7ed90240487251dfb69168f8e64e9294
cc -O2 -std=c99 -DLUA_USE_LINUX -o umbra onelua.c -lm -ldl
./umbra -v
```

## Relationship with Aither

[Aither](https://github.com/watashi-00/Aither) is one consumer of Umbra, not
its owner. Aither keeps supporting stock Lua as the default path, and Umbra
is an optional choice for users who want the extra performance. Nothing in
Aither requires Umbra to run.

## Credit and license

Lua is designed and implemented by the Lua team at PUC-Rio, Brazil, and is
distributed under the MIT license. Umbra keeps that license and credit. The
copyright notice in `lua.h` applies to the upstream code.
