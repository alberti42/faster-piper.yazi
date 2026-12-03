# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.2] - 2026-12-03

### Fixed

- Previews failed with `attempt to get an unknown field 'is_search'` on Yazi
  builds made from `main` after 26.9.1, because `Url.spec.is_search` was
  renamed to `Url.spec.is_view` (sxyazi/yazi#4335), and reading a field the
  running release does not have raises instead of returning nil. The plugin now
  probes for the field the running Yazi has, so it keeps working on
  26.8.15–26.9.1 and on the next release without pinning either name.

## [1.1.1] - 2026-08-16

The Windows fixes below were made by inspection; the plugin has still never
been run on Windows. See
[issue #2](https://github.com/alberti42/faster-piper.yazi/issues/2).

### Fixed

- A preview could stay blank, or keep showing the previous output, for up to a
  minute. Yazi drops the coroutine of a peek it no longer needs, which skipped
  the code that releases the generation lock; every later peek of that file then
  waited on a lock nobody held and gave up with `locked-timeout`. The lock is
  now released from a to-be-closed variable, which Lua closes on that path too.
  Two peeks in quick succession are enough to trigger this, so it showed up on
  startup and whenever a previewer multiplexer such as `mux.yazi` re-peeked a
  folder.
- A generator killed halfway no longer leaves a headerless stump in place of a
  valid cache: output is written to per-instance scratch files and published
  with a single rename. Two generators racing for the same preview can no longer
  overwrite each other's temporary file either.
- Failing to take the lock now generates the preview anyway instead of reporting
  `locked-timeout`, which is safe because each generator publishes its own
  result atomically.
- Windows: the preview command is now spawned with `CYGWIN=noupcaseenv`, as
  `piper.yazi` does. A Cygwin-derived `sh` (Git Bash, MSYS2) upper-cases the
  environment inherited from a native process, which turned `$w`, `$h` and `$t`
  into `$W`, `$H` and `$T` and left the recipe reading empty values.
- Windows: the cache header and the visible page are now read in Lua instead of
  through `sed`. `sed` is not on the default `PATH` there even when a POSIX
  shell is installed, which made every preview fail. A trailing `\r` is stripped
  while reading, so a cache written by a Windows shell parses like a Unix one.
- Windows: paths are now escaped with `ya.quote(path, true)`. The default form
  escapes for the host shell, which on Windows is `cmd`, producing quoting that
  `sh` misreads (`%` becomes `%%cd:~,`, and arguments are wrapped in `"`).
- A file whose name contains `%` no longer aborts the preview with `invalid use
  of '%' in replacement string`. The substituted path is a `gsub` replacement,
  where `%` introduces a capture reference, so it now gets doubled. This
  affected all platforms.

### Added

- A `Windows` section in the README, stating that the platform is untested,
  that a POSIX `sh` on `PATH` is required and how to obtain one there, and
  pointing at issue #2 for reports.

### Changed

- Paging no longer spawns a process per peek, since the page is now sliced in
  Lua.

## [1.1.0] - 2026-08-16

This release is required for Yazi 26.8.15. Earlier versions of the plugin no
longer work on it.

### Added

- `$t`, a preview variable holding the detected terminal theme, either `dark`
  or `light`. It comes from Yazi's own detection, so a preview matches the
  theme Yazi uses for the rest of the interface. When the terminal reports no
  colour scheme, `$t` is `dark`.
- The preview cache now records the terminal theme and the preview height
  alongside the width, and a layout marker that lets future header changes
  discard older caches automatically.
- A `Caching` section in the README describing exactly what invalidates a
  cached preview.
- `.luarc.json`, so LuaLS resolves the Yazi type definitions.
- This changelog.

### Changed

- **Yazi 26.8.15 is now the minimum supported version**, declared through the
  `@since` annotation. Older versions are refused with an upgrade prompt
  instead of failing at runtime.
- A cached preview is discarded when `$w`, `$h` or `$t` changes, but only when
  the preview command actually reads that variable. A command whose output does
  not depend on the geometry, such as `tar tf "$1"`, is no longer regenerated on
  every resize.
- The README example for `bat` now uses `--theme-dark`, `--theme-light` and
  `--theme="$t"` instead of a shell subshell, because `$t` already holds exactly
  the values `bat` expects.

### Fixed

- Previews failed with `attempt to call a nil value` on Yazi 26.8.15, because
  `File:icon()` was removed in favour of `th.icon:match(file)`.
- Previews of search results received a malformed path, silently and without an
  error, because `Url.is_search` moved to `Url.spec.is_search` and the old field
  returned nil.
- Switching the terminal theme left previously generated previews in the
  previous theme's colours, with no way to refresh them.
- Editing a preview command in `yazi.toml` had no effect, because the cached
  recipe was stored but never compared against the requested one.
- A preview command reading `$h` kept stale output after a vertical resize, as
  the height was passed to the command but never recorded in the cache.
- `.luarc.json` contained trailing commas, which are invalid JSON, so LuaLS
  rejected the file and applied no type checking.

## [1.0] - 2026-01-11

### Added

- Initial release: a drop-in replacement for `piper.yazi` that caches preview
  output, scrolls in O(1) through file-backed paging, and handles large outputs
  without re-running the generator.
- `--rely-on-preloader`, which avoids duplicating the same command in both the
  previewer and the preloader configuration.
- `--format=url`, which renders each output line as a file entry with its icon.

[Unreleased]: https://github.com/alberti42/faster-piper.yazi/compare/v1.1.2...HEAD
[1.1.2]: https://github.com/alberti42/faster-piper.yazi/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/alberti42/faster-piper.yazi/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/alberti42/faster-piper.yazi/compare/v1.0...v1.1.0
[1.0]: https://github.com/alberti42/faster-piper.yazi/releases/tag/v1.0
