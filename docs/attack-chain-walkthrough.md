# Kill Chain Walkthrough — Evidence by Phase

Technical evidence document for each phase of the simulated attack, with real output of the commands run against the lab (Kali Linux VM, private network).

---

## 1. Reconnaissance

Full port scan and service version detection:

```bash
$ nmap -sV -p- 127.0.0.1
```

```
PORT      STATE SERVICE VERSION
22/tcp    open  ssh     OpenSSH 10.5p1 Debian 1 (protocol 2.0)
38261/tcp open  http    Golang net/http server
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

**Result**: identified the SSH service as the main target (port 22, OpenSSH 10.5p1).

---

## 2. Enumeration

Analysis of the cryptographic algorithms supported by the SSH service:

```bash
$ nmap -p22 --script ssh2-enum-algos,ssh-hostkey 127.0.0.1
```

```
| ssh2-enum-algos:
|   kex_algorithms: (10)
|       mlkem768x25519-sha256
|       sntrup761x25519-sha512
|       curve25519-sha256
|       ecdh-sha2-nistp256
|       ecdh-sha2-nistp384
|       ecdh-sha2-nistp521
|   server_host_key_algorithms: (4)
|       rsa-sha2-512
|       rsa-sha2-256
|       ecdsa-sha2-nistp256
|       ssh-ed25519
|   encryption_algorithms: (6)
|       chacha20-poly1305@openssh.com
|       aes128-gcm@openssh.com
|       aes256-gcm@openssh.com
|       aes128-ctr / aes192-ctr / aes256-ctr
```

**Result**: modern, hardened SSH configuration — support for post-quantum key exchange (`mlkem768x25519`), no legacy/weak algorithms enabled (no `diffie-hellman-group1`, no CBC-only ciphers). A positive finding worth reporting, not just vulnerabilities.

---

## 3. Exploitation

Created a temporary test account with a weak password, used exclusively for this exercise:

```bash
$ sudo useradd -m -s /bin/bash labtest
$ echo 'labtest:Summer2026' | sudo chpasswd
```

Brute force script ([`scripts/bruteforce_exploitation.py`](../scripts/bruteforce_exploitation.py)) run against the account:

```
[fallito] password errata: 123456
[fallito] password errata: password
[fallito] password errata: qwerty
[fallito] password errata: letmein
[successo] password corretta trovata: Summer2026
labtest
uid=1001(labtest) gid=1001(labtest) groups=1001(labtest)
Linux kali 7.1.5+kali-arm64 #1 SMP PREEMPT Kali 7.1.5-1kali1 (2026-07-29) aarch64 GNU/Linux

[fallito] password errata: changeme
[fallito] password errata: football1
```

**Result**: access obtained on the 5th attempt out of 7, with confirmation of identity (`whoami`), permissions (`id`) and system (`uname -a`) via commands run remotely in the newly opened session.

---

## 4. Post-Exploitation / Discovery

Created a fake "sensitive" file to simulate valuable data found after gaining access:

```bash
labtest@kali:~$ mkdir -p ~/documenti
labtest@kali:~$ cat ~/documenti/secrets.txt
CONFIDENZIALE - dati di test per il lab
Cliente: ACME Corp
Carta: 4111-XXXX-XXXX-1234 (fittizio)
```

---

## 5. Exfiltration

Transfer of the fake file from the compromised machine to the outside (the Mac host), via SFTP ([`scripts/exfiltration_simulation.py`](../scripts/exfiltration_simulation.py)):

```
Exfiltration completata: file copiato sul Mac.
CONFIDENZIALE - dati di test per il lab
Cliente: ACME Corp
Carta: 4111-XXXX-XXXX-1234 (fittizio)
```

**Result**: file present and verified on the external machine, confirming the exfiltration succeeded.

---

## 6. Cleanup

```bash
$ sudo userdel -r labtest
```

Test account and home directory removed, no permanent trace left on the system.

---

## 7. Detection (Splunk)

This whole chain (failed attempts, successful login as `labtest`) was captured in the SSH logs exported from `journalctl -u ssh` and loaded into Splunk, where it is visible in the dashboard — see [`README.md`](../README.md#6-dashboard-splunk) for the screenshot and the detection SPL queries.
