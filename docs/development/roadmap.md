# ENCOM's Hits — Development Roadmap

> **Status**: v0.8.4 (Cyrius 6.7.24 toolchain) — pre-1.0 hardening | **Last Updated**: 2026-12-24

This file tracks only what is left. Shipped work, release by release, is recorded in
[CHANGELOG.md](../../CHANGELOG.md).

**Where things stand:** all six games are complete and playable with AI, scoring and
persistent high scores, on one shared engine: framebuffer with `/dev/fb0` blit, Bresenham
drawing, raw-mode input, glow, A*, and maze generation. The road to 1.0.0 is confidence
work, not features. No new games.

| Release | Theme | State |
|---------|-------|-------|
| v0.8.4 | Cyrius 6.7.24: faster frames, a smaller binary, the stdlib's syscalls | **Current** |
| v0.8.5 | Play-test, difficulty tuning and the design calls 0.8.3 found | Next |
| v0.9.0 | Release candidate: `cyrius audit` clean, aarch64 on hardware, docs final | Planned |
| v1.0.0 | Release | Target |

---

## v0.8.4 — Cyrius 6.7.24 (current)

Done; see the CHANGELOG for detail. No game rule and no pixel changed.

| # | Item | Outcome |
|---|------|---------|
| 1 | Toolchain 6.7.18 → 6.7.24 | Every benchmark takes 18–32% less time. All 28 frames and 160 assertions pass unchanged |
| 2 | Syscall numbers | The stdlib names `SYS_CLOCK_GETTIME` now, and files are opened with its `sys_open`, so `engine.cyr` has no number of its own any more. `input.cyr` still carries `rt_sigaction`, one value per architecture, because the stdlib has no name for it |
| 3 | Test modules out of the game | `assert` and `bench` are listed under `[test]` in `cyrius.cyml`. With the new compiler that takes the binary from 214,616 to 104,144 bytes |
| 4 | Loops that stood in for `memcpy` and `memset` | The stdlib's are no longer byte loops. The game's own are still 1.3 to 1.6 times as fast, so they stay, and their comments give the new figures |

## v0.8.5 — Play-Test, Difficulty Tuning & Design Calls

Planned as 0.8.4 until the toolchain release took that number. The one thing the headless suite cannot do. This release is user-driven, on a real Linux console (`/dev/fb0`). The 0.8.3 sweep found several behaviours that are design decisions rather than bugs; they are settled here, alongside the play-test.

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | Hands-on pass, all six games on real `/dev/fb0` | Pending | Live input, feel, difficulty, frame pacing. First real-console run of the 0.8.3 parser, signal restore and the faster blit |
| 2 | Battle Tanks pacing | Pending | Since 0.7.0 the player moves at the same 15 cells/s as the AI and its shells. It may want a different `TK_TICK_RATE` (`play.cyr`) or a separate movement rate |
| 3 | MCP Cone attempts | Pending | Three attempts is a first guess, not a measured curve |
| 4 | Disc Arena AI | Pending | The AI has dodged since 0.6.3 and has never been played against |
| 5 | Scoring that varies | Pending | Battle Tanks and Disc Arena can only ever score 0 or 1000 (a win always takes exactly 5 Disc hits), so their high scores are binary. The same class of defect as MCP Cone's constant 1800, fixed in 0.7.0 |
| 6 | MCP Cone shot steering | Pending | The shot is drawn and hit-tested at the player's *current* angle, so moving mid-flight steers it through each ring's gap. Decide: a mechanic, or record the angle at fire time |
| 7 | Interceptors threat | Pending | Enemies pass through the ship harmlessly, one leaving the bottom costs nothing, and difficulty stops rising at wave 5 (8 enemies) |
| 8 | Grid Bugs pursuit | Pending | Every bug runs the same greedy x-then-y step, so they merge into a single stack within seconds. Vary the pursuit (axis preference, a scatter phase) |
| 9 | M and N glyphs | Pending | The 3x5 font draws M and N alike, so the title reads as "EMCOM". Changing either glyph changes most reference frames |
| 10 | Console cursor over the game | Pending | The game never switches the tty to graphics mode (`KDSETMODE`), so fbcon may draw its cursor or console text over the frame. Check on the real console. None of the sister repos (cyrius-doom, -polyomino, -bb) switches modes either, so there is no reference fix; any mode switch must be undone on every exit path, signals included |
| 11 | Fix what play-testing surfaces | Pending | Triage each find into this release or 0.9.0 |

## v0.9.0 — Release Candidate

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | `cyrius audit` clean, then gated in CI | Pending | Only the docs check fails: 103 undocumented public functions, 69 in `src/` (75 at 0.8.2) and 34 test and bench helpers. Settle whether helpers in `tests/` and `benches/` need doc comments. fmt, lint, tests and bench pass |
| 2 | aarch64 on real hardware | Pending | It builds and renders correctly under qemu, but the `/dev/fb0` present path and raw-mode input have never run on real aarch64. Then decide whether `release.yml` ships an aarch64 binary |
| 3 | High scores location | Pending | `scores.dat` is read and written in the current directory, so the high scores depend on where the game was launched. Decide whether to move them (for example under `$XDG_DATA_HOME`) before 1.0.0 fixes the format |
| 4 | Present path | Pending | At 1440p the blit (2.5 ms at 0.8.3, 30% less since 0.8.4) plus the kernel's copy of a 14.7 MB band is the largest per-frame cost. A `writev` of one row per scaled line would drop the replication copies. Cyrius 6.7.24 still has no `writev` in its stdlib, so it needs per-arch syscall numbers here (as `rt_sigaction` has in `input.cyr`) and a real-hardware check: the aarch64 gate would not catch a wrong one, and x86_64's 20 still runs as `epoll_create1` there without a warning |
| 5 | Docs final | Pending | README, CLAUDE.md, SECURITY.md checked against what 0.8.5 changes |
| 6 | Release-candidate fixes | Pending | As 0.9.x patch releases |

## v1.0.0 — Release

First non-prerelease tag; `release.yml` marks every `0.x` tag as a prerelease. It ships once 0.9.x clears: play-test, sweep and audit done, and CI green on every gate.

## Future (separate repos, separate scope)

| Phase | What | Requires | Notes |
|-------|------|----------|-------|
| **MCP Voice** | Announcer with digital vocal processing | shravan, naad | Pitch down + vocoder + reverb + ring mod. David Warner-style 80s digitized voice. Both libraries are in Cyrius now, so nothing waits on a port; not started |
| **Disc Wars** | Full 3D arena disc combat | kiran, impetus | Disc Arena (2D) ships in v1.0; 3D version is a separate effort. impetus is in Cyrius now; kiran is still Rust |
| **THE GRID** | Interactive world, AI programs, two visual modes | kiran, joshua, impetus | The big one. 1982 wireframe + modern. kiran and joshua are still Rust |
