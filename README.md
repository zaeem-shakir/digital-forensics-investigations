# Digital Forensics Investigations

Two expert witness style investigations I completed for COMP6445 Digital Forensics in my Master of IT (Cybersecurity Engineering) at UNSW in 2026. Each folder holds the full report and a summary of the case, what I found and the tools I used.

All people and companies in these cases are fictional.

| # | Investigation | What it covers | Report |
|---|---|---|---|
| 1 | [Insider Data Theft](01-insider-data-theft/) | A missing company laptop. 11.7 GB copied from Google Drive, a USB stick, two emails to an outside address decrypted from a packet capture, and a mass deletion | [PDF, 63 pages](01-insider-data-theft/Forensic_Report_Insider_Data_Theft.pdf) |
| 2 | [M57-Patents Insider Case](02-m57-patents/) | Four company computers. A hidden keylogger and VNC backdoor on the CEO's PC, a forged receipt, trade secrets sold using steganography, and extortion | [PDF, 39 pages](02-m57-patents/Forensic_Report_M57_Patents.pdf) |

## Tools used across both cases

Autopsy · Registry Explorer · Wireshark (including TLS decryption with a key log file) · Kali Linux (strings, grep) · hex viewing · steganography tools · PowerShell and MD5/SHA-256 hashing · Excel for timelines

## What these show

- Disk, memory (pagefile.sys) and Windows registry analysis
- Network traffic analysis, and proving whether data left over the internet
- Timeline reconstruction across browser, registry, file system, email and gate log records
- USB device forensics, deleted data recovery and anti-forensics detection (CCleaner, Recycle Bin purging)
- Keeping facts separate from inferences, and writing findings non-technical readers can act on
