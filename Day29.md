# Cybersecurity Training – Day 29

**Topic:** Project Development – Password Generator and Password Strength Checker using Python & VS Code  
**Institution / Training Organization:** Sensation Software Pvt. Ltd.  
**Environment:** Kali Linux, Visual Studio Code (VS Code), Python 3  

---

## Objective
To set up a proper development environment by installing **Visual Studio Code (VS Code)** on Kali Linux and building an enhanced, menu-driven **Password Generator and Password Strength Checker** project in Python 3 under the guidance of mentors at **Sensation Software Pvt. Ltd.**

---

## Tasks Performed

### Task 1 – Installing Visual Studio Code (VS Code) on Kali Linux
We updated the Kali Linux package repository, installed the required dependencies, and installed VS Code so we could write, debug, and manage our project files efficiently.

**Commands:**
```bash
sudo apt update
sudo apt install -y wget gpg apt-transport-https
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" | sudo tee /etc/apt/sources.list.d/vscode.list
sudo apt update
sudo apt install -y code
```

**Purpose:**
* `sudo apt update` – Refreshes the local package index in Kali Linux.
* `gpg --dearmor` – Converts Microsoft's signing key into the format required by `apt`.
* `sudo apt install -y code` – Installs Visual Studio Code on the system.

### Task 2 – Setting Up the Project Directory and Opening in VS Code
We created a dedicated project folder for our industrial training project and opened the file directly inside Visual Studio Code from the Kali terminal.

**Commands:**
```bash
mkdir -p ~/Projects/Password_Security_Tool
cd ~/Projects/Password_Security_Tool
touch password_manager_tool.py
code .
```

**Purpose:**
* `mkdir -p` – Creates the project directory path cleanly.
* `touch password_manager_tool.py` – Creates the Python source file for the project.
* `code .` – Launches Visual Studio Code inside the current project folder.

### Task 3 – Editing and Developing the Python Project in VS Code
Inside VS Code, we wrote a complete, modular Python 3 script combining both a cryptographically secure **Password Generator** and a detailed **Password Strength Checker** with actionable feedback.

**Python Code (`password_manager_tool.py`):**
```python
import secrets
import string

def generate_password(length=12):
    if length < 8:
        return None
    alphabet = string.ascii_letters + string.digits + string.punctuation
    while True:
        password = ''.join(secrets.choice(alphabet) for _ in range(length))
        if (any(c.islower() for c in password)
                and any(c.isupper() for c in password)
                and any(c.isdigit() for c in password)
                and any(c in string.punctuation for c in password)):
            return password

def check_password_strength(password):
    score = 0
    feedback = []

    if len(password) >= 12:
        score += 2
    elif len(password) >= 8:
        score += 1
    else:
        feedback.append("Use at least 8–12 characters.")

    if any(c.isupper() for c in password):
        score += 1
    else:
        feedback.append("Add at least one uppercase letter.")

    if any(c.islower() for c in password):
        score += 1
    else:
        feedback.append("Add at least one lowercase letter.")

    if any(c.isdigit() for c in password):
        score += 1
    else:
        feedback.append("Include at least one number.")

    if any(c in string.punctuation for c in password):
        score += 1
    else:
        feedback.append("Include at least one special character.")

    if score <= 2:
        rating = "Weak"
    elif score <= 4:
        rating = "Moderate"
    else:
        rating = "Strong"

    return rating, score, feedback

def main():
    while True:
        print("\n=== Password Generator & Strength Checker ===")
        print("1. Generate a Strong Password")
        print("2. Check Password Strength")
        print("3. Exit")
        choice = input("Select an option (1/2/3): ").strip()

        if choice == "1":
            try:
                length = int(input("Enter desired password length (minimum 8): "))
                pwd = generate_password(length)
                if pwd:
                    print(f"Generated Password: {pwd}")
                else:
                    print("Error: Password length must be at least 8 characters.")
            except ValueError:
                print("Error: Please enter a valid number.")

        elif choice == "2":
            user_pwd = input("Enter password to evaluate: ")
            rating, score, tips = check_password_strength(user_pwd)
            print(f"Strength Rating: {rating} (Score: {score}/6)")
            if tips:
                print("Suggestions to improve:")
                for tip in tips:
                    print(f" - {tip}")

        elif choice == "3":
            print("Exiting tool.")
            break
        else:
            print("Invalid choice. Please enter 1, 2, or 3.")

if __name__ == "__main__":
    main()
```

### Task 4 – Running and Testing the Project in Python 3
After saving the edited file in VS Code (`Ctrl + S`), we executed the script in the Kali Linux terminal using `python3` and verified both the generator and strength checker modules.

**Commands:**
```bash
python3 --version
python3 password_manager_tool.py
```

**Purpose:**
* `python3 --version` – Verifies that Python 3 is properly installed and configured.
* `python3 password_manager_tool.py` – Executes the project script interactively in the terminal.

---

## Important Commands Practised

| Command | Purpose |
| :--- | :--- |
| `sudo apt install -y code` | Installs Visual Studio Code on Kali Linux |
| `code .` | Opens the current project directory inside VS Code |
| `touch password_manager_tool.py` | Creates a new Python source file |
| `python3 password_manager_tool.py` | Runs the Python 3 project script from the terminal |

---

## What I Learned
1. Learned how to add external Microsoft GPG keys and APT repositories to install **Visual Studio Code** on Kali Linux.
2. Practised creating, editing, and organizing Python project files inside VS Code.
3. Improved the password generator logic using Python's `secrets` module to guarantee character diversity (uppercase, lowercase, digits, and symbols).
4. Built structured validation feedback into the strength checker to help users fix weak passwords.
5. Applied real-world software development workflows under mentorship at **Sensation Software Pvt. Ltd.**

---

## Conclusion
On Day 29, I worked on my cybersecurity project—**Password Generator and Password Strength Checker**—at **Sensation Software Pvt. Ltd.** Setting up VS Code on Kali Linux, writing clean modular Python 3 code, and testing the tool in the terminal strengthened both my secure coding and Linux development skills.

> **Note:** Developed and tested in a local Kali Linux environment as part of industrial training at Sensation Software Pvt. Ltd.
