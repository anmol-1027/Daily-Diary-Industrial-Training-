# Day 16 – Cybersecurity Training Diary

**Date:** 13/07/2026  
**Topic:** Kali Linux Version Checking, GitHub Repository Cloning and Python Environment Setup

## Tasks Performed

On Day 16, we practised different Linux commands and learned how to set up a Python environment in Kali Linux.

### 1. Checking Kali Linux Version
- Used terminal commands to check the installed Kali Linux version.
- Learned how to identify the operating system version.

### 2. Exploring GitHub
- Opened the GitHub profile of `padsalatushal`.
- Explored the available cybersecurity code and repository.

### 3. Practising Installation Commands

We practised the following commands:

```bash
sudo apt upgrade
sudo apt install python3
sudo apt install python3-pip
sudo apt install argparse
```

These commands were used to update the system and install Python and related tools.

### 4. Resolving the Installation Error

While running the fourth command, we encountered an error. To resolve the issue, we followed these steps:

1. Copied the GitHub repository link containing the required code.
2. Opened the Kali Linux terminal and used the `git clone` command with the copied link.
3. A folder named `CVE-2011-2523` was created after cloning the repository.
4. Entered the folder using the `cd` command.

```bash
cd CVE-2011-2523
```

5. Created a Python virtual environment:

```bash
python3 -m venv venv
```

6. Activated the virtual environment:

```bash
source venv/bin/activate
```

7. After completing these steps, we retried the package installation command and successfully resolved the installation issue.

## What I Learned

- How to check the Kali Linux version.
- How to explore cybersecurity repositories on GitHub.
- How to use `apt` commands for installing and upgrading packages.
- How to clone a GitHub repository using `git clone`.
- How to navigate directories using the `cd` command.
- How to create and activate a Python virtual environment.
- How to troubleshoot Python package installation errors.

## Conclusion

Day 16 helped me understand Linux package management, GitHub repository cloning, and Python environment setup. I also learned how virtual environments help manage Python dependencies and resolve installation-related issues.
