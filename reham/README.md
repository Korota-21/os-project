# Project 8 – SSH and Authentication Hardening with MFA

**Course:** CIT 605 – Operating System Security, University of Tabuk
**Team:** Marwa, Abeer, Reham

Hardening remote administration of a Linux server over SSH using key-based authentication, a TOTP second factor, account lockout, a strong cryptographic configuration, and source-IP restriction. Every control is validated with a repeatable test and before/after evidence.

---

## Table of Contents

1. [Objective](#1-objective)
2. [Environment & Versions](#2-environment--versions)
3. [Prerequisites](#3-prerequisites)
4. [Repository Structure](#4-repository-structure)
5. [Setup Instructions](#5-setup-instructions)
6. [Security Controls Summary](#6-security-controls-summary)
7. [Testing & Results](#7-testing--results)
8. [Troubleshooting](#8-troubleshooting)
9. [Limitations](#9-limitations)
10. [Cleanup & Recovery](#10-cleanup--recovery)
11. [Reproducibility](#11-reproducibility)
12. [Conclusion](#12-conclusion)

---

## 1. Objective

A default OpenSSH installation accepts password logins, allows a single authentication factor, permits several login attempts per connection, and offers weak legacy algorithms. The goal of this project is to close those gaps with six layered controls ("gates") and to prove each one works:

| Gate | Control | Protects against |
|---|---|---|
| 1 | Strong cryptography only | Weak/broken algorithms (NIST curves, SHA-1, short MAC tags) |
| 2 | Source restriction (`AllowUsers`) | Logins from any machine other than the trusted client |
| 3 | Key-based authentication (Ed25519) | Password guessing and stolen/reused passwords |
| 4 | Root login disabled | Direct access to the all-powerful, well-known `root` account |
| 5 | TOTP second factor (MFA) | A stolen private key alone being enough to log in |
| 6 | Account lockout (`pam_faillock`) | Brute-forcing the 6-digit TOTP code |

## 2. Environment & Versions

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Ubuntu Server 26.04.1 LTS (hostname `server`) |
| Kernel | Linux 7.0.0-44-generic x86_64 |
| VM resources | 2 vCPU, 2 GB RAM, 25 GB disk |
| SSH server | OpenSSH 10.2p1 (Ubuntu package) |
| Audit tool | ssh-audit 3.3.0 |
| MFA module | libpam-google-authenticator 20250213-1.11 |
| Lockout module | pam_faillock (part of PAM in Ubuntu) |
| Time sync | chrony (default in Ubuntu 26.04) |
| Network | Adapter 1: NAT (internet) · Adapter 2: Host-only (`192.168.56.0/24`) |
| Server IP | `192.168.56.101` |
| Client | Windows 11, PowerShell 5.1, built-in OpenSSH client, IP `192.168.56.1` |
| Authenticator app | Google Authenticator (mobile, used without a Google account) |

**Accounts on the server**

| Account | Role |
|---|---|
| `<admin_user>` | Administrator (`sudo`) and recovery account (shown as `reham` in the evidence screenshots) |
| `sec_user` | Unprivileged test account used for all tests |

## 3. Prerequisites

- VirtualBox installed, and the Ubuntu Server 26.04.1 ISO.
- A Windows client with the built-in OpenSSH client (`ssh`, `ssh-keygen`).
- A mobile phone with the Google Authenticator app.
- Console access to the VM (the VirtualBox window) kept open at all times as a recovery path.
- A VM snapshot before every risky change.

## 4. Repository Structure

```text
.
├── README.md
├── Test_Checklist.md
├── Implementation_Files/
│   ├── config/
│   │   ├── 00-security.conf    # /etc/ssh/sshd_config.d/00-security.conf
│   │   ├── 01-crypto.conf      # /etc/ssh/sshd_config.d/01-crypto.conf
│   │   └── pam.d-sshd          # /etc/pam.d/sshd (final)
│   └── reports/
│       ├── audit_before.txt    # ssh-audit baseline
│       └── audit_after.txt     # ssh-audit after hardening
└── Evidence/
    ├── 00_system.png … 16_snapshots.png
    └── Troubleshooting/
        └── T1_… T3_… screenshots
```

## 5. Setup Instructions

> **Safety rules used throughout:** keep one SSH session open while changing settings, run `sudo sshd -t` before every `restart`, back up PAM files before editing, and take a VirtualBox snapshot after each stage.

### 5.1 Create the VM

1. Create a VM with the resources above and attach the Ubuntu Server 26.04.1 ISO.
2. **Settings → Network:** Adapter 1 = NAT, Adapter 2 = Host-only Adapter.
3. Install Ubuntu Server: create an admin user, and **do not** tick *Install OpenSSH server* (it is installed manually so the default state can be recorded).
4. Record the environment:

```bash
hostnamectl
ip -4 a show enp0s8      # should show 192.168.56.101
```

Evidence: `00_system.png`. Snapshot: `clean-install`.

### 5.2 Install OpenSSH and ssh-audit

```bash
# Fix for an unreachable regional mirror (see Troubleshooting T1)
sudo sed -i 's|http://sa.archive.ubuntu.com|http://archive.ubuntu.com|g' /etc/apt/sources.list.d/ubuntu.sources

# Force IPv4 for apt (see Troubleshooting T2)
echo 'Acquire::ForceIPv4 "true";' | sudo tee /etc/apt/apt.conf.d/99force-ipv4

sudo apt update
sudo apt install -y openssh-server ssh-audit
sudo adduser sec_user
```

Snapshot: `baseline`.

### 5.3 Record the baseline (before any hardening)

```bash
sudo sshd -T | grep -E '^(password|permitroot|pubkeyauth|kbd|authenticationm|maxauth)'
ssh-audit -n localhost > audit_before.txt
ssh-audit localhost | grep -E 'fail|warn'
```

From Windows, confirm that a password-only login works:

```powershell
ssh sec_user@192.168.56.101
```

Evidence: `01_config_before.png`, `02_audit_before.png`, `03_password_login_before.png`

### 5.4 Key-based authentication

On Windows (PowerShell):

```powershell
ssh-keygen -t ed25519

# Install the public key for both accounts
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh sec_user@192.168.56.101 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <admin_user>@192.168.56.101 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"

# Prove the key works with passwords disabled on the client side
ssh -o PasswordAuthentication=no sec_user@192.168.56.101
```

Evidence: `04_key_login.png`. Snapshot: `keys-done`.

### 5.5 Disable password and root login

```bash
sudo tee /etc/ssh/sshd_config.d/00-security.conf > /dev/null << 'EOF'
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
EOF

sudo sshd -t
sudo systemctl restart ssh
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication)'
```

> The file is named `00-…` because OpenSSH reads `sshd_config.d/*.conf` alphabetically and the **first** value obtained for a keyword wins, so these settings override the Ubuntu defaults.

Evidence: `04b_hardening_config.png`, `06b_config_after.png`. Snapshot: `passwords-blocked`.

### 5.6 TOTP second factor (MFA)

```bash
sudo apt install -y libpam-google-authenticator
```

Run `google-authenticator` **as each user** (`sec_user` via `sudo -iu sec_user`, then the admin account), scan the QR code with the app, and answer:

| Prompt | Answer | Reason |
|---|---|---|
| Time-based tokens? | `y` | TOTP (new code every 30 s) |
| Update `~/.google_authenticator`? | `y` | Save the shared secret |
| Disallow multiple uses of the same token? | `y` | Blocks replay of an observed code |
| Increase window to 17 codes? | `n` | Keep the default ±30 s window; fix the clock instead |
| Enable rate-limiting? | `y` | Max 3 attempts per 30 s |

> The QR code, secret key and emergency scratch codes are **not** included in the evidence because they reveal the shared secret.

Edit PAM so the TOTP code replaces the password:

```bash
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
sudo sed -i 's/^@include common-auth/#@include common-auth/' /etc/pam.d/sshd
sudo sed -i '/^#@include common-auth/a auth required pam_google_authenticator.so' /etc/pam.d/sshd
head -8 /etc/pam.d/sshd
```

Require **both** the key and the code in SSH:

```bash
echo -e "KbdInteractiveAuthentication yes\nAuthenticationMethods publickey,keyboard-interactive" | sudo tee -a /etc/ssh/sshd_config.d/00-security.conf
sudo sshd -t
sudo systemctl restart ssh
```

> The comma in `publickey,keyboard-interactive` means **both** methods are required, in that order.

Evidence: `07a_mfa_config.png`, `07b_mfa_success.png`. Snapshot: `mfa-done`.

### 5.7 Account lockout (pam_faillock)

```bash
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak2
sudo sed -i 's/^auth required pam_google_authenticator.so$/auth required pam_faillock.so preauth silent deny=3 unlock_time=120\nauth [success=1 default=ignore] pam_google_authenticator.so\nauth [default=die] pam_faillock.so authfail\nauth sufficient pam_faillock.so authsucc/' /etc/pam.d/sshd
head -12 /etc/pam.d/sshd
```

Resulting authentication stack:

```text
#@include common-auth
auth required pam_faillock.so preauth silent deny=3 unlock_time=120
auth [success=1 default=ignore] pam_google_authenticator.so
auth [default=die] pam_faillock.so authfail
auth sufficient pam_faillock.so authsucc
```

| Line | Role |
|---|---|
| `preauth` | Before checking the code, reject immediately if the account is already locked |
| `success=1` | Correct code → skip the next line (do not count it as a failure) |
| `authfail` | Wrong code → record a failure and deny |
| `authsucc` | Successful login → reset the failure counter |

PAM reads this file on every login, so no SSH restart is needed.

Evidence: `08a_faillock_config.png`. Snapshot: `faillock-done`.

### 5.8 Strong cryptographic configuration

Based on the `ssh-audit` baseline, every algorithm flagged `[fail]` or `[warn]` was removed:

```bash
sudo tee /etc/ssh/sshd_config.d/01-crypto.conf > /dev/null << 'EOF'
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,umac-128-etm@openssh.com
HostKeyAlgorithms ssh-ed25519,rsa-sha2-512,rsa-sha2-256
EOF

sudo sshd -t
sudo systemctl restart ssh
ssh-audit -n localhost > audit_after.txt
ssh-audit -n localhost | grep -E '^\((kex|key|enc|mac)\)'
ssh-audit -n localhost | grep -cE '\[(fail|warn)\]'     # expected: 0
```

| Removed | Reason |
|---|---|
| `ecdh-sha2-nistp256/384/521`, `ecdsa-sha2-nistp256` | NIST curves of questioned provenance; ECDSA leaks the key with a weak RNG |
| `hmac-sha1`, `hmac-sha1-etm` | Broken SHA-1 |
| `umac-64*` | 64-bit tag too short |
| Non-`etm` MACs | Encrypt-and-MAC mode is weaker than Encrypt-then-MAC |
| `aes*-ctr` | Not weak, but AEAD ciphers (GCM, ChaCha20-Poly1305) are preferred |

`mlkem768x25519-sha256` is listed first: it is OpenSSH 10's default hybrid **post-quantum** key exchange and protects recorded traffic against future quantum decryption.

Evidence: `11a_crypto_config.png`, `12_audit_after.png`

### 5.9 Source restriction

```bash
echo "AllowUsers <admin_user>@192.168.56.1 sec_user@192.168.56.1" | sudo tee -a /etc/ssh/sshd_config.d/00-security.conf
sudo sshd -t
sudo systemctl restart ssh
```

> The admin account must be in the list, otherwise the administrator is locked out.

Evidence: `13_ip_blocked.png`, `14_final_config.png`. Snapshot: `final`.

### 5.10 Final configuration

`/etc/ssh/sshd_config.d/00-security.conf`

```text
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
KbdInteractiveAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
AllowUsers <admin_user>@192.168.56.1 sec_user@192.168.56.1
```

`/etc/ssh/sshd_config.d/01-crypto.conf` – see section 5.8.

## 6. Security Controls Summary

| Control | Implementation | Verified by |
|---|---|---|
| Key-based auth | Ed25519 key, `PubkeyAuthentication yes` | TC-02 |
| No password login | `PasswordAuthentication no`, `common-auth` disabled in PAM | TC-03 |
| No root login | `PermitRootLogin no` | TC-04 |
| MFA | `pam_google_authenticator` + `AuthenticationMethods publickey,keyboard-interactive` | TC-05 |
| Lockout | `pam_faillock`: 3 failures → 120 s lock | TC-06, TC-07, TC-08 |
| Strong crypto | `01-crypto.conf` based on ssh-audit | TC-09 |
| Source restriction | `AllowUsers user@192.168.56.1` | TC-10, TC-11 |

## 7. Testing & Results

Eleven repeatable tests were run with `sec_user`; full steps, expected and actual results are in **[Test_Checklist.md](Test_Checklist.md)**. All tests passed.

| Measure | Before | After |
|---|---|---|
| Password-only login | Allowed | Denied |
| Root login policy | `prohibit-password` | `no` |
| Factors required | 1 (`any`) | 2 (key + TOTP) |
| Wrong-code attempts before lockout | 6 per connection, unlimited connections | 3, then 120 s lock |
| ssh-audit `[fail]` findings | 6 | 0 |
| ssh-audit `[warn]` findings | 8 | 0 |
| Allowed source hosts | Any | `192.168.56.1` only |

## 8. Troubleshooting

| # | Problem | Cause | Fix |
|---|---|---|---|
| T1 | `apt update` failed with *Connection refused* | The installer selected the Saudi mirror `sa.archive.ubuntu.com`, which stopped accepting connections | Switched to `archive.ubuntu.com` with `sed` |
| T2 | Very slow downloads (≈3.7 kB/s) and *Unable to locate package ssh-audit* | IPv6 connections from the VM timed out before falling back to IPv4, so the main package index failed to download | Forced IPv4 (`99force-ipv4`); speed rose to ≈3.3 MB/s and all indexes loaded |
| T3 | Correct TOTP codes rejected (recurred after every saved-state resume) | Restoring a saved VM state left the server clock 15–40 minutes behind; TOTP depends on time. Repeated rejections also triggered the lockout | Ubuntu 26.04 uses **chrony** (not `systemd-timesyncd`). From the VM console: `sudo systemctl restart chrony`, wait a few seconds, `sudo chronyc makestep`, check with `date -u`, then `sudo faillock --user <user> --reset` if the account was locked |
| T4 | Correct code counted as a failure | With a plain `required` flag, PAM continued to the `authfail` line even after a valid code | Jump logic `[success=1 default=ignore]` skips the failure line on success |
| T5 | `ssh-audit … \| grep '^(kex)'` returned nothing | Colour escape codes at the start of each line broke the `^` anchor | Use `ssh-audit -n` (no colours) |

Screenshots are in `Evidence/Troubleshooting/`.

## 9. Limitations

- **No key passphrase:** the private key was created without a passphrase for lab convenience; a stolen laptop would yield the first factor.
- **Phone loss:** losing the phone loses the second factor; recovery relies on the scratch codes or console access.
- **Lockout as DoS:** an attacker can deliberately lock a valid account; this is why the lock is temporary (120 s) rather than permanent.
- **Lockout scope:** `pam_faillock` counts TOTP failures only; key verification happens in `sshd` before PAM.
- **Counter persistence:** failure records live in `/var/run/faillock` and are cleared on reboot.
- **Test limits:** the root (TC-04) and source-restriction (TC-10) tests would also fail for lack of a key, so log/config evidence (`sshd -T`, `journalctl`) is used to prove the actual cause.
- **Scores are not proof:** a clean ssh-audit report covers algorithms only, not accounts, keys or network exposure.
- **Compatibility:** very old SSH clients that lack the selected algorithms can no longer connect.
- **IP-based restriction** assumes the trusted client's address is not spoofed or shared; a jump host was not used.

## 10. Cleanup & Recovery

**Unlock an account**

```bash
sudo faillock --user sec_user            # view failures
sudo faillock --user sec_user --reset    # unlock
```

**Undo the hardening**

```bash
sudo rm /etc/ssh/sshd_config.d/00-security.conf /etc/ssh/sshd_config.d/01-crypto.conf
sudo cp /etc/pam.d/sshd.bak /etc/pam.d/sshd       # original PAM file
sudo sshd -t && sudo systemctl restart ssh
```

(`/etc/pam.d/sshd.bak2` holds the MFA-only version, before lockout was added.)

**Lab recovery:** if SSH becomes unreachable, log in through the VirtualBox console with the admin account, or restore a snapshot:

| Snapshot | State |
|---|---|
| `clean-install` | Fresh Ubuntu, no SSH |
| `baseline` | OpenSSH installed, default configuration |
| `keys-done` | Key-based login working |
| `passwords-blocked` | Password and root login disabled |
| `mfa-done` | Key + TOTP |
| `faillock-done` | Lockout added |
| `final` | All controls applied |

Evidence: `16_snapshots.png`

## 11. Reproducibility

To verify reproducibility, the team rebuilt the full setup on a second, clean VM by following this README step by step. This verification pass also added the baseline evidence, restored the post-quantum `mlkem768x25519-sha256` key exchange, added `sshd -t` checks before every restart, and extended the lockout test to show that a correct code is rejected while the account is locked.

## 12. Conclusion

Combining Ed25519 keys, a TOTP second factor, `pam_faillock`, a reduced algorithm set and source-IP restriction turned a default SSH service that accepted single-factor password logins from anywhere into one that requires two factors from a single trusted host, resists code brute-forcing, and offers no weak algorithms. Each control was verified with a before/after test, and the remaining limitations are documented above.
