<div align="center">

<img src="logo.png" alt="Account Vault Logo" width="120" />

# 🔐 Account Vault — Email & Password Validator
**A lightweight CLI tool that validates user credentials with Regex and persists them to a local text-based account store.**

[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Regex](https://img.shields.io/badge/Validation-Regex-FF6F00)](https://docs.python.org/3/library/re.html)
[![CLI](https://img.shields.io/badge/Interface-CLI-4B5563)](#)

</div>

---

## What is Account Vault?

Account Vault is a small **command-line script** that walks a user through creating an account:

1. Prompts for an **email**, validating its format with a regular expression.
2. Prompts for a **password**, validating that it mixes uppercase, lowercase, and digits.
3. **Appends** the validated credentials to a local text file (`Accounts.txt`) as a simple record store.
4. Reports the **total number of accounts** currently saved, then closes the file.

It's a hands-on exercise in combining `re` (Regular Expressions) with basic file I/O in Python.

---

## How It Works

| Step | Detail |
|---|---|
| 📖 **1. Read existing records** | Opens `Accounts.txt` and counts existing `Email` entries to determine the next account index |
| ✉️ **2. Validate email** | Loops until the input matches the email pattern (`user@domain.com`) |
| 📝 **3. Append email** | Writes the new record's index and email to the file in append mode |
| 🔑 **4. Validate password** | Loops until the input contains uppercase letters, lowercase letters, and digits |
| 💾 **5. Append password** | Completes the record by writing the password on the same line |
| 🔢 **6. Count & close** | Re-reads the file, prints the total account count, and closes the file handle |

---

## Validation Rules

| Field | Pattern | Meaning |
|---|---|---|
| **Email** | `[A-z0-9]{6,}@[A-z]+\.com` | At least 6 alphanumeric characters, an `@`, letters, then `.com` |
| **Password** | `[A-Z]+[a-z]+\d+` | Must contain an uppercase run, a lowercase run, and at least one digit |

> ⚠️ Both patterns are intentionally simple for learning purposes — see [Known Limitations](#known-limitations) below for edge cases they don't cover.

---

## Example Session

```
Enter The Valid Email :eyad123@example.com
Enter The Valid Password :Password123
You Have 3 Accounts In System
File Closed
```

**Resulting line appended to `Accounts.txt`:**

```
3-Email => eyad123@example.com ==> Password => Password123
```

---

## Project Structure

```
.
├── account_vault.py     # Main script (email/password validation + storage)
├── Accounts.txt          # Local record store (created/appended at runtime)
└── README.md
```

---

## Requirements

- **Python 3**
- No external dependencies — uses only the built-in `re` module

---

## Setup & Usage

### 1. Clone the repository

```bash
git clone <this-repo-url>
cd <repo-name>
```

### 2. Run the script

```bash
python account_vault.py
```

### 3. Follow the prompts

Enter a valid email, then a valid password. Your account is appended to `Accounts.txt`, and the script prints the total number of accounts stored.

---

## Known Limitations

- **Plaintext storage** — passwords are stored as-is in a `.txt` file with no hashing or encryption. This project is for regex/file-I/O practice only, **not** for real credential storage.
- **`[A-z]` in the email pattern** — this range also matches a few non-letter characters (like `[`, `\`, `]`) because of how ASCII ranges work; a stricter pattern would use `[A-Za-z]`.
- **Unused line-count check** — the script reads the file again to count `"Password"` lines right after a full `read()`, so the file pointer is already at the end and the count is always `0`. It doesn't affect the final output but is a leftover from an earlier version of the logic.
- **No duplicate-email check** — the same email can be added more than once.

---

## Key Takeaways

- Practical use of `re.search` with custom patterns to validate structured user input.
- File handling in Python across **read**, **append**, and **re-read** modes within a single script.
- A good first step toward a proper account system — the natural next iterations would be **password hashing**, **duplicate detection**, and moving from a flat text file to a structured format (JSON/CSV/DB).

---

## License

This project is for educational purposes, built as a practice exercise in Python file handling and Regex validation.

---

<div align="center">
<sub>Account Vault · built with Python &amp; re</sub>
</div>
