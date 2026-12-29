# School Work Nest

**Organize. Focus. Learn. Grow.**

School Work Nest is a personal learning and academic productivity workspace. It helps learners organize school responsibilities, focus on study sessions, and reflect on learning progress.

## Project status
Planning and pre-development. No application code has been implemented yet.

## Product pillars
1. Organization: projects, assignments, deadlines, and learning materials.
2. Focus: Pomodoro sessions, timeboxing, and distraction-conscious study.
3. Learning: flashcards, quizzes, learning diary, and progress review.

## Proposed technology
- Frontend: React + Vite
- Backend: Node.js + Express
- Database: PostgreSQL (initial cloud provider proposal: Neon)
- Hosting proposal: Render Static Site + Render Web Service
- Source control: Git + GitHub
- CI: GitHub Actions

All cloud services must be checked against their current free-tier terms before deployment. Free-tier availability and limits can change.

## Repository structure
See `docs/DEVELOPMENT_ROADMAP.md` and `docs/TECH_STACK.md`.

## Getting started
The initial setup guide is `docs/SETUP_GUIDE_WINDOWS.md`. Follow it only after the project owner approves the stack and checks the machine's available memory and disk space.

## Project governance
- `docs/PROJECT_CHARTER.md` defines the agreed purpose and scope.
- `docs/REQUIREMENTS.md` defines product behavior.
- `docs/DECISION_LOG.md` records decisions and unresolved questions.
- `docs/DEVELOPMENT_ROADMAP.md` tracks milestones.

## Security
Never commit `.env` files, passwords, tokens, private keys, or production database credentials. `.env.example` contains variable names and safe placeholders only.
