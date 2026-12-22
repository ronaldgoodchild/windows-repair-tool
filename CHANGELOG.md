# Changelog

Reconstructed from the original development history (February 2026).

## [Unreleased]
- Release zip (4.0.0) published on the Releases page with SHA-256.
- Fix: `-SkipCleanup` is now kept when the script restarts itself as Administrator.
- The log file is now saved on the Desktop instead of TEMP, which the cleanup step emptied partway through a Full run.
- New `-LogPath` switch to choose the log folder (created if missing, kept when the script restarts as Administrator).
- The log starts with a header: Windows version, build, mode and switches used (no username or computer name).

## [4.0] - 2026-02-10 "Ultimate"
- Startup program analysis, Windows Store reset, search index rebuild, Print Spooler reset, .NET repair, disk health check, deep network reset, deep cleanup, before/after performance metrics
- Full and Quick launchers

## [3.0] - 2026-02-09
- Re-enable Windows Update and Defender, DLL re-registration, cache cleanup, visual progress

## [1.0 - 2.0] - 2026-02-09
- Basic and "visual" Windows Update reset scripts
