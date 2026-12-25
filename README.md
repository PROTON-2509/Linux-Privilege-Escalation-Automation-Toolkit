# Linux Hardening Auditor

A modular Python auditor that checks a Linux host for common misconfigurations — SUID binaries, permissive sudo rules, cron jobs, writable files and kernel version — so they can be fixed before they're abused. Built to learn how privilege-escalation paths work from the defender's side.

> Repository name note: this project started as a "privilege escalation enumeration toolkit" for a cybersecurity academic project. The checks are the same ones an attacker would run after gaining a foothold — which is exactly why running them yourself, defensively, is useful for hardening a host.

## What it checks

- **System information** — OS, version, architecture, hostname, IP address and current user
- **SUID binaries** — finds setuid files and flags ones that appear on a GTFOBins watch-list (awk, bash, find, perl, python, ruby, vim, less, nano, cp, mv, tar)
- **Sudo permissions** — runs `sudo -l` and flags `NOPASSWD` entries as critical in the report
- **Cron jobs** — reads `/etc/crontab` and flags jobs running as root
- **Writable files** — lists files writable by the current user outside `/proc`
- **Kernel version** — captures `uname -a` output for patch-level review

Each check is its own module under `modules/`, and a final report summarises findings with severity tags (`[CRITICAL]`, `[HIGH]`, `[MEDIUM]`) and is saved to `scan_report.txt`.

## Project structure

```
.
├── main/
│   └── main.py            # entry point — runs all checks in sequence
└── modules/
    ├── system_info.py
    ├── suid_scanner.py
    ├── sudo_scanner.py
    ├── cron_scanner.py
    ├── writable_scanner.py
    ├── kernel_scanner.py
    └── report_generator.py
```

## Usage

Requires Python 3 on a Linux host. No third-party dependencies — standard library only.

Clone the repository, then run from the repository root:

```bash
python3 -m main.main
```

The toolkit runs all scanning modules in sequence, prints the findings, and saves a summary report to `scan_report.txt` in the current directory.

> Run it as the user whose privileges you want to audit. Some checks (for example `sudo -l`) reflect the invoking user's configuration.

## Example output

Illustrative — trimmed from a typical run:

```
[+] Collecting System Information...

OS: Linux
Machine: x86_64
Hostname: <hostname>
User: <user>

[+] Scanning for SUID binaries...

/usr/bin/passwd
/usr/bin/sudo

[+] Checking Sudo Permissions...

[+] Scanning Cron Jobs...

[+] Scanning for world-writable files...

===== PRIVILEGE ESCALATION REPORT =====

--- Findings ---

[MEDIUM] SUID binaries found: 2
[HIGH] World writable files: <count>

Report saved as scan_report.txt
```

## Technologies used

- Python 3 (standard library: `subprocess`, `platform`, `socket`, `os`)
- Linux system commands (`find`, `sudo -l`, `uname`, `hostname`)

## Authorised use

This toolkit was developed for educational purposes and defensive hardening. Only run it on systems you own or are explicitly authorised to assess, such as your own machines, labs, or intentionally vulnerable practice VMs. Unauthorised use against systems without permission is illegal.

## Future improvements

- JSON or HTML report generation
- Additional hardening checks (SSH configuration, file capabilities, PATH hygiene)
- Remediation guidance alongside each finding
- Unit tests for the scanner modules

## Author

Krishna Tambare

## Licence

Educational use and cybersecurity learning.
