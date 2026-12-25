# Investigation 2: M57-Patents Insider Case

An investigation of four company computers after police told the CEO of a small patent research firm that one of its computers had been involved in a crime. I examined forensic images of all four machines to find out who did what.

**Full report:** [Forensic_Report_M57_Patents.pdf](Forensic_Report_M57_Patents.pdf) (39 pages)

Completed for COMP6445 Digital Forensics, Master of IT (Cybersecurity Engineering), UNSW, 2026, using the M57-Patents scenario dataset. All people and companies in the case are fictional.

## The questions

1. Where is the office, and what are its business hours?
2. Is there evidence of fraud or malicious activity?
3. Was any computer hacked or infected by a virus?
4. Are any employees guilty of a crime?

## What I found

- **Spying on the CEO.** The company's IT administrator secretly installed a keylogger on the CEO's computer while "fixing a slow computer". He set alerts for words such as "police" and "stealing", and kept the captured logs and screenshots on his own USB drive.
- **Hidden remote access.** He then created his own user account on the CEO's machine, removed the keylogger and installed RealVNC in service mode to watch and control the CEO's screen. On the morning the computers were collected, he ran CCleaner to wipe his VNC connection history. I proved this from Prefetch and registry timestamps.
- **Receipt fraud and equipment sales.** He edited a hard drive receipt in Paint to overcharge the company. I recovered the original receipt and found both versions in his Paint recent-files list. He was also selling company equipment on Craigslist.
- **Trade secret theft and extortion.** A researcher sold a client's confidential research to a competitor for $50,000. He hid the data in images using steganography. He also demanded $100,000 from another party, using an encrypted archive whose password was hidden in a later image's raw bytes.
- **No outside attack.** None of the four computers showed signs of external hacking or common malware. The two AVG detections were most likely leftover keylogger files.

## Evidence examined

Four EnCase (E01) disk images, one each for the CEO, the IT administrator and two researchers. I verified each image's MD5 hash before analysis.

## Tools and techniques

| Tool | Used for |
|---|---|
| Autopsy 4.23.1 | Email (Outlook Express) and attachments, browser history, deleted file recovery, USB history, keyword search |
| Registry Explorer | NTUSER.DAT and SAM: recent files, UserAssist, user accounts, installed software, VNC settings |
| Hex viewing | Finding a password hidden in an image's raw data |
| Steganography tools | Extracting files hidden in JPEG attachments |

I also examined Prefetch files, AVG 9 and Microsoft MSRT antivirus logs, and keylogger HTML logs, and reconciled time zones across PST and AEDT.

## Skills demonstrated

Multi-host investigation · insider threat analysis · Windows registry and Prefetch analysis · anti-forensics detection (CCleaner) · email and attachment analysis · steganography · timeline building · expert witness reporting
