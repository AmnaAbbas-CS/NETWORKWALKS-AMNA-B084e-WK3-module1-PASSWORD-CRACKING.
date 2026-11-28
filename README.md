<h1 align="center">🔐 Password Cracking with John the Ripper (JTR)</h1>
<h3 align="center">Cybersecurity & Ethical Hacking Internship — Networkwalks Academy</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-John%20the%20Ripper-red" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-informational" />
  <img src="https://img.shields.io/badge/Topic-Password%20Cracking-blueviolet" />
  <img src="https://img.shields.io/badge/Week-3-success" />
</p>

---

## 📌 Project Overview
This lab is Week 3, Project Module 1 of the Networkwalks Cybersecurity & Ethical Hacking internship. The task was to recover the password of a locked PDF file (`My Locked PDF1.pdf`) using **John the Ripper (JTR)**.

## 🎯 Objectives
- Extract a crackable hash from a password-protected PDF
- Use John the Ripper to perform a dictionary attack against the hash
- Recover the plaintext password and use it to open the file
- Understand why weak passwords are easy to recover

## 💡 Purpose of the Lab
Password-protected documents (PDF, ZIP, Office files) store their password as a **hash**, not as plain text. This lab demonstrates how a weak password's hash can be converted and cracked in seconds, reinforcing why strong, unique passwords matter in real-world security.

## 🖥️ Lab Configuration

| Component        | Details                          |
|-------------------|-----------------------------------|
| Host OS           | Windows 10 (8 GB RAM)             |
| Hypervisor        | Oracle VirtualBox 7.2.20          |
| Attacker VM       | Kali Linux 2026.3                 |
| Network           | NatNetwork (10.0.0.0/24)          |
| Kali IP           | 10.0.0.2/24 (Gateway 10.0.0.1)    |
| Target file       | My Locked PDF1.pdf                |

> Note: the instructor's manual describes this task on a Windows PC using JTR + Johnny GUI. I completed it on my Kali Linux VM instead, since JTR comes pre-installed there — this is explicitly listed as a valid alternative in the task manual.

## 🛠️ Setup Procedure

**Step 1 — Move the target file into Kali**
```bash
cp "/media/sf_Downloads/My Locked PDF1.pdf" ~/Desktop/
cd ~/Desktop
```

![Shared folder check](step2-shared-folder-check.png)

**Step 2 — Extract the hash from the PDF**
```bash
pdf2john "My Locked PDF1.pdf" > pdf.hash
cat pdf.hash
```

![Hash extracted](step4-extract-hash.png)

**Step 3 — Run John the Ripper**
```bash
john pdf.hash
```

![John the Ripper running](step5-john-cracking.png)

**Step 4 — Reveal the cracked password**
```bash
john --show pdf.hash
```

![Password revealed](step6-password-revealed.png)

**Step 5 — Verify by opening the PDF**
```bash
sudo apt install evince -y
evince "My Locked PDF1.pdf"
```
Entered the cracked password when prompted — file opened successfully.

![PDF unlocked](step8-pdf-unlocked.png)

## ✅ Lab Verification

| Test                          | Command                  | Expected Result                          | Result |
|--------------------------------|---------------------------|--------------------------------------------|--------|
| Hash extracted correctly       | `pdf2john file.pdf`       | Output starts with `$pdf$...`              | ✅ Pass |
| Password cracked               | `john pdf.hash`           | John reports 1 password cracked            | ✅ Pass |
| Password matches               | `john --show pdf.hash`    | Prints the plaintext password              | ✅ Pass — `password1` |
| PDF opens with cracked password| Open PDF in viewer         | File unlocks, shows "Congratulations" page | ✅ Pass |

## 🧩 Problems Encountered & Solutions

| Problem | Solution |
|---|---|
| Confused Ubuntu's and Kali's shared folders — thought files should appear in both | VirtualBox shared folders are per-VM; the shared folder was only configured for Kali, pointing at the real Windows Downloads folder. Saved the PDF into the actual host Downloads folder so it appeared under `/media/sf_Downloads` in Kali. |
| `cp` command failed with "missing destination file operand" | Filename had spaces; fixed by wrapping the full path in double quotes. |
| `johnny` package not found via `apt` | Johnny GUI wasn't available in this Kali release's repos. Completed verification using the John CLI (`--show`) plus opening the PDF directly in `evince` instead. |

## 📚 What I Learned
- The difference between **encryption** (reversible, needs a key) and **hashing** (one-way, used to verify passwords)
- How `pdf2john` converts a protected document into a crackable hash format
- How John the Ripper performs dictionary attacks against that hash
- VirtualBox shared folders map to one real folder on the host — they're per-VM, not automatically shared across every VM
- Why short, common passwords (like `password1`) are cracked almost instantly

## 🔒 Security & Ethical Use
This exercise was performed only on a lab-provided test file for educational purposes. Password cracking tools must only be used on systems/files you own or are authorized to test.

## 🔗 Tools & Resources
- [John the Ripper — Openwall](https://www.openwall.com/john/)
- [Johnny GUI](https://openwall.info/wiki/john/johnny)
- [Networkwalks Academy](https://networkwalks.com)

## 👤 Author
**Amna** — BSCS Student | Cybersecurity & Ethical Hacking Intern, Networkwalks Academy

---

**Project Information**
- Program: Cybersecurity & Ethical Hacking — Networkwalks Academy
- Week: 3 | Project: Module 1 — Password Cracking with JTR
- Repository: `NETWORKWALKS-AMNA-<BATCH>-WK3-PM1-PASSWORD-CRACKING-JTR`
