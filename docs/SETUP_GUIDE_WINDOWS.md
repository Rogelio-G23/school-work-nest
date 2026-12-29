# Initial Setup Guide — Windows 10

**Do not install everything at once.** The goal is to keep memory use low and verify each tool before proceeding. These steps prepare the environment only; they do not create application code.

## 0. Windows security check
Windows 10 support ended on 14 October 2025. The computer can still run, but ordinary security updates are no longer provided unless covered by an applicable Extended Security Updates arrangement. Before using this machine for accounts, credentials, or personal data:
- Check Windows Update and whether the device is eligible for a supported Windows version.
- If remaining on Windows 10, check whether it is enrolled in an applicable ESU program.
- Keep browser and development tools updated.
- Do not store production credentials on an unsupported, unprotected system.

## 1. Check available resources
- Close unnecessary applications.
- Check free disk space and Task Manager memory usage.
- Keep at least several GB free for tools, dependencies, and project files.
- Avoid Docker and local database servers initially.

## 2. Install Visual Studio Code
Download from https://code.visualstudio.com/
- Use the normal user installer if possible.
- Start with no extensions or only essential ones.
- Suggested later: Prettier and ESLint. Add extensions only when a task needs them.

## 3. Install Git for Windows
Download from https://git-scm.com/download/win
- Use standard installer defaults unless you understand a specific option.
- Open VS Code terminal and run: `git --version`
- Configure your name and email only after deciding which identity should appear in public commits:
  `git config --global user.name "Your Name"`
  `git config --global user.email "your-email@example.com"`

## 4. Install Node.js LTS
Download the current LTS release from https://nodejs.org/
- Choose the LTS release, not the Current release, for a stable learning environment.
- Use the standard installer.
- Open a new VS Code terminal and run:
  `node -v`
  `npm -v`
- Record the versions in your setup notes.

## 5. Verify GitHub access
Create or use a GitHub account at https://github.com/
- Enable two-factor authentication if possible.
- Create a repository named `school-work-nest` only after reviewing the documentation baseline.
- Do not upload `.env` files or credentials.
- Prefer HTTPS authentication through Git Credential Manager or GitHub's supported sign-in flow; never paste a personal access token into source code.

## 6. Verify the tools
Run these commands in VS Code's terminal:
```bash
git --version
node -v
npm -v
```
Record the actual output. If a command is not recognized, restart VS Code and check the installer/PATH before reinstalling.

## 7. Stop point
Do not create the React app, install packages, create a database, or deploy yet. First have the Project Manager review the tool versions, repository setup, and approved stack.

## Official references
- VS Code: https://code.visualstudio.com/
- Git for Windows: https://git-scm.com/download/win
- Node.js: https://nodejs.org/
- GitHub: https://github.com/
- Microsoft Windows 10 support: https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025
