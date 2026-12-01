# Changelog

All notable changes to WinMole are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `winmole analyze [path] -Json` and `analyze.exe -json` produce read-only,
  machine-readable disk usage reports with byte counts and partial-scan flags.
  Reports work without an interactive terminal and preserve literal paths.
- Disk analyzer parent navigation now works above the starting directory with
  `Backspace`, `Left`, or `h`, stopping at the filesystem root.
- The status dashboard now displays free space beside each drive's usage bar.
- Press `m` in the status dashboard to switch the top five processes between
  CPU and memory usage, including memory-heavy processes outside the CPU top five.
- The status dashboard now wraps to the terminal width and scrolls with arrow
  keys, `j`/`k`, `PgUp`/`PgDn`, and `Home`/`End`, keeping controls visible in short
  windows and preserving access to long health warnings and lower sections.
- The disk analyzer supports `PgUp`/`PgDn` paging by the visible listing height
  and `Home`/`End` to jump to the first or last entry.
- `winmole status -Json` and `status.exe -json` export a single read-only
  CPU, memory, swap, disk, and health snapshot without an interactive terminal.
  Unavailable numeric readings are `null`, with explicit availability flags.
- Press `s` in the disk analyzer to switch between largest-first and
  case-insensitive alphabetical order without changing the highlighted entry.
  The sort choice persists through navigation and refresh; JSON reports keep
  their existing size order.

- Press `/` in the disk analyzer to find immediate entries by name without
  filtering the listing. Search ignores case, supports next/previous matches,
  and lets you keep the match or restore the original highlight on cancel.
- Press `p` in the status dashboard to show usage for every logical processor,
  helping identify a busy processor hidden by low overall CPU usage. Readings
  reuse the existing samples and remain scrollable in short windows.
- Press `a` in the status dashboard to show all collected active processes,
  including those below the default top five. The expanded list supports
  scrolling and keeps its display choice through sorting and refreshes.
- Press `Space` in the status dashboard to hold the displayed snapshot while
  inspecting processes and other readings. Sampling continues in the background;
  resuming shows the latest received snapshot with the current sort and display choices.

- The status dashboard shows the displayed snapshot's collection start date,
  time, and UTC offset, so paused readings can be matched to logs. Missing
  timestamps show as unavailable; the time follows the displayed snapshot.

- Analyzer JSON reports explain incomplete sizes with `partial_reasons` for
  timeouts, file limits, and read errors, per entry and across the report.
  The interactive analyzer shows the highlighted entry's causes above its
  controls, including in a 40-column window.

### Fixed

- Cleanup no longer scans all of LocalAppData for empty directories.

- The installer refuses force-overwriting unrelated or unreadable directories.

- Analyzer single and batch deletions are refused while `WINMOLE_DRY_RUN=1`,
  even if preview mode is enabled after confirmation.

- Analyzer Space selection now uses the native key event. Refresh and new scans
  clear marks, and batch confirmations include only currently visible marked entries.
- Purge stops when its search-path configuration cannot be read or checked,
  rather than falling back to default directories.

- The analyzer marks files it cannot stat as partial instead of reporting
  an apparently complete zero-byte measurement.
- Analyzer input during a scan can no longer replace a parent listing with a
  late child result or act on entries hidden behind the scanning screen.
- Failed analyzer scans clear the old listing instead of leaving it actionable
  under the failed directory's heading.
- Jumping to the last entry in an empty analyzer listing keeps a valid cursor,
  and a successful refresh clears the previous scan error.
- Status dashboard labels now fit their terminal display width without cutting
  Unicode characters, combining marks, or joined emoji in CPU, process, and
  network names.
- Long paths in the analyzer's large-file list now preserve Unicode characters
  and the filename suffix while fitting the available display width.
- The status dashboard warns when a process scan fails or is interrupted,
  retaining available process rows instead of silently showing an incomplete list.
  The warning clears after a successful scan and follows the displayed snapshot
  while paused.
- The status dashboard shows unavailable host, OS, and uptime values when the
  Windows host information query fails, instead of blank fields and a false
  zero-minute uptime. Successful queries restore the displayed values.
- Disk health now uses the fullest drive, so an earlier low-space warning cannot
  hide a critically full secondary drive. Existing thresholds and penalties remain.
- Analyzer and status PowerShell launchers now return failure when an
  interactive native tool fails. Build and launch errors reach the main
  launcher, write diagnostics to stderr, and return a nonzero exit code.
- The analyzer's PowerShell launcher now rejects missing paths and files in
  interactive mode as it does for JSON reports. It reports the error on stderr
  and exits with failure before building or starting the analyzer.
