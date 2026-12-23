# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.9.0] - 2026-12-11

### Changed
- **Breaking: requires mach 8 and builds against std 10.9.0** (briar-systems/mach#5311). `[project].mach` moves from `^7` to `^8`, and the std pin lives in `mach.toml` as `pin`, where it was a `dep/std` gitlink. `.gitmodules` is gone and `dep/` is ignored, so `mach dep pull .` realizes it.
- **Breaking: every loaded pointer is called by the platform's C convention.** mach 8 calls a function type with no `#[convention]` by mach's own convention, so each `gl.c` pointer is now typed by a generated `#[convention("platform")]` alias carrying its Khronos name (`glClear: PFNGLCLEARPROC`). `debug_message_callback` takes `c.GLDEBUGPROC`, a platform alias, and a mach function named there is converted to it. A consumer that stored a pointer in a `fun(...)` of its own must use the alias.

## [0.8.1] - 2026-12-08

### Fixed
- CI and CD run mach 7.12.0. The 0.8.0 release never published, because its workflows still installed mach 6.8.0, which rejects the mach 7 manifest.
- CD refuses a tag that is not on `main`.

## [0.8.0] - 2026-12-08

### Changed
- **Breaking: requires mach 7 and builds against std 10.5.0.** `[project].mach` moves from `^6` to `^7` and `[dep.std]` to `^10.5.0`, realized to v10.5.0 by the committed `dep/std` gitlink. Resolution is flat, so a consumer of gl must move to mach 7 and std 10 with it. The README describes the mach 7 surface.
- CI and CD are the template `ci.yml` and `cd.yml` instead of the toolkit pipeline. Release archives are named by the build plan's target label, and the test-only `tests` artifact is never packaged.
- The deprecated target `default` key is gone from the manifest.
- Every checkout keeps LF line endings.

## [0.7.0] - 2026-09-26

### Changed
- **Breaking: requires mach 6 and builds against std 9.0.0** (#71). `[project].mach` moves from `^5.12` to `^6` and `[dep.std]` from `^8.1` to `^9.0`, realized to v9.0.0 by the committed `dep/std` gitlink. Resolution is flat, so a consumer of gl must move to mach 6 and std 9 with it. The bindings' surface is unchanged. CI seeds mach v6.0.0.
- Tests are named with identifiers (`subject__case`), emitted by `tools/gen.py`, and pruned to the test policy (#71). The two enum spot-checks fold into `enums__widths`, which checks one value per emitted width, so `mach test .` collects 4 tests where it collected 5. Test fixtures are marked `#[testing]`.
- readme: The dependency stanza declares `version = "^0.7.0"`, and the requirement line names mach 6 and std 9.

## [0.6.1] - 2026-09-25

### Changed
- The library surface moves from `src/gl.mach` to `src/lib/gl.mach`, following the family layout for artifact entries (#67). A bare `use gl;` is unaffected, since it binds the default artifact's entry wherever that lives, and every other module path (`gl.c`, `gl.cmd`, `gl.enums`) is unchanged. The entry module's own full path becomes `gl.lib.gl` in place of `gl.gl`. `src/lib/` is the artifact that builds a compiled library to ship, not the surface a direct dependency names, so a dependency imports the bare `use gl;`. `tools/gen.py` writes the surface to `src/lib/gl.mach`, and `mach test . --list` collects the same 5 tests as before.

### Fixed
- readme: The dependency stanza declares `version = "^0.6.0"`, what `mach dep add` writes now that 0.6.0 is out. The old `^0.5.0` does not reach 0.6.0, so a consumer who copied it stayed on the std 6 release (#65).

## [0.6.0] - 2026-09-25

### Changed
- **Breaking: builds against std 8.1.0 and requires mach 5.12** (#59). `[dep.std]` moves from `^6.0` to `^8.1`, realized to v8.1.0 by the committed `dep/std` gitlink, and `[project].mach` rises from `^5.9` to `^5.12`, which std 8 requires. std 8.1.0 is the floor because it restores the C runtime's thread pointer (briar-systems/mach-std#915), without which a program that links a glibc-based shared library, such as the windowing library a GL consumer links, segfaults. Resolution is flat, so a consumer of gl must move to std 8.1 and mach 5.12 with it, and must rebuild anything that links std rather than only recompiling against the new sources. No source change was needed: the bindings use only `std.runtime`, `bool` and `str`, and nothing here calls `io.runtime.make`, reads `data.toml.Value` or uses `buffers.SecretSource`, the surfaces std 7 and 8 changed. Every test module is reached from `gl.mach`, so mach 5.12's closure-scoped `mach test .` (briar-systems/mach#3813) still collects all 5 tests on every target. The README now states the mach and std versions it requires.
- ci: the lib job seeds mach v5.12.0 until the family pin moves (briar-systems/.github#103) (#59).

## [0.5.1] - 2026-09-25

### Fixed
- manifest: `[artifact.gl]` is marked `default = true`, so a consumer's bare `use gl;` resolves to the `gl.mach` surface. Without it, `use gl;` failed with "project 'gl' has no public module".
- readme: The windowing example matches mach-glfw 0.7.0. It checks `glfw.init()` and `glfw.open_window`'s results, passes `make_context_current` an `opt[glfw.Window]`, and reaches `glfwGetProcAddress` through `glfw.c`, which the `glfw` surface does not forward.

## [0.5.0] - 2026-09-19

### Added
- ci: Releases are published by `.github/workflows/cd.yml`, which runs the family `mach-release.yml`. A pushed `v*` tag is verified against the manifest version and changelog, then full CI runs, then the GitHub release is published. `ci.yml` takes a `heavy` input when called, and pull requests run as before.

### Changed
- build: std moves to `version = "^6.0"`, pinned at v6.0.0 by the committed gitlink, and the manifest requires mach 5.9 or later (`mach = "^5.9"`). The bindings use only `std.runtime`, `bool` and `str`, none of which changed between std 4.0.0 and 6.0.0, so the public surface is unchanged.
- license: Copyright is attributed to Briar Systems LLC.
- manifest: `[project]` declares a compiler range, so mach 5.3 and later no longer warn about a missing one. The range is `^5.9` as of this release.

## [0.4.1] - 2026-09-16

### Changed
- build: std moves to `tag/v4.0.0`, which requires mach 5.2.0 or later. The bindings use no API that std 4.0.0 removed, and the exposed `bool` and `str` types are unchanged.

## [0.4.0] - 2026-09-16

### Added
- manifest: `linux-arm64` and `darwin-aarch64` targets, so the native aarch64 hosts build and test for themselves instead of falling back to linux-x86_64.
### Changed
- build: Builds with Mach 5.x and std 3.2. The dependency is `[dep.std]` at `tag/v3.2.0`, pinned by the committed `dep/std` gitlink, and `mach.lock` is gone. Every profile states its full field set, and the linux-x86_64 target and debug profile are the defaults.
- generator: `tools/gen.py` lays out generated sources with `mach fmt -`, so `gen.py check` and `mach fmt --check` agree. It reads the compiler from `$MACH_COMPILER`, else `mach` on `PATH`.
- ci: CI runs the family pipeline (`briar-systems/.github` `mach-lib.yml`) on the pinned, checksum-verified mach seed: debug and release build and test, `mach fmt --check` and an all-targets release build on x86_64-linux for pull requests into dev, plus native aarch64-linux, windows and darwin legs for pull requests into main. A `gate` job is the one required check. The registry drift check runs as its verify hook.
- manifest: Re-touched to RFC-exact totality per mach#1964/mach#1979.

## [0.3.0] - 2026-07-07

### Changed
- manifest: Migrated to the V2 manifest layout (`[target]`/`[profile]`/`[artifact]` sections).
