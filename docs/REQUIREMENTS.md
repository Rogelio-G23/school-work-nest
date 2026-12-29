# Product Requirements — School Work Nest

**Status:** Initial baseline; details require owner review.

## 1. User roles
- Guest: may view public landing content and feature descriptions.
- Registered learner: may manage their own private workspace.
- No administrator role is planned for the first release unless a real operational need is identified.

## 2. Functional requirements

### FR-01 Guest landing page
The application shall show guests the product purpose, feature summaries, and registration/login entry points.

### FR-02 Account access
A learner shall be able to register, log in, and log out. Authentication must be implemented securely. Passwords must never be stored in plaintext.

### FR-03 Personal dashboard
An authenticated learner shall see summaries of pending tasks, upcoming deadlines, completed tasks, and recent learning activity.

### FR-04 Projects
A learner shall be able to create, view, update, and delete personal projects. A project shall have a name, description (optional), status, and progress derived from its tasks or a clearly defined progress rule.

### FR-05 Tasks
A learner shall be able to create, view, update, complete, and delete tasks. Tasks may belong to a project and include a due date, priority, status, and description.

### FR-06 Flashcards
A learner shall be able to create, edit, delete, and review personal flashcards. Initial review can be simple front/back recall; spaced repetition is a later enhancement.

### FR-07 Quizzes
A learner shall be able to create a basic quiz, answer questions, submit it, and view a recorded result. Question types and scoring rules must be specified before implementation.

### FR-08 Study sessions
A learner shall be able to start, pause, resume, and finish a study session. Completed session duration and associated task (if any) shall be recorded.

### FR-09 Pomodoro
A learner shall be able to configure work and break durations and run a timer. Timer state and behavior when a tab is backgrounded must be tested.

### FR-10 Timeboxing
A learner shall be able to set an estimated duration for a task and record actual duration and outcome. The application shall not shame or penalize users for exceeding estimates.

### FR-11 Learning diary
A learner shall be able to create, edit, view, and delete private dated learning notes.

### FR-12 Progress calendar
The application shall display activity by date using explicit events such as completed tasks, study sessions, or diary entries. The meaning of activity intensity must be documented.

### FR-13 Import/export
The learner shall be able to export their own data in a documented format. Import must validate file type, schema, size, and ownership; malformed files must not partially corrupt existing data.

### FR-14 Study tips
The application may display a small curated set of tips. Random selection must not interrupt the user's work.

## 3. Non-functional requirements
- NFR-01 Security: enforce server-side authentication and record ownership checks.
- NFR-02 Privacy: learner records are private by default.
- NFR-03 Performance: avoid unnecessary dependencies and large assets.
- NFR-04 Accessibility: keyboard access, visible focus, readable contrast, semantic controls.
- NFR-05 Responsiveness: support common desktop, tablet, and mobile viewport sizes.
- NFR-06 Reliability: show loading, empty, success, and error states.
- NFR-07 Maintainability: separate frontend, backend, and database access concerns.
- NFR-08 Portability: database provider-specific code must be isolated.
- NFR-09 Testability: core business rules and API behavior must have automated tests.
- NFR-10 Data safety: document backups/exports and deployment environment configuration.

## 4. Product clarifications still required
- Should a task be allowed outside a project?
- What statuses and priority levels should projects and tasks support?
- What quiz question types are required for the first release?
- Should flashcards be grouped into decks/subjects?
- What exact file format should import/export support first?
- Should study timers continue accurately after browser sleep or reload?
- What data events count toward the daily activity calendar?
- What timezone and date display rules should be used?

## 5. Acceptance rule
A requirement is not complete merely because a screen exists. It must work end-to-end, enforce user ownership, handle errors, and pass documented tests.
