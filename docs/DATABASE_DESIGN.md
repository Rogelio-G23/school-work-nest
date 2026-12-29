# Database Design — Initial Concept

**Status:** Conceptual entities only. Do not create tables until relationships and requirements are reviewed.

## Proposed entities
- users: account identity and authentication metadata.
- projects: learner-owned academic projects.
- tasks: learner-owned tasks, optionally associated with a project.
- flashcard_decks: learner-owned groups of flashcards.
- flashcards: prompt/answer records belonging to a deck.
- quizzes: learner-owned quiz definitions.
- quiz_questions: questions belonging to a quiz.
- quiz_options: answer options where applicable.
- quiz_attempts: a learner's submitted attempt and score.
- quiz_attempt_answers: submitted answers for an attempt.
- study_sessions: start/end times, duration, session type, optional task association.
- learning_entries: dated private diary entries.
- timebox_records: estimated duration, actual duration, outcome, optional task association.

## Core relationships
- One user has many projects, tasks, decks, quizzes, study sessions, and learning entries.
- One project may have many tasks.
- One deck has many flashcards.
- One quiz has many questions.
- One quiz attempt has many submitted answers.
- One task may have many study sessions and timebox records.

## Data integrity and security
- Use primary keys and foreign keys.
- Include ownership relationships and enforce them in backend queries.
- Consider database constraints for required fields and valid statuses.
- Use timestamps consistently; store timestamps in UTC and display in the learner's chosen/local timezone.
- Use transactions for multi-step operations such as quiz submission or import.
- Index foreign keys and commonly filtered fields after query patterns are known.
- Do not store redundant progress percentages if they can be safely derived from task state; document any deliberate cached aggregate.

## Decisions still open
- UUID versus generated integer identifiers.
- Soft delete versus permanent delete for user content.
- Exact task/project status enums.
- Quiz question types and scoring model.
- Flashcard review history and spaced repetition requirements.
- Import/export schema and versioning.