- First-time analyzer, status, and script builds now tolerate Go download progress
  on stderr in Windows PowerShell 5.1. Build failures still show diagnostics, and
  analyzer and status commands exit with failure when compilation fails.
- Failed CPU, RAM, swap, and disk readings now show as unavailable instead of
  zero usage. Incomplete readings withhold the health score while retaining
  known resource warnings; successful refreshes restore normal reporting.
- The disk analyzer now keeps its selected entry, sizes, and controls visible
  in short and narrow terminals. Bars shrink, long Unicode names retain their
  suffix, and the large-files panel shares the available rows. Delete prompts
  require enough space to display the full target before accepting confirmation.
- Analyzer and status launchers rebuild source checkouts when `go.mod` or
  `go.sum` is newer than the binary, applying dependency-only updates.
- Process CPU ranking now measures usage between samples instead of averaging
  over process lifetime, making recent spikes visible for long-running apps.
  New, failed, reused-PID and reset-counter samples show as unavailable until
  a valid interval can be measured. Memory sorting remains available.
- Failed process-memory readings now show as unavailable instead of zero.
  Memory sorting places measured readings first, including measured zero;
  a successful refresh restores missing readings.
- Analyzer refresh now discards saved scans, so returning to a parent or
  reopening a child cannot restore old file lists and totals. The existing
  refresh after a successful deletion also discards saved scans.

## [0.1.1] - 2026-07-31

### Fixed

- Interactive menus no longer stack a duplicate copy of themselves below the
  previous one on every keypress. All menu loops (`Show-Menu`,
  `Show-SelectionList`, purge's project picker and uninstall's app picker)
  repainted with `Clear-Host`, which is a no-op in some terminal hosts (e.g.
  Warp) and flickers in the rest. Frames are now redrawn in place with ANSI
  cursor control via a new `Write-MenuFrame` helper, which also keeps the
  banner and system info visible while navigating. (#31)
- Progress bars in `purge` and `uninstall` now advance correctly. The shared
  helper no longer shadows PowerShell's built-in `Write-Progress` cmdlet. (#18)

## [0.1.0] - 2026-07-28

First tagged release.

### Changed

- **License is now GPL-3.0, previously stated as MIT.** WinMole is a derivative
  work of [Mole](https://github.com/tw93/Mole), which is GPL-3.0 licensed, so
  WinMole must carry the same license. See [LICENSE](LICENSE) and the Credits
  section of the README.

### Fixed

- `clean` no longer fails on most of its flags. Six calls in `bin/clean.ps1`
  named functions that do not exist or passed parameters that were never
  declared, which broke `-Browsers`, `-Apps`, `-Dev`, `-System`,
  `-WindowsUpdate` and `-All`. (#14, via #11 and #12)
- The Recycle Bin is actually emptied now. `Clear-RecycleBin` shadowed the
  built-in cmdlet of the same name and called itself instead, recursing
  thousands of levels deep and reporting success without deleting anything.
  The call is now module-qualified. (#17)
- `clean -System` and `clean -All` no longer abort partway through on machines
  where the `wuauserv` service is unavailable. A property was read from a
  possibly-null service object outside any `try`, which terminated the run
  under StrictMode after earlier deletions had already been committed. (#19)
- `Get-InstalledPrograms` no longer throws on registry entries that have no
  `DisplayName`. (#11)
- `analyze` reports true directory sizes. Size walks stopped at depth 3, the
  system-directory skip list was matched against the bare folder name at every
  level (silently excluding `AppData\Local\Microsoft\Windows`), dot-directories
  were skipped, and a 500 ms / 10,000-file budget per directory returned partial
  results as if they were totals. Directory listings also dropped `Windows` and
  `Program Files` entirely, which is why whole-drive usage read far below
  Explorer. Trees are now walked to full depth with junctions and symlinks
  skipped, so nothing is double-counted or loops. Scans that are still cut short
  are marked `+` with a `≥` total rather than reported as exact. (#13)

### Added

- `Clear-UserCaches`, so `clean -User` works. (#12)
- A Pester regression test for `Get-InstalledPrograms` under StrictMode. (#11)
- Go test coverage for the disk analyzer, one case per root cause above plus a
  test pinning that protected system paths still refuse deletion. (#15)

### Known issues

- Progress bars in `purge` and `uninstall` are stuck at 0%, because a helper in
  `lib/core/log.ps1` shadows the built-in `Write-Progress` with an incompatible
  signature. (#18)

[0.1.1]: https://github.com/bhadraagada/winmole/releases/tag/v0.1.1
[0.1.0]: https://github.com/bhadraagada/winmole/releases/tag/v0.1.0
