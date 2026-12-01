# Cybersecurity Training – Day 21

**Date:** 21/07/2026  
**Topic:** Password Generator and Password Strength Checker Using Python

## Objective
To learn how to create a Password Generator and Password Strength Checker using Python. The main objective was to understand password security and the importance of creating strong passwords.

## Tasks Performed

### Task 1 – Creating a Python File
First, we opened the Kali Linux terminal and created a Python file for our project.

**Commands used:**
```bash
mkdir Password_Tool
cd Password_Tool
nano password_tool.py
```

- `mkdir` – Creates a new directory.
- `cd` – Opens the project directory.
- `nano` – Opens a text editor to write Python code.

### Task 2 – Creating a Password Generator
We created a password generator using Python. It generates random passwords containing uppercase letters, lowercase letters, numbers, and special characters.

**Python Code:**
```python
import secrets
import string

def generate_password(length):
    characters = string.ascii_letters + string.digits + string.punctuation

    password = ''.join(
        secrets.choice(characters) for _ in range(length)
    )

    return password

length = int(input("Enter password length: "))

if length < 8:
    print("Password should be at least 8 characters long.")
else:
    password = generate_password(length)
    print("Generated Password:", password)
```

**Important concepts:**
- `secrets` – Generates random values suitable for security-related use.
- `string.ascii_letters` – Contains uppercase and lowercase letters.
- `string.digits` – Contains numbers from 0 to 9.
- `string.punctuation` – Contains special characters.
- `secrets.choice()` – Selects a random character.

### Task 3 – Creating a Password Strength Checker
Next, we created a simple password checker to evaluate password strength.

**Python Code:**
```python
import string

password = input("Enter your password: ")

score = 0

if len(password) >= 8:
    score += 1

if any(c.isupper() for c in password):
    score += 1

if any(c.islower() for c in password):
    score += 1

if any(c.isdigit() for c in password):
    score += 1

if any(c in string.punctuation for c in password):
    score += 1

if score <= 2:
    print("Password Strength: Weak")
elif score <= 4:
    print("Password Strength: Medium")
else:
    print("Password Strength: Strong")
```

**Working:**
- Checks whether the password has at least 8 characters.
- Checks for uppercase and lowercase letters.
- Checks for numbers and special characters.
- Gives a simple strength result based on the checks.

### Task 4 – Running the Python Program

After writing the code, we saved the file and executed it using Python.

**Commands used:**
```bash
python3 password_tool.py
```

To check the Python version:
```bash
python3 --version
```

## What I Learned
1. Learned how to create a password generator using Python.
2. Understood the importance of strong and unique passwords.
3. Learned about Python modules such as `secrets` and `string`.
4. Practised using conditional statements and loops.
5. Learned how to check password length and character combinations.
6. Understood the difference between weak, medium, and strong passwords.
7. Improved my Python programming and cybersecurity skills.

## Conclusion
On Day 21, I learned how to develop a Password Generator and Password Strength Checker using Python. This practical activity helped me understand password security, random password generation, and basic Python programming concepts.
