# Black & White — PS5 Recomp

A port of **Lionhead's Black & White (2001)** to a jailbroken **PlayStation 5**
as a homebrew title (`PPSA99410`), built on
[Recomp Toolkit](https://github.com/wraitii/recomp-toolkit) static
recompilation.

The game's original 32-bit x86 Windows executable (Fan Patch 1.42) is
translated ahead of time into C, compiled with the PS5 toolchain, and linked
with the toolkit's Windows / Direct3D / audio runtime and a PS5 platform layer.
No game files are included: you need your own copy of Black & White with Fan
Patch 1.42 applied.

> Status: **playable** — boots, plays through the tutorials, creature
> selection and into the island, with saves working. Performance tuning is
> ongoing.

## What works

| Area | State |
| --- | --- |
| Boot | Title launches from the PS5 home screen with its own icon; the toolkit's runtime starts and the guest game loads |
| Display | Fullscreen on the TV through PS5 Vulkan (RADV, `VK_KHR_display`) at 60 Hz; game rendering at up to 2560×1440, 16× anisotropic filtering |
| Movies | Bink intro and in-game movies play (FFmpeg, statically linked) |
| Audio | Music, voices and effects through SDL audio |
| Controller | DualSense drives the hand (mouse) and keys — see [Controls](#controls) |
| Text entry | Player name entry with the touch pad and D-pad |
| Saves | Saving and loading complete (buffered writes on the console's storage) |
| Creature | Selection, leash/interaction, stroking and **slapping** |
| HD | The community [HD Project](https://www.bwgame.net/downloads/hd-project.1474/) textures, with far LOD distances |

Known open items: occasional frame hitches (logging and registry writes were
moved off the main thread; guest-side hitches still being profiled), small
audio quirks, controller button feedback.

## Controls

| Input | Action |
| --- | --- |
| Left stick | Move the hand (cursor); held at the edge it speeds up; L1 held for precise movement |
| Right stick / D-pad | Move the camera (arrow keys) |
| ✕ | Left mouse button — grab, drag the land, click |
| ○ | Right mouse button — actions, throw |
| □ / R3 | Middle mouse button |
| △ | Space |
| R1 | Shift (held) |
| R2 / L2 | Zoom (mouse wheel) |
| L3 | **Slap** the creature (grabs, swipes across the screen centre, lets go) |
| ✕ + sideways flick of the hand stick | Slap while already holding the creature |
| Options | Escape |
| Touch pad click | Text entry on/off (D-pad picks letters, ✕ Enter) |

The game only counts a slap when the hand crosses the screen's vertical centre
line quickly and no stroke has started in the last second (found in the
[bw1-decomp](https://github.com/openblack/bw1-decomp) reconstruction of
`HandStateCreature`), so the controller performs a dedicated swipe.

Controls can be tuned without rebuilding through `/data/homebrew/PPSA99410/ps5-env.txt`:
`RECOMP_PAD_STICKS=hand-right` (swap the sticks), `RECOMP_PAD_CURSOR_SPEED`,
`RECOMP_PAD_SLAP`, `RECOMP_PAD_FLICK=0`.

## How the port is put together

- **Recompilation** — Recomp Toolkit translates `runblack.exe` 1.42 to C.
  The PS5 has no JIT fallback, so every reachable code path is translated;
  gaps found at runtime are added with the toolkit's discovery runs.
- **PS5 platform layer** — guest memory in direct memory, buffered file I/O
  for the console's storage, large thread stacks (the host main loop runs on
  a 64 MiB thread), signal handling, title exit through the system service.
- **Graphics** — the toolkit's Rust `d3d8-wgpu` renderer and compositor, built
  for the PS5 with a patched `wgpu-hal` (display output via
  `VK_KHR_display`).
- **SDL 3** with PS5 video/audio/joystick backends (patch shared with the
  Lost Odyssey PS5 port).
- **Diagnostics on the console** — `log.txt`, `boot.txt`, `mem.txt`,
  `perf.txt` (frame pacing), `frames.csv`, `stalls.txt` (main-thread stall
  sampler) and an optional guest profiler.

The PS5-specific sources, build script, toolkit patches and title metadata
will live under `ps5/` in this repository.

## Building

Requires a Linux/WSL host with the PS5 payload SDK and PS5 Vulkan toolchain
(prospero-clang), Rust nightly, CMake and Ninja, plus your own Black & White
1.42 files. The build produces `eboot.bin` for the `PPSA99410` title folder;
copy it with the game data to `/data/homebrew/PPSA99410/` on the console.

Detailed build steps will be added with the `ps5/` sources.

## Credits

- [Recomp Toolkit](https://github.com/wraitii/recomp-toolkit) — the
  recompiler, runtime and renderer this port is built on (upstream README and
  docs remain in [`docs/`](docs/) and [CONTRIBUTING.md](CONTRIBUTING.md)).
- [openblack/bw1-decomp](https://github.com/openblack/bw1-decomp) — used as a
  reference for game logic.
- The Black & White fan community for Fan Patch 1.42 and the HD Project.
- The PS5 homebrew scene for the payload SDK and PS5 Vulkan / Mesa work.

Black & White is © Lionhead Studios / Electronic Arts. This project is not
affiliated with or endorsed by them, and contains no game code or data. See
[LICENSE](LICENSE) and [NOTICE](NOTICE).
