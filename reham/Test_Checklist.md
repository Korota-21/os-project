# Test Checklist – Project 8: SSH and Authentication Hardening with MFA

**Team:** Marwa, Abeer, Reham
**Server:** Ubuntu Server 26.04.1 LTS, `192.168.56.101`
**Trusted client:** Windows 11 (PowerShell), `192.168.56.1`
**Test account:** `sec_user` · **Admin account:** `<admin_user>` (shown as `reham` in the screenshots)

All evidence files are in the `Evidence/` folder.

| ID | Purpose | Steps | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|---|---|
| TC-01 | Show the baseline weakness: password-only login is accepted | Before hardening, from Windows: `ssh sec_user@192.168.56.101`, enter the password | Login succeeds with a password only | Logged in with the password only | Pass (weakness confirmed) | `01_config_before.png`, `03_password_login_before.png` |
| TC-02 | Key-based login works | `ssh -o PasswordAuthentication=no sec_user@192.168.56.101` | Login succeeds without any password prompt | Logged in directly with the Ed25519 key | Pass | `04_key_login.png` |
| TC-03 | Password login is disabled | `ssh -o PubkeyAuthentication=no sec_user@192.168.56.101` | `Permission denied (publickey)` with no password prompt | `Permission denied (publickey)`, no password prompt | Pass | `04b_hardening_config.png`, `05_password_blocked.png` |
| TC-04 | Root login is disabled | `ssh root@192.168.56.101`; then on the server `sudo sshd -T \| grep -E '^(permitrootlogin\|passwordauthentication)'` | Connection denied; effective config shows `permitrootlogin no` | `Permission denied (publickey)`; `permitrootlogin no`, `passwordauthentication no` | Pass | `06_root_blocked.png`, `06b_config_after.png` |
| TC-05 | Login requires key **and** TOTP code | `ssh sec_user@192.168.56.101`, enter the current code from the app | Key accepted silently, `Verification code:` prompt, login succeeds | Prompted for `Verification code:` only, then logged in | Pass | `07a_mfa_config.png`, `07b_mfa_success.png` |
| TC-06 | Lockout after 3 wrong codes; a correct code is rejected while locked | (1) `ssh sec_user@…`, enter `000000` three times. (2) Wait ≈40 s (past the 30 s rate-limit window, inside the 120 s lock). (3) Reconnect and enter the **correct** code | (1) `Permission denied (keyboard-interactive)`. (3) Still denied despite the correct code | Both attempts denied; the second used the correct code from the app | Pass | `08a_faillock_config.png`, `08_lockout_test.png` |
| TC-07 | The server records the failures and the lock | On the server: `sudo faillock --user sec_user` and `sudo journalctl --since "10 min ago" \| grep -i locked` | 3 failure records from `192.168.56.1`; log line *account temporarily locked* | 3 records (19:39:54, 19:40:03, 19:40:12 UTC); no 4th record, showing the correct-code attempt was stopped by `preauth`; log shows `account temporarily locked` | Pass | `09_faillock_log.png` |
| TC-08 | Administrator can unlock the account and access returns | `sudo faillock --user sec_user --reset`, check the table, then log in from Windows with a fresh code | Failure table empty; login succeeds | Table empty; logged in with key + code | Pass | `10a_faillock_reset.png`, `10b_unlocked_login.png` |
| TC-09 | Only strong algorithms are offered | `ssh-audit -n localhost \| grep -E '^\((kex\|key\|enc\|mac)\)'` and `ssh-audit -n localhost \| grep -cE '\[(fail\|warn)\]'` | Only `[info]` entries; count = `0`; `mlkem768x25519-sha256` listed first | Count `0` (baseline: 6 fail, 8 warn); `mlkem768x25519-sha256` first | Pass | `02_audit_before.png`, `11a_crypto_config.png`, `12_audit_after.png` |
| TC-10 | Logins from an untrusted source are denied | On the server (source `127.0.0.1`): `ssh sec_user@localhost`; then `sudo journalctl -u ssh --since "2 min ago" \| grep -i "not allowed"` | Connection denied; log shows *not listed in AllowUsers* | Denied; log: `User sec_user from 127.0.0.1 not allowed because not listed in AllowUsers` | Pass | `13_ip_blocked.png`, `14_final_config.png` |
| TC-11 | The trusted client still works after all controls | From Windows: `ssh sec_user@192.168.56.101` with a current code | Login succeeds | Logged in with key + code | Pass | `15_final_login_check.png` |

## Notes

- **Lockout policy:** 3 failed attempts → 120-second lock (`deny=3 unlock_time=120`). The Google Authenticator rate limit (3 attempts / 30 s) is separate; TC-06 waits ≈40 s so that only `pam_faillock` can explain the rejection.
- **TC-04 and TC-10 limits:** `root` and connections from `localhost` have no installed key, so they would be denied anyway. The effective configuration (`sshd -T`) and the `journalctl` log are therefore used to prove the real cause.
- **Unlock after testing:** `sudo faillock --user sec_user --reset`
- **Not captured on purpose:** QR codes, secret keys and emergency scratch codes, because they reveal the TOTP shared secret.
- **Troubleshooting evidence:** `Evidence/Troubleshooting/` (T1 mirror, T2 IPv4, T3 clock).
