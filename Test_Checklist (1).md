# Test Checklist – Project 8: SSH and Authentication Hardening with MFA

**Author:** marwa
**Server:** `192.168.56.101` | **Test account:** `sec_user` | **Trusted client:** Windows, `192.168.56.1`

| Test ID | Objective | Test Steps | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|---|---|
| SEC-01 | Cryptographic hardening | Run `ssh-audit --no-colors localhost` before and after configuration. | Weak algorithms removed; no `[fail]` or `[warn]` findings. | Baseline had 6 `[fail]` and 7 `[warn]` entries; final report has none. | ✅ Pass | `ssh_baseline_report.txt`, `ssh_final_report.txt` |
| SEC-02 | Root login disabled | `ssh root@<IP>` | Rejected with `Permission denied (publickey)`. | – | ⬜ Pending evidence | `01_Root_Denied.png` |
| SEC-03 | Password login disabled | `ssh -o PubkeyAuthentication=no sec_user@<IP>` | Rejected; no password accepted. | – | ⬜ Pending | `02_Password_Denied.png` |
| SEC-04 | Key-based auth + MFA | `ssh sec_user@<IP>` from the trusted Windows machine. | Key accepted silently, verification code requested, login succeeds. | Verification code prompt appeared and the Ubuntu 26.04.1 welcome banner was shown. | ✅ Pass | `03_MFA_Success.png` |
| SEC-05 | Account lockout (faillock) | Enter an incorrect TOTP code 3 consecutive times; run `sudo faillock --user sec_user`. | Connection refused and failures recorded in faillock. | Three invalid codes ended with `Permission denied (keyboard-interactive)`; faillock listed 3 entries from `192.168.56.1`. | ✅ Pass | `04_Failed_Login.png`, `05_Faillock_Block.png` |
| SEC-06 | Source restriction | `ssh sec_user@localhost` (untrusted source `127.0.0.1`). | Denied; log shows user not in `AllowUsers`. | `Permission denied (publickey)`; auth.log: "User sec_user from 127.0.0.1 not allowed because not listed in AllowUsers". | ✅ Pass | `06_Source_Restriction_Log.png` |
| SEC-07 | Recovery account blocked over SSH | `ssh backup_admin@<IP>` | Denied; log shows not listed in `AllowUsers`. | – | ⬜ Pending | `07_Backup_Admin_SSH_Denied.png` |
| SEC-08 | Recovery account works from console | Log in as `backup_admin` in the VirtualBox console; run `sudo -l`. | Login succeeds without key or TOTP; sudo works. | – | ⬜ Pending | `08_Backup_Admin_Console.png` |
| SEC-09 | VM snapshot | VirtualBox Manager → Snapshots tab; take `P8_Hardened_Final`. | Snapshot listed for the VM. | – | ⬜ Pending | `09_VM_Snapshot.png` |

## Notes

- Lockout policy: `deny=3 unlock_time=120` (3 failures, locked for 120 seconds).
- Unlock after testing: `sudo faillock --user sec_user --reset`
- Never include the TOTP secret, QR code or scratch codes in the Evidence folder.
