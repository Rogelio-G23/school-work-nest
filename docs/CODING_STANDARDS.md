# Coding Standards — Initial

- Prefer readable, descriptive names over clever abbreviations.
- Keep functions and components focused on one responsibility.
- Avoid unnecessary dependencies and premature abstractions.
- Separate UI, API calls, business logic, and database access.
- Validate input on the server even if the frontend also validates it.
- Use parameterized SQL queries.
- Handle expected errors explicitly; do not silently swallow failures.
- Do not log passwords, session tokens, secrets, or private content.
- Use semantic HTML and keyboard-accessible controls.
- Keep CSS organized and responsive.
- Format consistently with Prettier; use ESLint when the project is configured.
- Add tests for business rules and API behavior.
- Do not commit generated dependencies, build output, local databases, or secrets.
- Explain new dependencies and obtain approval before adding them.
