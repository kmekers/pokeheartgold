# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A matching decompilation of the US Pokémon HeartGold/SoulSilver (Nintendo DS) ROMs. It is an LLM-built fork of pret's pokeheartgold and is **not affiliated with pret**. pret does not accept AI-generated code, so nothing from this repo goes upstream. All game code is now C/C++. The remaining `asm/*.s` files hold data only, with no functions.

"Done" means byte-for-byte identical ROMs. Every change must keep both SHA1s in `heartgold.us/rom.sha1` and `soulsilver.us/rom.sha1` passing:

- `pokeheartgold.us.nds` → `4fcded0e2713dc03929845de631d0932ea2b5a37`
- `pokesoulsilver.us.nds` → `f8dc38ea20c17541a43b58c5e6d18c1732c7e582`

A change that compiles but alters the binary is a regression, even if the C looks more correct.

## Build

The toolchain needs proprietary files that the user supplies and that are git-ignored: MWCC at `tools/mwccarm/<ver>/mwccarm.exe` plus `license.dat`, and Nitro SDK binaries at `tools/bin/*.exe`. Wine runs them on Linux/macOS. See `INSTALL.md` for setup on each platform. On Windows it uses devkitARM plus an MSYS2/Cygwin shell. WSL2 has a known mwldarm path bug; WSL1 works.

```sh
make                      # HeartGold, COMPARE=1 by default → build/heartgold.us/pokeheartgold.us.nds
make soulsilver           # → build/soulsilver.us/pokesoulsilver.us.nds (no clean needed between games)
make compare_heartgold && make compare_soulsilver   # PR checklist: both must match
make main                 # ARM9 static + overlays only (append GAME_VERSION=SOULSILVER for SS)
make sub                  # ARM7 module (sub/ has its own Makefile)
make filesystem           # NitroFS assets only
make COMPARE=0            # skip SHA1 verification
make progress             # matching build + build/progress/{treemap.svg,progress.json}
make tidy / make clean    # if a rebuild breaks after pulling, try `make tidy && make compare`, then `make clean && make compare`
./scripts/build.sh [args] # macOS/Wine wrapper: sets a repo-local WINEPREFIX, runs make -j${JOBS:-8}
```

The game is chosen with `GAME_VERSION=HEARTGOLD|SOULSILVER` (default HEARTGOLD). Code branches on the `HEARTGOLD`/`SOULSILVER` preprocessor defines from `config.mk`. Build outputs go to `build/<buildname>/`. Extra defines can be passed via `CLI_DEFINES="-DFOO=1"`.

**Tests:** the only unit tests cover the progress reporter: `python3 tools/progress/test_progress.py` (run a single test with `python3 -m unittest test_progress.ProgressTests.<name>` from `tools/progress/`). The ROM SHA1 check is the real test suite.

To refresh the README treemap after a matching HeartGold build, run `python3 tools/progress/progress.py --output docs/progress`. Recent commits include the regenerated `docs/progress/` files.

## Formatting

clang-format ≥ 18 with the repo's `.clang-format`. `./format.sh` formats all of `src/` and `include/`. The pre-commit hook in `.githooks/` runs `git clang-format` on staged files; enable it with `git config --local core.hooksPath .githooks/`. Any MWCC inline-asm function must be wrapped in `// clang-format off` / `// clang-format on`.

## Architecture

**Two CPUs, two link units.**
- ARM9 (main game) is built by the top-level `Makefile`, `common.mk` and `config.mk`. It links via `main.lsf` → `makelcf` → `mwldarm`.
- ARM7 lives in `sub/` with its own Makefile, linker spec (`sub/ichneumon_sub.lsf`) and SHA1.
- `lib/dsprot` and `lib/syscall` are sub-makes that install into the build dir.

**`main.lsf` is the source of truth for layout.** It lists every object, in link order, for the `Static main` segment and roughly 128 `Overlay` blocks (`OVY_n`, `field`, …). Link order determines addresses. When you split a file, add a file or move a function, you must insert the `.o` at its exact original position. Data that a C file doesn't own stays in a sibling `asm/<name>_data.s` object, which `main.lsf` places next to the C object.

`docs/DECOMP-NOTES.md` records failure modes that per-object comparison misses but a full link catches:
- the linker discarding unreferenced small objects, which shifts an overlay
- C placed after its residual assembly instead of mid-object
- discarded writable data shifting later sections

Always verify with full ROM builds of both games.

**Source sets** (from `common.mk`):
- Game code: `src/**/*.c|cpp` (recursive, with subdirs such as `src/battle`, `src/application/*`, `src/pokeathlon`), headers in `include/`, data-only `asm/*.s`.
- SDK and middleware: `lib/{NitroSDK,NitroSystem,NitroDWC,NitroWiFi,libCPS,libVCT,MSL_C,cw}/src|asm` plus `lib/src`, `lib/asm`. Headers are in `lib/include`. Lib objects get only `GLB_DEFINES`, not the game defines.
- Assets: `files/` → NitroFS, driven by `filesystem.mk` and `graphics_files_rules.mk`. Native tools in `tools/` (nitrogfx, nitroarc, msgenc, jsonproc, csv2bin, …) are built by `make tools`.

**Per-object compiler overrides matter for matching.** The default is MWCC `2.0/sp2p2` with `-O4,p -ipa file`, and `lib/NitroSDK` and `lib/MSL_C` default to `2.0/sp2p3`. Many objects override this in the bottom half of `Makefile` with target-specific `private MWCCVER := …`, `private MWCFLAGS := $(filter-out -ipa file,…)`, `OPTFLAGS := -O2` or `EXCCFLAGS := -Cpp_exceptions on`. If a new or split object won't match, a different compiler version or a missing `-ipa file` is a common cause. Add the override next to the existing ones.

**Post-compile object rewriting.** After compiling `foo.c`, the build checks for sibling JSON files and applies them to `foo.o`:
- `foo.snd-section-map.json`, `.card-section-map.json`, `.os-thread-section-map.json`, `.os-reset-section-map.json` are applied by scripts in `tools/nitro-section-renames/`.
- `foo.alias-map.json` is applied by `tools/object_aliases.py`.

These scripts rename sections and add symbol aliases so the C objects match the retail layout. The `tools/*-partition/*.mk` includes (MSL `d1`/`new`, alarm, DWC iterator) split objects in a similar way. Check for these files before renaming or moving a source file.

`GLOBAL_ASM(` in a C file sends it through `tools/asm_processor`. No current source uses this, but the build still supports it.

## Conventions seen in the history

- Recent work after full decompilation is readability cleanup with the same binary output: replacing magic numbers with named constants, retyping `void *` to concrete pointer types, and adding typed prototypes in headers. Function names follow the existing (partly legacy `sub_XXXXXXXX`) naming. Keep existing names unless you are renaming on purpose.
- `docs/DECOMP-NOTES.md` is the running work log. Each batch records its address range, any behavioral subtleties it preserved (for example unsigned comparisons or kept dead lookups), and that both ROM SHA1s were checked.
- Provenance rule from the notes: no leaked Nintendo, Game Freak, SDK or compiler source. Public clean-room work, such as other public decomp forks, is treated as leads only and must be rebuilt and verified here.
- GitHub CI is disabled. Validation is done with local builds of both games.
- `scripts/build.sh` refers to a `docs/FORK.md` that doesn't exist; use `INSTALL.md` instead.
- `tools/m2ctx/m2ctx.sh src/<file>.c` generates a decomp.me context file. `tools/asmdiff/asmdiff.sh` diffs build output against a `baserom.nds`.
