# Windows profiles

The Script Builder provides four PowerShell profiles. Each edits Windows settings and can affect networking, services, browser behavior, and power management. The profile names describe intended use, not a guarantee of compatibility.

| Profile | Intended use | Examples of changes to review |
|---|---|---|
| Travel Hardening | Public Wi-Fi and travel | Disables some remote services and network discovery features, adds public-network firewall rules, changes screen lock and privacy settings, clears selected caches |
| School Laptop | Personal laptop used for classes and coding | Adjusts network discovery and selected local database service startup, screen lock, privacy and Defender settings |
| Work Professional | Office, VPN, and collaboration apps | Changes privacy and browser settings, networking and endpoint settings |
| Gaming and Lab Mode | Games, VMs, and network labs | Changes delivery optimization and background behavior, privacy and networking settings while aiming to preserve lab use |

Source: [Profiles folder](https://github.com/test3457890/PC-Security-Toolkit/tree/main/Profiles). Read the exact script for your chosen profile before running it. Scripts can differ from this summary as the project changes.

## Safe workflow

1. Use a personal Windows PC where you have permission to change system settings. On managed devices, ask the administrator first.
2. Back up personal data. Create and confirm a toolkit snapshot, and use a Windows restore point when available.
3. In Script Builder, inspect the generated script. Check services, firewall rules, Defender settings, DNS, browser password manager settings, and cache deletion for your use case.
4. Run one profile, keep the USB connected, and observe the elevated PowerShell window and logs. Do not stack profiles before checking the result.
5. Test Wi-Fi, VPN, school or work apps, game launchers, VMs, and any remote access you actually rely on. Re-scan and save a report.
6. If something breaks, preview and restore the pre-change snapshot. See [Recovery and backups](Recovery-and-Backups).

The scripts attempt to take a snapshot before edits, but code can fail, permissions can differ, and a restore may not cover every side effect. A script's completion message is not a compatibility test.

[Home](Home) · [Getting started](Getting-Started)