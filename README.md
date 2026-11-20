# SSH Brute Force Detection Lab — SIEM Log Analysis with Splunk

> ⚠️ **Ethical Disclaimer**: all offensive tests in this repository (brute force, enumeration, exploitation, simulated exfiltration) were performed exclusively against machines I own, in an isolated lab (Kali Linux VM on a private network, UTM). No third-party system was touched. The test accounts with weak passwords used for the exploitation phase were created and removed in the same lab, leaving no permanent traces. Do not use these techniques against systems you do not have explicit authorization to test.

## 📌 Objective

Build a working SIEM environment from scratch (Splunk Enterprise running locally) and use it to investigate, detect and document an SSH brute force attack — covering the whole chain of a real attack: reconnaissance, enumeration, exploitation, post-exploitation, exfiltration. The learning goal is twofold: offensive skills (simulating a realistic attack) and defensive skills (collecting logs, writing detection queries, telling false positives from real threats).

## 🧩 Context / Scenario

Personal lab (see [home-lab-cybersecurity](https://github.com/luigiderosa2299-gif/home-lab-cybersecurity)): Kali Linux VM on UTM, private home network. Splunk Enterprise installed locally on the Mac host (Free license, 500 MB/day). The SSH authentication logs of the Kali VM were periodically exported from `journalctl` and loaded manually into Splunk for analysis.

## 🛠 Technologies and Tools

- **Splunk Enterprise** (local, Free license) — log collection, indexing and querying (SPL)
- **Python 3** con [`paramiko`](https://www.paramiko.org/) — scripting of the brute force and of the exfiltration via SFTP
- **nmap** — reconnaissance and enumeration (port scan, SSH version fingerprint, supported cryptographic algorithms)
- **NetExec** — brute force attempt against SMB (blocked by Windows hardening, documented as a limitation encountered)
- **systemd journal** (`journalctl`) — native log source on Kali Linux (no `/var/log/auth.log`, journal-only system)
- Environment: Kali Linux VM (target/attacker depending on the phase) on UTM, private network `192.168.100.0/24`

## ⚙️ What I Did

### 1. Setup and baseline
Installed Splunk Enterprise locally and configured ingestion of the Kali VM's SSH logs. Characterized the "normal" traffic baseline (public-key logins, no passwords, a single usual source) before looking for anomalies.

### 2. Investigation of historical anomalies (false positives)
Analyzed two real episodes found in the logs:
- A login pattern from a never-before-seen internal IP, which turned out — after checking the context — to be another personal device on the same home network (false positive confirmed by later successful sessions from the same IP)
- A statistical spike of 641 successful logins in 2 hours from a single source, recognized as legitimate automated traffic (setup tooling), not an attack

Both cases are documented in [`docs/alert-ssh-login-investigation.md`](docs/alert-ssh-login-investigation.md) with a 5-step triage playbook: identification → context gathering → assessment → decision → documentation ([`docs/triage-playbook.md`](docs/triage-playbook.md)).

### 3. Simulation of a realistic attack (full kill chain)
📄 **Full technical evidence with real output for each phase**: [`docs/attack-chain-walkthrough.md`](docs/attack-chain-walkthrough.md)

- **Reconnaissance**: `nmap -sV -p-` to discover ports and service versions
- **Enumeration**: `ssh2-enum-algos` to analyze the supported cryptographic algorithms (confirmed a modern, hardened SSH configuration — support for post-quantum key exchange)
- **Exploitation**: created a temporary test account with a weak password ([`scripts/bruteforce_exploitation.py`](scripts/bruteforce_exploitation.py)), successfully cracked with a dictionary of common passwords
- **Post-Exploitation**: ran post-access reconnaissance commands (`whoami`, `id`, `uname -a`), created a fake "sensitive" file
- **Exfiltration**: transferred the fake file out of the compromised machine via SFTP ([`scripts/exfiltration_simulation.py`](scripts/exfiltration_simulation.py))
- **Cleanup**: removed the test account and every temporary file, no permanent trace left on the system

### 4. Detection with Splunk (SPL queries)
Wrote SPL queries to detect the brute force pattern, based on time windows (`bucket`/`timechart`) and thresholds of failed attempts per unit of time. Main query:
```spl
index=main host="kali*" "Failed password" earliest=0
| bucket _time span=1m
| stats count by _time
| where count >= 5
```
**Limitation documented honestly**: fixed time windows can "split" an attack across a minute boundary, so that neither window exceeds the threshold on its own. Professional SIEMs solve this with sliding windows — a known limitation, not hidden in the report.

### 5. Supporting Python scripts
- [`scripts/log_parser.py`](scripts/log_parser.py) — basic parser that counts and filters log events by keyword
- [`scripts/bruteforce_simulation.py`](scripts/bruteforce_simulation.py) — initial brute force simulation (single user, 10 passwords) used to validate the detection query
- [`scripts/bruteforce_exploitation.py`](scripts/bruteforce_exploitation.py) — full exploitation against a test account
- [`scripts/exfiltration_simulation.py`](scripts/exfiltration_simulation.py) — data exfiltration simulation via SFTP

### 6. Dashboard Splunk
Built a dashboard with 4 panels: timeline of successful/failed logins over time, brute force spike isolated by time window, distribution of source IPs of failed attempts (baseline vs false positive vs true positive), comparison of successful logins per user (baseline `kali` vs compromised account `labtest`).

![Dashboard Splunk](screenshots/dashboard-1.png)

## 🧱 Obstacles Encountered (and How I Solved Them)

- **`journalctl`/`lastb` do not exist on macOS**: every real log exercise has to be done on the Linux VM over SSH, not on the Mac host.
- **Minimal Kali without `rsyslog`**: no `/var/log/auth.log`, only the systemd journal — filtered with `journalctl -u ssh` instead of from a file.
- **Paramiko does not validate only the password**: by default it also tries any available SSH keys (`look_for_keys=True`), returning false "successes". Solved by forcing `look_for_keys=False, allow_agent=False`.
- **Rockyou.txt cannot be decoded by NetExec**: it contains non-UTF8 bytes (a list of real leaked passwords). Solved by creating a smaller, cleaner, targeted wordlist.
- **Hydra incompatible with modern SMB**: Hydra's SMB module still negotiates assuming SMB1, while Windows 10/11 uses SMB2/3. Solved by switching to NetExec, a more modern tool.
- **Windows 11 Home does not support inbound Remote Desktop**: an edition limitation, not a configuration one. Tried an alternative target (SMB) but it was blocked by deeper network hardening (NetBIOS session setup) — documented as a time limit I ran into, not solved in this iteration.
- **OpenSSH `srclimit`**: an unexpected discovery — the SSH server has a built-in defense mechanism that automatically slows down connections after closely spaced failed attempts, observed directly in the logs during testing.

## 🎯 Recommended Remediation

- Rate limiting/fail2ban on exposed SSH ports (in addition to the native `srclimit` already observed)
- MFA for accounts with critical SSH access
- SIEM alerts with a dynamic threshold or sliding window, not just fixed buckets
- Disable password authentication on SSH entirely where not needed (key-only, as already configured in this lab)
