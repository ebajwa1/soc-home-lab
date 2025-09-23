# Lab 5: Password Policy & Cracking

Goal: Show password security awareness without heavy tools by demonstrating password policy enforcement and hashing examples.

## Architecture
- Hypervisor: VirtualBox
- Windows 11 (Host-Only IP: 192.168.56.101/24)
- Ubuntu (Host-Only IP: 192.168.56.102/24)

## Steps I Performed
1. On Ubuntu:
   - Created test users ('weakuser', 'stronguser').
   - Verified password strength enforcement using 'libpam-pwquality'.
   - Attempted to set a weak password ('weakpass') → rejected with *“BAD PASSWORD”*.
   - Set a strong password ('S3cure!Passw0rd2025') → accepted successfully.
   - Generated example SHA-512 password hashes with 'openssl passwd -6' for weak and strong examples.
2. On Windows:
   - Created local test users with 'net user'.
   - Checked password policy enforcement (complexity and minimum length).
   - Attempted to set a weak password ('weakpass') → rejected by policy.
3. Collected screenshots of failed and successful password changes, the generated hashes, and policy enforcement.

## Key Findings
- Weak passwords (short, dictionary-based, or predictable) were rejected by both Ubuntu and Windows once policy was enforced.
- Strong passwords (≥12 characters, mix of symbols/numbers/letters) met policy and were accepted.
- Example SHA-512 hashes showed how passwords are stored as hashes, but also highlighted that fast hashes alone are not secure.  
  In practice, slow key-derivation functions (bcrypt, scrypt, Argon2) with unique salts should be used.

## Screenshots
- Ubuntu weak password rejected  
  [Ubuntu weak password rejected](./Screenshots/lab05_ubuntu_weak_password_reject.png)

- Ubuntu strong password accepted  
  [Ubuntu strong password accepted](./Screenshots/lab05_ubuntu_strong_password_success.png)

- OpenSSL example hashes (weak vs strong)  
  [OpenSSL example hashes](./Screenshots/lab05_hashes_txt.png)

- Windows weak password rejected  
  [Windows weak password rejected](./Screenshots/lab05_windows_weak_rejected.png)

## Artifacts
- [hashes.txt](./Artifacts/hashes.txt)
 (contains weak vs strong SHA-512 hashes generated with OpenSSL)
