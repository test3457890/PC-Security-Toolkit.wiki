# Features and platforms

The dashboard shares one interface, but the actions differ by operating system. The current source contains a Windows PowerShell server and a separate macOS/Linux Python server.

| Area | Windows | macOS and Linux |
|---|---|---|
| Overview | Security scan and findings | Platform-specific scan and findings |
| Storage | Cache and large download review; selected cleanup actions | Storage and large download review; limited local actions |
| Ports and extensions | Listening connections, startup entries, extension review, selected block or disable actions | Read-only inspection and guidance |
| Privacy and network | Defender, firewall, UAC, encryption, Secure Boot, and other Windows checks | Platform-specific checks where commands exist |
| Script Builder | Windows profiles and selected hardening actions | Guidance only |
| Mobile devices | USB device detection; optional tools extend Apple and Android checks | Basic available checks vary by platform and dependencies |
| Family Plan | Windows account, hosts, DNS, and related settings | Guidance only |
| Recovery | Toolkit snapshots and Windows repair actions | Use the platform's own backup and recovery tools |
| Reports and logs | Save reports and inspect activity logs | Save reports and inspect activity logs |

The presence of a tab does not mean its Windows controls work on macOS or Linux. Review the button's description and live status before using it.

## Optional components

- Ollama on the same computer can provide a local AI advisor when a model is installed and its local service is running. Without it, the dashboard uses built-in replies. Do not treat either as a forensic verdict.
- HitmanPro is optional and must be obtained separately from its publisher. The repository's [Tools guide](https://github.com/test3457890/PC-Security-Toolkit/blob/main/Tools/README.md) lists the expected file placement.
- Android scanning can use Google's `adb` tools when installed separately.
- Windows Apple device checks use included libimobiledevice binaries and may also need Apple's Windows driver. Smart App Control may block unsigned binaries. Keep that protection enabled and use basic checks if blocked.

## Limits of the scan

The score is a rule-based summary of checks implemented in the source. A clean result does not prove that malware is absent; an open port can be intentional. The dashboard is a local administration tool, not an antivirus replacement or an isolated operating system. Save a report, inspect the evidence, and use established security tools when a device appears compromised.

[Home](Home) · [Windows profiles](Windows-Profiles) · [USB use and privacy](USB-Use-and-Privacy)