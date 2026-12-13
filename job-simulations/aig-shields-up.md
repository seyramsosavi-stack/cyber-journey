# AIG – Shields Up: Cybersecurity Job Simulation (Forage)

**Role:** Information Security Analyst
**Level:** Introductory · **Completed:** December 2026

## About the company
AIG (American International Group) is a global insurance company, founded in 1919. It sells general and life insurance, including **cyber insurance**, cover against data breaches and cyber risk. Because it holds large volumes of sensitive customer and financial data, and because it has to price cyber risk for its clients, AIG runs serious internal security teams. The simulation puts you in one of them.

## The tasks

### Task – Respond to a Log4j zero-day vulnerability
Research the Apache Log4j (Log4Shell) vulnerability using the CISA advisories, analyse an infrastructure list to find which team's systems are affected, and send that team a security advisory email.

What I did:
- Researched **Log4Shell, CVE-2021-44228, CVSS 10.0**, a remote code execution flaw actively exploited in the wild.
- Mapped the vulnerability to the asset inventory. Only the **Product Development Staging Environment** runs Log4j, so only that team was affected. HR and others run Apache httpd, which is a web server, not Log4j, the classic name-matching trap I made sure to avoid.
- Wrote a clean advisory email to the Product Development lead: what the flaw is, the risk to their system, and the required actions (update to 2.17.1+, or disable JNDI lookups / remove the JndiLookup class as an interim fix, then confirm).

### Task – Bruteforce a ransomware-encrypted file
Write a Python script to recover the decryption key of a password-protected file, without paying the ransom, using a subset of the RockYou wordlist.

What I did:
- Wrote a dictionary-attack script that tries each password in the wordlist against the encrypted ZIP and stops when extraction succeeds.
- Recovered the password (a weak, all-caps dictionary word) and decrypted the file in under a second.

```python
from zipfile import ZipFile

def attempt_extract(zf_handle, password):
    try:
        zf_handle.extractall(pwd=password)
        return True
    except RuntimeError:          # wrong password raises RuntimeError
        return False

def main():
    print("[+] Beginning bruteforce ")
    with ZipFile('enc.zip') as zf:
        with open('rockyou.txt', 'rb') as f:
            for line in f:
                password = line.strip()
                if attempt_extract(zf, password):
                    print(f"[+] Password found: {password.decode()}")
                    return
    print("[+] Password not found in list")

if __name__ == "__main__":
    main()
```

## Skills used
- Reading an authoritative advisory (CISA/NVD) and extracting CVE, severity, fixed version and mitigations
- Mapping a vulnerability to an asset inventory by the real vulnerable component, not the vendor name
- Stakeholder communication: a clear, non-alarming advisory email that can't be mistaken for phishing
- Python: dictionary attack with try/except decryption testing

## What I learned
- A vulnerability only matters where a vulnerable component actually runs. Analysing the inventory is the whole job; matching on a vendor name ("Apache") would have warned the wrong team.
- Why Log4Shell is so dangerous: Log4j treats `${jndi:ldap://...}` inside a logged string as an instruction, so it fetches and runs attacker code just from logging text.
- A weak, guessable password is no protection. A short script beat it with a public wordlist and no ransom paid, which is the argument for long passphrases and for strong, salted password hashing (bcrypt/Argon2).
- The difference between a proactive advisory (patch before you're hit) and an active-incident notice (contain and preserve evidence first, then patch).

## Note on tooling
The brute-force script started from the simulation's provided template and I completed the logic. Deliverables were drafted with AI assistance and refined by me; the security reasoning is my own.
