# API Documentation — Initial Contract

**Status:** No endpoints implemented. This file records proposed resource boundaries only.

## API conventions
- Base path proposal: `/api/v1`
- Request/response format: JSON unless an import/export endpoint explicitly uses a file.
- Authentication: secure server-managed session cookie (final approach pending review).
- Validate all request bodies, query parameters, and route identifiers.
- Use consistent error responses, for example:
  `{ "error": { "code": "VALIDATION_ERROR", "message": "Please check the submitted fields." } }`
- Never expose stack traces or internal secrets to clients.

## Proposed resource groups
| Resource | Example operations |
|---|---|
| `/auth` | register, login, logout, current user |
| `/projects` | list, create, read, update, delete |
| `/tasks` | list, create, read, update, complete, delete |
| `/flashcard-decks` | list, create, update, delete |
| `/flashcards` | create, update, delete, review |
| `/quizzes` | list, create, update, delete |
| `/quiz-attempts` | submit attempt, retrieve results |
| `/study-sessions` | start, finish, list history |
| `/learning-entries` | list, create, update, delete |
| `/timeboxes` | create, record outcome, list |

## HTTP method guidance
- GET: retrieve resources.
- POST: create or submit an action.
- PUT/PATCH: replace or partially update a resource.
- DELETE: remove a resource.

## Security rule
Every authenticated resource query must be scoped to the authenticated user's identity. Never trust a user ID supplied by the browser as proof of ownership.

Detailed request schemas, response examples, status codes, and acceptance tests must be added when each endpoint is assigned for development.
