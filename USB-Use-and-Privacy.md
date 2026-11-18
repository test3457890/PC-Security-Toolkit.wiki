# USB use and privacy

The current repository can be extracted onto a USB drive and started manually from its Windows, Mac, or Linux launcher. Keep the entire folder together. The toolkit writes reports, logs, configuration, and Windows snapshots beside the program on that drive when writable.

## What portable means here

- Plugging in the drive does not automatically execute the toolkit. Modern Windows systems generally do not run USB programs through ordinary AutoRun. Launch it yourself and obtain permission from the device owner.
- The Windows dashboard runs in the host operating system. Windows can retain normal device, browser, execution, security, and system logs. Removing the USB does not erase those traces or undo Windows settings applied by a profile.
- This is not a bootable privacy operating system, a Tails equivalent, or a guaranteed trace-free session. No such behavior is implemented in this repository.
- A user with admin rights or malware already on the computer can inspect or affect a process running there. Avoid handling secrets on an untrusted host.

## Where information is stored

| Location | Contents |
|---|---|
| `Backups/<computer name>/` | Windows settings snapshots for recovery |
| `Logs/<computer name>/` | Actions, output, and errors; older toolkit logs are pruned by the server after about 30 days |
| `Reports/` | Saved security reports |
| `Config/` | Preferences and Family Plan configuration |

These generated folders are excluded by the repository's Git ignore rules, but a USB drive can still be lost or copied. Protect it accordingly. Inspect and redact logs before attaching them to an issue. A Family Plan parent PIN controls the toolkit screen; it does not encrypt the drive or replace Windows account permissions.

## Local server

The Windows and Python servers bind to `127.0.0.1`, try port `8765`, and choose another local port if occupied. They use a fresh session token for API requests and validate local requests. Keep the terminal open only while using the toolkit, close it when done, and do not expose its local service through a proxy or port forwarding. Localhost binding does not make a compromised host safe.

## Before unplugging

Finish active scans and scripts. Confirm that reports and snapshots were written, close the dashboard and its terminal, and safely eject the USB. If you applied persistent Windows settings, restore them deliberately if that is your goal. Unplugging alone does not roll them back.

[Home](Home) · [Recovery and backups](Recovery-and-Backups)