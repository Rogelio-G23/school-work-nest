# Project Charter — School Work Nest

**Status:** Draft for owner approval  
**Project type:** Full-stack educational productivity web application  
**Primary audience:** Students and independent learners  
**Product principle:** Organize. Focus. Learn. Grow.

## 1. Purpose
School Work Nest provides a calm, centralized personal workspace where learners can organize academic responsibilities, manage focused study sessions, and monitor learning progress.

## 2. Problem statement
Learners may spread assignments, deadlines, study materials, and progress notes across multiple tools. This creates friction and makes it harder to understand what to do next or how study time is being used.

## 3. Product goals
1. Improve organization of projects, tasks, deadlines, and study materials.
2. Support intentional focus through Pomodoro and timeboxing tools.
3. Encourage active learning and reflection through flashcards, quizzes, a learning diary, and progress summaries.

## 4. Target users
- Guest visitors exploring the product.
- Registered individual learners who want private, persistent workspaces.

## 5. Product principles
- Calm, minimalist, professional, accessible interface.
- User data is private by default.
- Clear feedback and predictable behavior.
- Small, independently testable features.
- No feature should add complexity without supporting organization, focus, or learning.
- The user remains in control of their work and data.

## 6. Initial scope
- Guest landing page and feature explanation.
- Registration, login, and logout.
- Authenticated personal dashboard.
- Projects, tasks, priorities, statuses, and deadlines.
- Flashcard creation and review.
- Basic quizzes and result recording.
- Pomodoro timer and study-session history.
- Timeboxing estimate versus actual duration.
- Learning diary.
- Basic progress calendar.
- Import/export of a documented, validated format.

## 7. Out of scope for the first release
- Social feed, messaging, public profiles, leaderboards.
- Real-time collaboration and classroom administration.
- AI-generated study materials.
- Mobile native applications.
- Browser extensions or operating-system-wide distraction blocking.
- Guaranteed alarms while the browser is closed.
- Payments or paid subscription features.

## 8. Success criteria
- A user can register, log in, and securely access only their own records.
- A user can create, edit, complete, and delete projects and tasks.
- A user can create and review flashcards and take a basic quiz.
- Study sessions and timeboxing outcomes persist after refresh and re-login.
- Dashboard summaries reflect stored records accurately.
- User data can be exported in a documented format.
- Automated checks run on proposed changes.
- The deployed application has documented limitations and setup steps.

## 9. Constraints
- Owner's computer: Intel Celeron, 4 GB RAM, Windows 10.
- Development editor: Visual Studio Code.
- Initial budget: zero; no paid service may be assumed.
- Avoid Docker and heavy local services initially.
- Cloud free-tier limits must be verified before use and monitored.
- Free hosting is suitable for a portfolio demonstration, not a guaranteed production SLA.

## 10. Governance
The project owner approves scope and major technical decisions. The Project Manager AI maintains requirements and reviews work. The Developer AI implements only approved, scoped tasks. A feature is complete only after acceptance criteria and tests pass.
