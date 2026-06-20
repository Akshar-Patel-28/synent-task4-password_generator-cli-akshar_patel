# Password Generator (CLI)

**Synent Technologies — Python Development Internship**
**Task 4 | Basic Level**

## Description
Generates strong, customizable passwords using the `random` and `string` modules. Ensures at least one character from each selected type is always included.

## Features
- Choose character types: Uppercase, Lowercase, Numbers, Special Characters
- Set password length (8–64)
- Password strength indicator (Weak / Medium / Strong)
- Loop to generate multiple passwords per session
- No external libraries required

## How to Run
```bash
python password_generator.py
```

## Sample Output
```
=============================================
  Synent Technologies — Password Generator
=============================================

⚙  Configure your password:

Password length (8–64): 16
Include UPPERCASE letters (y/n): y
Include lowercase letters (y/n): y
Include numbers          (y/n): y
Include special chars    (y/n): y

─────────────────────────────────────────────
  🔑  Generated Password:

      b[NUoh3i>yB_:/M5

  Strength : Strong 🟢
  Length   : 16 characters
─────────────────────────────────────────────
```

## Tech Used
- Python 3 standard library (`random`, `string`)


