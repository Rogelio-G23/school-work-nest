# Development Roadmap

**Status:** Proposed sequence; one milestone at a time.

## M0 — Foundation and environment
- Approve charter, requirements, stack, and architecture.
- Check Windows security/update status.
- Install and verify VS Code, Git, Node.js LTS.
- Create GitHub repository and baseline documentation.
- Learn terminal and Git basics.

Exit criteria: tools verified, repository created, documents reviewed.

## M1 — Web fundamentals and static prototype
- HTML, CSS, JavaScript fundamentals.
- Responsive guest landing page.
- Basic navigation and accessible layout.

Exit criteria: static pages work locally and are reviewed.

## M2 — React frontend foundation
- Vite setup.
- Components, props, state, events.
- Guest and authenticated page shells (mock data only initially).

Exit criteria: React UI is understandable and tested.

## M3 — Backend and REST API fundamentals
- Node.js and Express.
- Routes, middleware, validation, status codes.
- API tests.

Exit criteria: documented API endpoints pass tests.

## M4 — PostgreSQL and data access
- Relational design and SQL.
- Migrations, repositories, constraints.
- Cloud database connection through backend only.

Exit criteria: database operations tested without exposing credentials.

## M5 — Authentication and personal data
- Registration/login/logout.
- Session security.
- Ownership checks and authorization tests.

Exit criteria: users cannot access other users' records.

## M6 — Core organizer
- Projects, tasks, priorities, deadlines.
- Dashboard summaries.

Exit criteria: CRUD flows and dashboard values pass tests.

## M7 — Learning features
- Flashcard decks and review.
- Basic quizzes and recorded attempts.
- Learning diary.

Exit criteria: learning records persist and results are correct.

## M8 — Focus and analytics
- Pomodoro.
- Study session history.
- Timeboxing.
- Daily activity calendar.

Exit criteria: durations and progress summaries are based on verified stored events.

## M9 — Import/export and hardening
- Versioned export format.
- Validated import with transactional behavior.
- Accessibility, security, and performance review.

Exit criteria: malformed imports are rejected safely; core tests pass.

## M10 — Deployment and portfolio release
- Render frontend/backend and Neon database, subject to current free-tier verification.
- GitHub Actions checks.
- Production configuration and deployment guide.
- README screenshots, architecture diagram, API examples, known limitations.

Exit criteria: live deployment verified and portfolio documentation complete.

## Working rule
Do not start all milestones at once. The Project Manager issues one small task, the Developer implements it, the owner tests it, and the Project Manager reviews evidence before marking it complete.
