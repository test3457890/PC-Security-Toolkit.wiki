# Troubleshooting

Start with the terminal output, then check `Logs/<computer name>/` in the extracted toolkit folder. Keep the original files together. Logs can contain private system details, so redact them before sharing.

| Symptom | Checks and next step |
|---|---|
| Browser opens but live controls do not work | Start the appropriate launcher and keep its terminal open. Use the address printed in the terminal, especially if port 8765 was busy. Reload once. Opening `Engine/Live Toolkit.html` directly does not start the local server. |
| Windows launcher closes or reports a script error | Run it from an extracted folder, not inside the ZIP. Check PowerShell and the console error. If the ZIP was marked as downloaded from the internet, verify its source before using Windows Properties > Unblock. |
| Windows security blocks a file | Check the exact filename and publisher or source. Do not turn off Defender or Smart App Control to force it. The basic dashboard can run without optional unsigned mobile tools. |
| Admin action does not run | Watch for the Windows UAC prompt and review the elevated window. Managed PCs may prohibit the action. Confirm a snapshot exists before retrying. |
| Python not found on Mac or Linux | Install Python 3 from a trusted source, then run the platform launcher again. Some scan fields need system utilities such as `lsof` or `ss`. |
| Apple device is not detected | Use a data-capable USB cable, unlock the device, and accept its Trust prompt. On Windows, full checks may need Apple's driver and the bundled tools. Smart App Control can prevent those unsigned tools from running. |
| Android detail is missing | Install official Android SDK Platform-Tools as described in [Tools/README.md](https://github.com/test3457890/PC-Security-Toolkit/blob/main/Tools/README.md), connect by cable, and authorize debugging only if you understand and need it. |
| A profile changed connectivity or an app | Use [Recovery and backups](Recovery-and-Backups) to preview and restore the snapshot from before that profile. Network reset and Windows System Restore are separate options with broader effects. |
| USB folder is read-only or full | Make space or use a writable folder. Confirm reports, logs, and snapshots really appeared before relying on them. |

## Reporting a bug

Open an [issue](https://github.com/test3457890/PC-Security-Toolkit/issues) with your OS version, the launcher used, the exact step, expected and actual result, and a short redacted error excerpt. Never post passwords, tokens, full logs, device identifiers, recovery keys, or private reports. State whether a snapshot was successfully created and whether recovery worked.

## When a computer may be compromised

Disconnect it from networks if appropriate, preserve relevant evidence, and use a trusted security professional or established incident response process. A toolkit scan or score alone cannot confirm or rule out compromise.

[Home](Home) · [Getting started](Getting-Started)