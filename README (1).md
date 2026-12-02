# Project 8 – SSH and Authentication Hardening with MFA

**Course:** CIS 605 – Operating System Security, University of Tabuk
**Author:** marwa

Hardening SSH access on a Linux VM using key-based authentication, TOTP multi-factor authentication, account lockout against brute-force attacks, strong cryptographic algorithms, and source IP restriction, with a console-only recovery account and a VM snapshot.

---

## Table of Contents

1. [Objective](#objective)
2. [Environment & Versions](#environment--versions)
3. [Prerequisites](#prerequisites)
4. [Before You Start: Snapshot & Recovery Account](#before-you-start-snapshot--recovery-account)
5. [Setup Instructions](#setup-instructions)
6. [Security Controls Summary](#security-controls-summary)
7. [Testing](#testing)
8. [Results](#results)
9. [Limitations & Challenges](#limitations--challenges)
10. [Cleanup & Recovery](#cleanup--recovery)
11. [Repository Contents](#repository-contents)

---

## Objective

- Review the baseline SSH configuration with `ssh-audit` and remove weak algorithms
- Enforce **key-based authentication** (Ed25519); disable password and root login
- Add **TOTP MFA** (Google Authenticator) through PAM
- Configure an **account lockout policy** (`pam_faillock`)
- Restrict SSH access to a trusted source (`AllowUsers user@IP`)

## Environment & Versions

| Component | Details |
|---|---|
| OS | Ubuntu 26.04.1 LTS (VirtualBox VM) |
| SSH | OpenSSH 10.2p1 (Ubuntu-2ubuntu3.8) |
| MFA module | `libpam-google-authenticator` |
| Network | Dual adapter: NAT (internet) + Host-Only (client connections) |
| Server (Host-Only) IP | `192.168.56.101` |
| Client | Windows command line (PowerShell), `192.168.56.1` |
| Accounts | `sec_user` (remote test user), `marwa` (admin), `backup_admin` (console-only recovery account) |

## Prerequisites

- An account with `sudo` privileges
- An Ed25519 SSH key pair on the client machine
- The Google Authenticator app on a mobile device
- `ssh-audit` for the baseline and final reviews

## Before You Start: Snapshot & Recovery Account

### VM snapshot

Take a snapshot **before** changing security-critical settings so you can roll back if SSH locks you out.
 
**VirtualBox GUI**

1. Shut the VM down (`sudo poweroff`) or keep it running for a live snapshot.
2. In VirtualBox Manager select the VM, then open the **Snapshots** tab.
3. Click **Take**, enter a name (for example `P8_Pre_Hardening`) and a short description, then confirm.
4. To roll back: select the snapshot and click **Restore**.

**Command line (Windows host)**

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" snapshot "<VM name>" take "P8_Pre_Hardening" --description "Before SSH hardening" --live
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" snapshot "<VM name>" list
```

> In this project a snapshot of the **final verified, hardened state** (`P8_Hardened_Final`) was taken. A snapshot before hardening was not taken, so the cleanup procedure below is the rollback path to the default configuration.

### Recovery account

`backup_admin` is a local account with `sudo` rights that is **not** listed in `AllowUsers` and has no TOTP enrolled. It cannot log in over SSH and is used only from the VirtualBox console if SSH access breaks. Protect it with a strong password.

## Setup Instructions

### 1. Baseline audit

```bash
ssh-audit --no-colors localhost > ssh_baseline_report.txt
```

### 2. Generate and deploy the SSH key

On the client:

```bash
ssh-keygen -t ed25519
scp ~/.ssh/id_ed25519.pub user@<IP>:~/
```

On the server:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat ~/id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### 3. Install and enroll MFA

```bash
sudo apt install libpam-google-authenticator -y
google-authenticator
```

Scan the QR code with the Google Authenticator app and store the emergency scratch codes safely. Do **not** publish the secret key, QR code or scratch codes in the Evidence folder.

### 4. Apply SSH policies

```bash
sudo nano /etc/ssh/sshd_config.d/00-security.conf
```

```text
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes

KbdInteractiveAuthentication yes
AuthenticationMethods publickey,keyboard-interactive

AllowUsers marwa@192.168.56.1 sec_user@192.168.56.1
```

> **Why `00-`?** OpenSSH uses the **first** value it reads for most directives, and files in `/etc/ssh/sshd_config.d/` are read in alphabetical order. Naming the file `00-security.conf` makes these values win over Ubuntu's default files, without editing `/etc/ssh/sshd_config`.

### 5. Cryptographic hardening

Restrict the algorithms to the strong set shown in `ssh_final_report.txt`. Adjust this example to match the file you actually use:

```text
KexAlgorithms sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org
HostKeyAlgorithms ssh-ed25519,rsa-sha2-512,rsa-sha2-256
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,umac-128-etm@openssh.com
```

Verify the effective values:

```bash
sudo sshd -T | grep -Ei "^(kexalgorithms|hostkeyalgorithms|ciphers|macs)"
```

### 6. Configure PAM (faillock & TOTP)

```bash
sudo nano /etc/pam.d/sshd
```

```text
auth required pam_faillock.so preauth silent deny=3 unlock_time=120
auth [success=1 default=ignore] pam_google_authenticator.so
auth [default=die] pam_faillock.so authfail
auth sufficient pam_faillock.so authsucc
```

### 7. Test the syntax, then restart

Keep an existing SSH session open while you test a new one.

```bash
sudo sshd -t
sudo systemctl restart ssh
```

### 8. Final audit

```bash
ssh-audit --no-colors localhost > ssh_final_report.txt
```

## Security Controls Summary

| Control | Implementation |
|---|---|
| Cryptographic hardening | Baseline: 6 `[fail]` and 7 `[warn]` entries; final: none (see Evidence) |
| Key-based auth | Ed25519 keys; password and root login disabled |
| MFA | `libpam-google-authenticator` + `AuthenticationMethods publickey,keyboard-interactive` |
| Lockout policy | `pam_faillock`: 3 failures, locked for 120 seconds |
| Source restriction | `AllowUsers marwa@192.168.56.1 sec_user@192.168.56.1` |
| Recovery | `backup_admin` (console only, no SSH), `sshd -t` before restart, VM snapshot |

## Testing

See [`Test_Checklist.md`](Test_Checklist.md) for each test's steps, expected result, actual result and status, and the Evidence folder for screenshots and logs.

## Results

The cryptographic baseline improved (all `[fail]` and `[warn]` findings removed), password and root login are refused, key-plus-code login works from the trusted client, failed codes are recorded by faillock, and logins from untrusted sources are rejected by `AllowUsers`.

## Limitations & Challenges

- **PAM order:** with the plain `required` flag, valid TOTP codes still failed because PAM continued to the `authfail` line. The jump logic `[success=1 default=ignore]` fixed this.
- **Config precedence:** default Ubuntu files override later settings, hence `00-security.conf`.
- **Source restriction** by `AllowUsers user@IP` is weaker than a firewall rule or a jump host.
- **Lockout can be abused** to deny service to a user; the 120-second window limits the impact.
- **TOTP** does not protect against malware on the client or theft of the authenticator device.
- **Snapshot:** no snapshot was taken before hardening; only the final state was captured.

## Cleanup & Recovery

1. Remove the custom SSH configuration (and any separate crypto drop-in):
   ```bash
   sudo rm /etc/ssh/sshd_config.d/00-security.conf
   ```
2. Revert `/etc/pam.d/sshd`: remove the faillock/TOTP lines and uncomment `@include common-auth`.
3. Unlock any locked accounts:
   ```bash
   sudo faillock --user <username> --reset
   ```
4. Test and restart SSH:
   ```bash
   sudo sshd -t && sudo systemctl restart ssh
   ```
5. If SSH is broken, log in as `backup_admin` from the VirtualBox console, or restore the VM snapshot.

## Repository Contents

| Item | Description |
|---|---|
| `README.md` | This file |
| `Test_Checklist.md` | Test steps, expected and actual results |
| `Technical_Report` | Objective, environment, implementation, testing, results, limitations, conclusion |
| `00-security.conf` | SSH hardening drop-in |
| `Evidence/` | `ssh_baseline_report.txt`, `ssh_final_report.txt`, screenshots, logs |
