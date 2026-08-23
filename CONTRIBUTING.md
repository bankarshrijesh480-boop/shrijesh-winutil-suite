# Contributing to Shrijesh WinUtil Suite 🤝

First off, thank you for taking the time to contribute! This project thrives on open-source community collaboration. 

To maintain an clean, efficient, and stable codebase, please read and follow these guidelines before opening issues or submitting modifications.

---

## 📋 Table of Contents
1. [Code of Conduct](#-code-of-conduct)
2. [Reporting Bugs](#-reporting-bugs)
3. [Feature Requests](#-feature-requests)
4. [Pull Request Process](#-pull-request-process)
5. [PowerShell Style Guide](#-powershell-style-guide)

---

## 🤬 Code of Conduct
By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md). Please report any unacceptable behavior or harassment straight to the repository maintainer.

---

## 🐛 Reporting Bugs
If you run into an unexpected script failure or UI layout issue:
1. Search the **Issues tab** to ensure the bug hasn't already been reported.
2. If it's a new bug, open a fresh issue ticket using a clear title.
3. Provide essential environmental details:
   * **Windows OS Build Version** (e.g., Windows 11 23H2)
   * **PowerShell Version** (`$PSVersionTable.PSVersion`)
   * **Exact Error Logs** or copy-pasted terminal outputs.

---

## 💡 Feature Requests
Want to suggest a new application preset or a specific system tweak?
* Open a new issue and flag it clearly as a **Feature Request**.
* Describe the target utility modification, why it is beneficial to power users, and specify the relevant Windows Registry path modifications (`HKCU` or `HKLM`) if applicable.

---

## 🚀 Pull Request Process
To submit a code change or UI enhancement to the master repository suite:

1. **Fork the Repository:** Create your own local copy of this codebase on your GitHub account.
2. **Create a Topic Branch:** Isolate your code updates on a cleanly named feature branch:
   ```bash
   git checkout -b feature/your-awesome-tweak
   ```
3. **Commit with Intention:** Keep your commit messages clear, utilizing standardized prefixes (e.g., `feat: add alternative app preset`, `fix: correct UI layout overflow`).
4. **Test Natively:** Run the script locally on a test machine or VM to verify your XAML structure compiles successfully and doesn't trigger unexpected registry locks.
5. **Open a Pull Request:** Target your branch directly into our `main` branch. Provide a brief description of the code alterations applied.

---

## 🛠️ PowerShell Style Guide
To keep the 15,000-line code engine highly readable and maintainable for all developers, match these styling paradigms:
* **Function Formatting:** Wrap structural macro scripts using explicit `Invoke-` naming conventions to align with event-driven routing rules.
* **Thread Seclusion:** Pass form variables and background updates securely through the centralized `$sync` memory pool container.
* **Strict Suppression:** Utilize `-ErrorAction SilentlyContinue` alongside explicit `try-catch` exception handling blocks to safeguard registry updates from throwing critical system crashes.
