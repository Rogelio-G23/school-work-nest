# Technology Stack — Proposed

**Status:** Proposed baseline; owner approval required before implementation.

## Frontend
- React: component-based user interface.
- Vite: local development server and production build.
- JavaScript initially; introduce TypeScript only after fundamentals are understood or if a documented project need justifies it.
- Plain CSS or CSS Modules initially; avoid a heavy UI framework until needed.

## Backend
- Node.js LTS: JavaScript runtime.
- Express: HTTP routing and middleware.
- REST-style JSON API.
- Server-side validation and centralized error handling.

## Database
- PostgreSQL as the target relational database.
- Proposed hosted provider: Neon Free, subject to current limits and terms.
- Use a database access/repository layer so provider-specific configuration is isolated.
- Use versioned SQL migrations.
- Use parameterized queries; never concatenate untrusted values into SQL.

## Hosting and delivery
- Proposed frontend: Render Static Site.
- Proposed backend: Render Web Service.
- Proposed database: Neon PostgreSQL.
- Source: GitHub.
- CI: GitHub Actions for linting and tests.
- Deployment should be triggered from reviewed, committed source.

## Development tools
- Visual Studio Code.
- Git for Windows.
- Node.js LTS and npm.
- Browser developer tools.
- VS Code REST Client or another lightweight API client.
- Neon web console for initial database administration.

## Constraints and caveats
- Confirm free-tier limits immediately before account creation/deployment.
- Render free web services have limited resources and may spin down after inactivity; expect cold starts.
- Neon Free currently documents 100 compute-hours per project/month, 1 GB database storage per project, 5 GB monthly public network transfer per project, and scale-to-zero after five minutes. Verify current terms before relying on these values.
- A free plan can change, pause, or restrict service. Keep exportable backups.
- No secrets in frontend environment variables or committed files.
