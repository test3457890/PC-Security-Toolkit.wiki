# Recovery and backups

Windows recovery snapshots are JSON files under `Backups/<computer name>/` in the toolkit folder. They record a selected set of settings, including registry values, services, firewall rules managed by the toolkit, networking options, and Family Plan state. They do not copy documents, apps, the operating system, or the whole drive.

## Before a change

1. Make a separate backup of important files.
2. In Recovery Mode, select Take Snapshot Now and give it a useful name.
3. Confirm that the new snapshot appears for this PC. If it does not, stop before applying the change.
4. Note the date, profile, and any customized settings you may need to reapply.

The toolkit attempts a snapshot before elevated actions and profiles. Do not assume it succeeded solely because an action started. Keep the USB connected so the snapshot and logs can be written.

## Restore a toolkit snapshot

1. Open Recovery Mode in the dashboard, choose a snapshot from this computer, and preview it.
2. Check the proposed differences. Restoring can overwrite settings changed since the snapshot.
3. Restore, follow the Windows admin prompt, and watch the recovery window for errors.
4. Restart if needed. Test network access, applications, firewall, and account settings.

The recovery engine refuses a snapshot from a different computer name. It also saves the current state before restoring. A preview is useful, but success depends on the current OS state and permissions.

## When the dashboard will not open

From the extracted toolkit folder on Windows, double-click `RECOVERY MODE Windows.bat`. It launches the independent PowerShell recovery menu. If Windows itself cannot boot, use Windows Recovery Environment or a previously created System Restore point. The toolkit snapshot on the USB does not provide a bootable OS.

## Other recovery actions

| Action | Effect and caution |
|---|---|
| Back to Windows defaults | Applies the toolkit's chosen defaults without a snapshot. It cannot reconstruct every personal setting. Prefer a known snapshot. |
| System Restore | Uses Windows restore points for system changes. Availability depends on Windows configuration. |
| Repair Windows files | Runs Windows repair tools; allow time and review output. |
| Reset network | Resets networking and may require a restart or reconnection. |
| Reset hosts file | Removes custom hosts entries, including intentional blocks. |
| Cut or restore internet | Changes network adapter state; the restore control needs the system to remain accessible locally. |
| Safe Mode / Windows Recovery | Changes next boot or restarts the PC; save work first. |

Recovery is a best-effort settings rollback. Inspect the [recovery source](https://github.com/test3457890/PC-Security-Toolkit/blob/main/Engine/Recovery.ps1) for the exact captured and restored fields.

[Home](Home) · [Troubleshooting](Troubleshooting)