
<h1 align="center">🔐 Password Cracking with Networkwalks Tools</h1>
<h3 align="center">Cybersecurity & Ethical Hacking Internship — Networkwalks Academy</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Hash%20Calculator-red" />
  <img src="https://img.shields.io/badge/Tool-Password%20Cracker-orange" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-informational" />
  <img src="https://img.shields.io/badge/Week-3-success" />
</p>

---

## 📌 Project Overview
This lab is Week 3, Project Module 2 of the Networkwalks Cybersecurity & Ethical Hacking internship. The task was to recover the password of a locked PDF file (`My Locked PDF1.pdf`) using Networkwalks' free browser-based **Hash Calculator** and **Password Cracker** tools — no installation required.

## 🎯 Objectives
- Extract a `$pdf$` hash from a password-protected PDF using an in-browser tool
- Run a dictionary attack against that hash using a wordlist
- Recover the plaintext password and verify it opens the file
- Compare browser-based cracking against CLI tools like John the Ripper

## 💡 Purpose of the Lab
This lab mirrors the logic of John the Ripper (Module 1) but entirely inside the browser — hashing every word in a wordlist and comparing it to the file's password hash. It reinforces that password cracking is really just systematic guessing, and that wordlist quality/size directly affects success and speed.

## 🖥️ Lab Configuration

| Component        | Details                          |
|-------------------|-----------------------------------|
| Host OS           | Windows 10 (8 GB RAM)             |
| Hypervisor        | Oracle VirtualBox 7.2.20          |
| VM                | Kali Linux 2026.3                 |
| Browser           | Firefox (inside Kali VM)          |
| Target file       | My Locked PDF1.pdf                |

> Note: the task manual allows this lab on either Windows or Kali Linux since both tools run entirely in the browser. Completed inside Kali's Firefox.

## 🛠️ Setup Procedure

**Step 1 — Extract the hash**
Opened [Hash Calculator](https://networkwalks.com/hash-calculator/) → PDF tab → uploaded `My Locked PDF1.pdf` → hash generated locally in-browser (starts with `$pdf$...`).
📸 *Screenshot: hash extracted* → `module2-step2-hash-extracted.png`

**Step 2 — Attempt crack with built-in wordlist**
Pasted the hash into [Password Cracker](https://networkwalks.com/password-cracker/), ran the built-in 100-password list first.
Result: **no match** — the file's password wasn't in the default list.

**Step 3 — Tried a larger wordlist (rockyou.txt)**
```bash
sudo apt install wordlists -y
cd /usr/share/wordlists/
sudo gunzip rockyou.txt
```
Uploaded `rockyou.txt` (~14 million entries) to the Password Cracker — the browser became very slow/unresponsive trying to hash that many entries client-side, so this approach was abandoned in favor of a targeted wordlist.

**Step 4 — Cracked the hash locally with John the Ripper first**
```bash
cd ~/Desktop
pdf2john "My Locked PDF1.pdf" > pdf2.hash
john pdf2.hash
john --show pdf2.hash
```
This revealed the real password directly, much faster than a full dictionary attack in-browser.

**Step 5 — Built a targeted one-word wordlist and re-ran the Networkwalks tool**
```bash
echo "good-luck" > mywordlist.txt
```
Uploaded `mywordlist.txt` via **Upload wordlist (.txt)** → confirmed "Active: mywordlist.txt, 1 words" → clicked **START CRACKING**.
📸 *Screenshot: cracking running* → `module2-step5-cracking-running.png`
📸 *Screenshot: password cracked* → `module2-step6-password-cracked.png`

**Step 6 — Verified by opening the PDF**
```bash
evince "My Locked PDF1.pdf"
```
Entered `good-luck` — file opened successfully.
📸 *Screenshot: PDF unlocked* → `module2-step7-pdf-unlocked.png`

## ✅ Lab Verification

| Test                       | Tool/Command                        | Expected Result                     | Result |
|-----------------------------|---------------------------------------|---------------------------------------|--------|
| Hash extracted correctly    | Hash Calculator (PDF tab)             | Output starts with `$pdf$...`         | ✅ Pass |
| Built-in wordlist attempt   | Password Cracker — built-in list      | May or may not match                  | ❌ No match (password not in default 100) |
| Large wordlist attempt      | Password Cracker — rockyou.txt        | Match found, but may be slow          | ⚠️ Too slow in-browser, abandoned |
| Targeted wordlist attempt   | Password Cracker — mywordlist.txt     | Match found instantly                 | ✅ Pass — `good-luck` |
| PDF opens with password     | PDF viewer                            | File unlocks                          | ✅ Pass |

## 🧩 Problems Encountered & Solutions

| Problem | Solution |
|---|---|
| Built-in 100-word list didn't contain the file's password | Needed a bigger or more targeted wordlist. |
| Dragging `rockyou.txt` onto the browser opened it as a webpage instead of uploading it | Clicked the **"Upload wordlist (.txt)"** button directly (opens the OS file picker) instead of dragging the file onto the page. |
| `rockyou.txt` (14M+ entries) froze/slowed the browser-based cracker | Switched approach: cracked the hash locally first with John the Ripper CLI, then uploaded a tiny one-word wordlist containing just the confirmed password — instant match. |
| File picker defaulted to system folders with nothing visible | Saved the custom wordlist to `~/Desktop` so it appeared directly under the Desktop shortcut in the file picker, avoiding manual path typing. |

## 📚 What I Learned
- Browser-based dictionary attacks follow the exact same logic as CLI tools like John the Ripper, just slower for very large wordlists
- Wordlist size vs. speed is a real trade-off: huge "real-world" lists (rockyou.txt) are thorough but slow; targeted lists are instant but only work if you already have a good guess
- A practical real-world workflow: use a fast local tool (John) to confirm a password, then verify with a second tool for added confidence
- File upload dialogs are OS-native windows, separate from the browser tab — dragging a file onto a page is not the same as uploading it through a file input

## 🔒 Security & Ethical Use
This exercise was performed only on a lab-provided test file for educational purposes. Password-cracking techniques and wordlists like rockyou.txt must only ever be used on systems/files you own or are explicitly authorized to test.

## 🔗 Tools & Resources
- [Networkwalks Hash Calculator](https://networkwalks.com/hash-calculator/)
- [Networkwalks Password Cracker](https://networkwalks.com/password-cracker/)
- [Networkwalks Academy](https://networkwalks.com)

## 👤 Author
**Amna** — BSCS Student | Cybersecurity & Ethical Hacking Intern, Networkwalks Academy

---

**Project Information**
- Program: Cybersecurity & Ethical Hacking — Networkwalks Academy
- Week: 3 | Project: Module 2 — Password Cracking with Networkwalks Tools
- Repository: `NETWORKWALKS-AMNA-<BATCH>-WK3-PM2-PASSWORD-CRACKING-NW-TOOLS`
