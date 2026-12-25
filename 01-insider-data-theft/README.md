# Investigation 1: Insider Data Theft

An expert witness report from a simulated case: a company laptop went missing and was later found damaged in a bin. I worked out what happened on the laptop before it disappeared, using the disk image, the user's mailbox, the office gate log and a network packet capture.

**Full report:** [Forensic_Report_Insider_Data_Theft.pdf](Forensic_Report_Insider_Data_Theft.pdf) (63 pages)

Completed for COMP6445 Digital Forensics, Master of IT (Cybersecurity Engineering), UNSW, 2026. All people and companies in the case are fictional.

## The questions

1. Who used the laptop?
2. Was the laptop used abnormally, and was anything hidden?
3. Which internal or external parties should be looked at for the laptop being discarded?
4. Are the leaked files real company documents?
5. What further enquiries should be made?

## What I found

- **Abnormal use.** About 11.7 GB (9 archives) was downloaded from the company's Google Drive in under an hour, after searches for "satellite" and "b13". About 103,650 files were then unpacked while the laptop's owner was out at lunch.
- **A second identity.** Recovered memory (pagefile.sys) showed a second employee's Google account was signed in on the laptop. A USB stick labelled "MIKE'S USB" was connected for the first time seconds after the unpacking finished.
- **Two emails to an outside address.** I used the TLS key log file found on the laptop to decrypt the Gmail traffic in the packet capture. It showed two near-identical emails sent from two company accounts to the same outside Gmail address, saying the data was "copying". The first email was moved to the Bin 27.8 seconds after it was sent.
- **The data did not leave over the internet.** Conversation and endpoint analysis showed the laptop received about 12.2 GB but sent only about 90 MB, almost all of it acknowledgements to Google servers. This points to the USB stick as the likely route.
- **Concealment.** About 100,000 files were deleted in a five-minute burst, and archives were moved to the Recycle Bin and partly emptied. Most of the data was still recoverable.
- **The client's account didn't match the evidence.** The client said the laptop was missing when its owner came back from lunch. The disk and gate log show it was still in use for 80 minutes after she returned.

## Evidence examined

| Item | Description |
|---|---|
| Disk image | 60 GiB, Windows 7 SP1, NTFS |
| Mailbox export | 66 messages (.mbox) |
| Network capture | About 12.7 GB .pcap, roughly 6 hours |
| Gate log | 40 badge entries (.jsonl) |
| Photos and staff profiles | Supporting material |

I verified every item with SHA-256 against the supplied checksums before analysis.

## Tools and techniques

| Tool | Used for |
|---|---|
| Autopsy 4.23.1 | Disk image analysis: web history, downloads, cache, email, USB devices, Recycle Bin, Shell Bags, keyword search, timeline |
| Registry Explorer | SAM, SOFTWARE, SYSTEM and NTUSER.DAT: accounts, auto-logon, USB history |
| Wireshark 4.6.9 | Conversations, endpoints, TLS Client Hello filtering, TLS decryption with a key log file |
| Kali Linux (strings, grep) | Carving Google Drive records out of pagefile.sys |
| Excel | Timeline grouping of exported browser history |
| PowerShell | SHA-256 evidence hashing |

## Skills demonstrated

Disk and memory forensics · Windows registry analysis · network traffic analysis and TLS decryption · timeline reconstruction across several sources · USB device forensics · deleted data recovery · writing an expert witness report for non-technical readers
