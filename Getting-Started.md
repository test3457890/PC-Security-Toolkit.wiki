# Getting started

## Requirements

| System | Requirements | Scope |
|---|---|---|
| Windows 10/11 | PowerShell, a browser, administrator approval for changes | Scan, reports, profiles, Family Plan, and recovery |
| macOS | Python 3 and a browser | Scans, reports, logs, and guidance |
| Linux | Python 3 and a browser; available system utilities improve scan coverage | Scans, reports, logs, and guidance |

These are source-level capabilities, not a tested compatibility matrix for every OS build. Managed school or work devices may restrict scripts, ports, downloads, or admin elevation.

## Install and launch

1. Open the [repository](https://github.com/test3457890/PC-Security-Toolkit), choose Code > Download ZIP, and extract the ZIP to a folder or USB drive. Do not run individual files out of the ZIP.
2. Keep the root launchers next to Engine, Profiles, and Tools. On Windows, double-click `START HERE Windows.bat` and keep the console open. On macOS, open `START HERE Mac.command`. On Linux, run `bash "START HERE Linux.sh"` from a terminal.
3. The launcher starts a local server and opens a browser. The address is `http://127.0.0.1:8765/` unless that port is occupied, in which case it selects a free local port. Read the actual address in the console.
4. Run the scan. Review each finding in context. A listening port, low score, or flagged extension alone does not establish compromise.
5. Save a report if useful. Reports and logs may include the computer name, settings, ports, and app information. Keep them private.

The Windows launcher calls PowerShell with `-ExecutionPolicy Bypass` for this process. Inspect the source before running it. If Windows blocks a downloaded file, verify the repository and files before choosing any system unblock option. Do not disable Defender or Smart App Control merely to make the toolkit run.

## First change

Back up important personal files separately. In Recovery Mode, take a manual snapshot and confirm it appears under the current computer name. Preview the proposed action and its script. Some actions need a Windows admin prompt. Keep the USB connected until the operation and its log finish. Re-scan afterward and test the affected app or network connection.

The snapshot records selected settings; it is not a full disk image or a substitute for a file backup. See [Recovery and backups](Recovery-and-Backups).

[Home](Home) · [Troubleshooting](Troubleshooting)