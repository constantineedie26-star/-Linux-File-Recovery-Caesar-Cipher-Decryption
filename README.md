# 🔐 Linux File Recovery & Caesar Cipher Decryption | Google Cybersecurity Professional Certificate

> **Google Cybersecurity Professional Certificate – Linux & Bash Shell Lab**
>
> This hands-on lab demonstrates how Linux command-line tools can be used to investigate encrypted files, locate hidden artifacts, decode a Caesar cipher, and recover encrypted data using OpenSSL.
>
> The lab simulates a real-world cybersecurity incident where an analyst must investigate a compromised system and recover encrypted information through systematic analysis.

---

# 📖 Project Overview

In this lab, I assumed the role of a **Cybersecurity Analyst** responding to a ransomware-like scenario.

An encrypted file had been discovered on a Linux system along with a note instructing the analyst to locate a hidden clue before attempting recovery.

Using Linux command-line utilities, I successfully:

- Inspected files within the working directory
- Read the attacker's ransom note
- Navigated the Linux filesystem
- Discovered hidden files
- Decoded a Caesar Cipher
- Retrieved the decryption command
- Decrypted the encrypted file using OpenSSL
- Verified successful file recovery

This exercise strengthened practical skills in Linux navigation, file analysis, cryptography fundamentals, and incident response.

---

# 🎯 Learning Objectives

After completing this lab I can confidently:

- Navigate Linux directories using Bash
- Read file contents from the command line
- Identify hidden files
- Investigate suspicious directories
- Decode Caesar Cipher encrypted text
- Use Linux pipelines
- Translate encrypted text using `tr`
- Recover encrypted files using OpenSSL
- Verify successful file decryption
- Apply command-line investigation techniques used by SOC Analysts

---

# 🛠 Technologies Used

- Linux
- Bash Shell
- Google Cloud Skills Boost (Qwiklabs)
- OpenSSL
- Caesar Cipher
- Linux Terminal
- Command Line Interface (CLI)

---

# 📂 Project Scenario

The analyst receives an encrypted file together with a ransom message.

The note instructs the analyst to search for a hidden file inside a directory called **caesar**.

Inside that hidden file is a Caesar Cipher containing the command required to decrypt the encrypted file.

The objective is to investigate the system, decode the cipher, recover the decryption key, and restore the encrypted file.

---

# 🔎 Step 1 — Inspect the Working Directory

Display the current directory.

```bash
pwd
```

Output

```text
/home/analyst
```

List available files.

```bash
ls
```

Output

```text
Q1.encrypted
README.txt
caesar
```

---

# 📄 Step 2 — Read the Ransom Note

Display the contents of the README file.

```bash
cat README.txt
```

The message informs the analyst that:

- Data has been encrypted
- A hidden file contains the recovery instructions
- The hidden file is inside the **caesar** directory

---

# 📁 Step 3 — Navigate to the Suspicious Directory

Move into the directory.

```bash
cd caesar
```

Reveal hidden files.

```bash
ls -a
```

Output

```text
.
..
.leftShift3
```

The hidden file **.leftShift3** is discovered.

---

# 🔐 Step 4 — Read the Hidden File

View the encrypted contents.

```bash
cat .leftShift3
```

The file contains text encrypted using a **Caesar Cipher**.

---

# 🔄 Step 5 — Decode the Caesar Cipher

Use the Linux **tr** command to shift every character three places back.

```bash
cat .leftShift3 | tr "d-za-cD-ZA-C" "a-zA-Z"
```

Decoded output

```text
In order to recover your files you will need to enter the following command:

openssl aes-256-cbc -pbkdf2 -a -d -in Q1.encrypted -out Q1.recovered -k ettubrute
```

The hidden message reveals the exact command needed to decrypt the encrypted file.

---

# 🔓 Step 6 — Recover the Encrypted File

Return to the home directory.

```bash
cd ~
```

Run the OpenSSL decryption command.

```bash
openssl aes-256-cbc -pbkdf2 -a -d \
-in Q1.encrypted \
-out Q1.recovered \
-k ettubrute
```

The encrypted file is successfully recovered.

---

# ✅ Step 7 — Verify Recovery

Confirm the recovered file exists.

```bash
ls
```

Output

```text
Q1.encrypted
Q1.recovered
README.txt
caesar
```

Read the recovered file.

```bash
cat Q1.recovered
```

Successful output confirms that the file has been decrypted.

---

# 📚 Linux Commands Practiced

| Command | Purpose |
|---------|----------|
| `pwd` | Display current directory |
| `ls` | List directory contents |
| `ls -a` | Display hidden files |
| `cd` | Change directory |
| `cat` | Read file contents |
| `tr` | Translate characters (Caesar Cipher decoding) |
| `openssl` | Decrypt encrypted files |

---

# 🔐 Cybersecurity Skills Demonstrated

- Linux System Navigation
- Digital Forensics
- Incident Response
- File Investigation
- Hidden File Discovery
- Command Line Operations
- Cryptography Basics
- Caesar Cipher Analysis
- Encryption & Decryption
- OpenSSL
- Bash Shell
- Security Investigation Workflow

---

# 📸 Lab Walkthrough

## 🖼 Screenshot 1 — Initial Investigation

> Kindly check the lab image here:https://imgur.com/a/01CI6Ss

---

## 🖼 Screenshot 2 — Discovering the Hidden File & Decoding the Cipher

> Kindly check the lab image here:https://imgur.com/a/sJiiZTz

---

## 🖼 Screenshot 3 — Successful File Decryption

> Kindly check the lab image here:https://imgur.com/a/M3yYiNx

---

# 💡 Key Takeaways

This exercise demonstrates how Linux command-line tools are used during cybersecurity investigations to:

- Analyze suspicious systems
- Identify hidden artifacts
- Decode encrypted messages
- Recover encrypted evidence
- Investigate ransomware scenarios
- Perform secure file recovery using OpenSSL

These are foundational skills expected from Security Analysts, SOC Analysts, Incident Responders, and Digital Forensics professionals.

---

# 🚀 What I Learned

Through this project I strengthened my understanding of:

- Linux File System Navigation
- Bash Shell Operations
- Hidden File Investigation
- Caesar Cipher Decryption
- Character Translation
- OpenSSL Encryption & Decryption
- Incident Response Workflow
- Cybersecurity Investigation Methodology

---

# 📜 Certificate Program

**Google Cybersecurity Professional Certificate**

Course Module:

**Linux & SQL for Cybersecurity**

Platform:

**Google Cloud Skills Boost (Qwiklabs)**

---

# 👨‍💻 Author

**Constantine Edie**

Aspiring SOC Analyst | Cybersecurity Analyst | Linux Enthusiast

Currently building a cybersecurity portfolio by completing hands-on labs covering:

- Linux
- SQL
- Bash
- Networking
- SIEM
- Digital Forensics
- Threat Detection
- Incident Response
- Python
- Cloud Security

---

⭐ If you found this project interesting, feel free to star the repository and follow my cybersecurity learning journey.
