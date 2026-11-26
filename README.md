# Round 2: SplitFast Challenge

Welcome to Round 2! This repository contains the official challenge specification and submission guidelines for **SplitFast**.

## 📄 Problem Statement
All rules, input/output specifications, and sample cases are documented in the **[Problem Statement](./splitfast_problem_statement.md)** file (`problem_statement.md`). Please read it carefully before starting, paying close attention to both the **Core** and **Twist** requirements.

---

## 🚀 Submission Instructions

To submit your solution, you must create a new branch from the `main` branch and push your changes before the competition deadline. **Do not push directly to `main`.**

### Step-by-Step Git Workflow

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. **Ensure you are on the latest `main` branch:**
   ```bash
   git checkout main
   git pull origin main
   ```

3. **Create and switch to a new branch from `main`:**
   Use your team name or GitHub handle for the branch name (e.g., `team-alpha` or `solution-username`).
   ```bash
   git checkout -b <your-branch-name>
   ```

4. **Add and commit your solution:**
   Place your source code in the repository, then stage and commit your changes:
   ```bash
   git add .
   git commit -m "Submit SplitFast solution"
   ```

5. **Push your new branch to the remote repository before the deadline:**
   ```bash
   git push -u origin <your-branch-name>
   ```

---

## ⚠️ Important Reminders
* **Standard I/O Only:** Your program must read exclusively from `stdin` and write exclusively to `stdout`. Do not print extra prompts or debug messages.
* **Any Language Allowed:** Ensure your entry point or build/run instructions are clear if using a compiled language.
* **Strict Deadline:** Any commits pushed after the official deadline will not be evaluated.
