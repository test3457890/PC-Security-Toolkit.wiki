# PC Security Toolkit

A portable dashboard for reviewing security settings and running selected maintenance and hardening actions. The full Windows experience uses PowerShell. macOS and Linux use Python 3 for scanning and reports. Start with a scan and review each proposed change before applying it.

## Read this first

- [Getting started](Getting-Started): download, launch, first scan, and platform requirements.
- [Features and platforms](Features-and-Platforms): what each tab does and where actions are available.
- [Windows profiles](Windows-Profiles): choose a profile and understand its effects.
- [Recovery and backups](Recovery-and-Backups): preview and restore snapshots, plus emergency recovery.
- [USB use and privacy](USB-Use-and-Privacy): portable use, saved data, and realistic limits.
- [Troubleshooting](Troubleshooting): common launch and device scan problems.

## Quick start

1. Download the repository ZIP from the [Code page](https://github.com/test3457890/PC-Security-Toolkit) and extract the entire folder. Keep the Engine, Profiles, and Tools folders together with the launchers.
2. On Windows, run `START HERE Windows.bat`. On macOS, run `START HERE Mac.command` with Python 3 installed. On Linux, run `bash "START HERE Linux.sh"`.
3. Keep the terminal window open. The dashboard opens on this computer at `127.0.0.1`, normally port `8765`.
4. Run a scan and read the findings. A score is a guide to inspect, not proof that a device is safe or infected.
5. Before any change, save a backup of important files, review the script or action, and confirm the recovery snapshot was created.

The toolkit cannot guarantee that every action will succeed or that every setting can be restored. Do not run hardening profiles on a school, work, or friend's computer without the owner's permission. For the existing short reference, see [READ ME FIRST.txt](https://github.com/test3457890/PC-Security-Toolkit/blob/main/READ%20ME%20FIRST.txt).
