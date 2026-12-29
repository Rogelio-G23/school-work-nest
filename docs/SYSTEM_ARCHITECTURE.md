# System Architecture — Initial

## 1. High-level request flow

Browser
  -> React + Vite frontend
  -> HTTPS JSON requests to Express REST API
  -> route/controller layer
  -> validation and authentication middleware
  -> service/business-logic layer
  -> repository/data-access layer
  -> PostgreSQL database

React must never connect directly to PostgreSQL. Database credentials remain on the server.

## 2. Proposed repository layout

school-work-nest/
  frontend/
    src/
      app/
      components/
      features/
      pages/
      services/
      styles/
  backend/
    src/
      config/
      middleware/
      routes/
      controllers/
      services/
      repositories/
      validators/
      utils/
    migrations/
    tests/
  docs/
  .github/workflows/
  README.md
  .gitignore
  .env.example

This is a target structure, not a command to create every folder immediately. Add folders when the first task needs them.

## 3. Frontend responsibilities
- Render public and authenticated pages.
- Manage local UI state.
- Call the backend through a centralized API client.
- Display loading, empty, validation, and error states.
- Never contain database credentials or server-only secrets.

## 4. Backend responsibilities
- Authenticate requests.
- Validate all input on the server.
- Check record ownership on every private operation.
- Enforce business rules.
- Return consistent JSON and HTTP status codes.
- Keep database operations out of route definitions where practical.

## 5. Data access and portability
Business services should depend on repository interfaces/functions rather than provider-specific connection details. Keep connection setup and SQL migrations in the backend. PostgreSQL-specific SQL may still need adaptation if a different database is selected; portability means isolating that work, not promising zero changes.

## 6. Authentication proposal
Use a well-maintained session-based authentication approach with secure, HTTP-only cookies, appropriate SameSite settings, and CSRF protection where required. Final library and deployment cookie configuration must be reviewed before implementation. Never store passwords in plaintext. Hash passwords using a modern password-hashing algorithm.

## 7. Deployment topology
- Render Static Site serves the built frontend.
- Render Web Service runs the Express API.
- Neon hosts PostgreSQL.
- GitHub stores source and documentation.
- GitHub Actions runs automated checks.

Configure CORS to allow only the deployed frontend origin(s). Use HTTPS in production. Configure secrets through hosting dashboards, not source files.

## 8. Operational concerns
- Frontend must handle backend cold starts with a clear loading/retry state.
- Database connections must use the provider's recommended connection string/pooling configuration.
- Use migrations for schema changes.
- Maintain a tested export/backup procedure.
- Log useful server errors without logging passwords, tokens, or sensitive user data.
