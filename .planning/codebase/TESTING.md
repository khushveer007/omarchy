---
last_mapped: 2026-06-09
last_mapped_commit: 8075b8b0dcd870ae3853bee99259bb41e8759c3f
focus: quality
---

# Testing

## Current Test Suite

The repo currently has one discovered test entry point:

- `test/omarchy-cli-test.sh`

No `.github/workflows/` CI definitions were found during this mapping pass.

## Test Command

The test script is executable-style Bash and can be run from the repo root:

```bash
test/omarchy-cli-test.sh
```

The test depends on runtime tools including:

- `bash`
- `jq`
- `python3`
- `timeout`
- Standard Unix tools such as `grep`, `find`, `sort`, `chmod`, `mktemp`, and `ln`.

## Covered Areas

`test/omarchy-cli-test.sh` primarily tests `bin/omarchy`, the dynamic CLI command center.

Coverage includes:

- Main help rendering.
- Group list rendering without command counts.
- Command listing output.
- `commands --json` validity and command count.
- Presence of summaries for listed commands.
- JSON schema expectations such as `binary`, `filename_route`, and `routes`.
- Omission of removed fields such as `legacy`, `usage`, `visibility`, `mutates`, and `interactive`.
- Metadata validation through `omarchy commands --check`.
- `--all` command listing.
- Fallback route inference.
- Alias exposure, including `omarchy screenshot`.
- `requires_sudo` metadata exposure.
- Group help for theme, install, pkg, restart, hw, and menu groups.
- Required-argument help behavior for routes such as `omarchy share` and `omarchy branch set`.
- Safe command help for mutating commands such as `omarchy theme set --help`, `omarchy update --help`, and `omarchy system reboot --help`.
- Safe dispatch for `theme list`, `theme current`, `font list`, and `font current`.
- Executable bit checks for selected commands.
- Metadata header rules for all executable `bin/omarchy-*` files.
- Temporary command discovery through a symlinked `omarchy` command center.
- Hook dispatch regression coverage for `omarchy-hook`, including parent-owned
  `.d` child execution and child-only `.d` fallback execution.

## Test Design Pattern

The test uses small shell assertion helpers:

- `pass` prints TAP-like `ok - ...`.
- `fail` prints `not ok - ...` and exits.
- `assert_output_contains` checks expected substrings.
- `cleanup` removes temporary directories through an EXIT trap.

The test also embeds a Python block to verify every filename-derived group help output represents its command binaries.

## What Is Not Currently Covered

The discovered test suite does not broadly cover:

- Installer stage execution under `install/`.
- Hardware-specific scripts under `install/config/hardware/` and `bin/omarchy-hw-*`.
- Package helper behavior against mocked pacman/yay state.
- Theme rendering output from `bin/omarchy-theme-set-templates`.
- Migration runner behavior from `bin/omarchy-migrate`.
- Desktop command behavior requiring Hyprland/Wayland services.
- Screenshot, screen recording, notification, power, Bluetooth, audio, and display workflows.
- End-to-end install/update flows.
- Visual regression checks for Waybar, SwayOSD, Walker, Hyprland, or theme changes.

## Practical Testing Guidance

For command-center changes:

- Run `test/omarchy-cli-test.sh`.
- Run `bin/omarchy commands --check`.
- Exercise affected help routes directly with `bin/omarchy <group> --help` and `bin/omarchy <route> --help`.

For new user-facing commands:

- Ensure the script is executable.
- Add `# omarchy:summary=...` metadata near the top.
- Add `# omarchy:args=...`, `# omarchy:examples=...`, aliases, hidden, or sudo metadata when applicable.
- Confirm command discovery through `bin/omarchy commands --json`.

For visual changes:

- Apply the change in an Omarchy session.
- Capture and inspect a screenshot with `omarchy capture screenshot fullscreen save`.
- For layer-shell UI, capture reference and candidate states separately before comparing.

For install/package changes:

- Prefer small, mockable command tests where possible.
- Validate sourced install scripts do not accidentally call `exit` unless install abort is intended.
- Check that helper commands are available at the stage where they are used.

## Test Gaps To Consider

- Add focused tests for `bin/omarchy-theme-set-templates` using a temporary theme directory and controlled `colors.toml`.
- Add tests for migration state handling using temporary `OMARCHY_PATH` and `HOME`.
- Add package helper tests with fake `pacman`, `yay`, and helper binaries in a temporary `PATH`.
- Add metadata regression tests for new command groups when `GROUP_DESCRIPTIONS` changes.
- Add smoke tests for refresh commands using temporary home/config paths where feasible.
