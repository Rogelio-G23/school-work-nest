# Security Guidelines — Initial

- Keep `.env` out of Git. Commit only `.env.example` with placeholder values.
- Store production secrets in hosting-provider environment settings.
- Never expose database URLs, session secrets, or private API keys to React.
- Hash passwords using a modern password-hashing algorithm; never encrypt or store plaintext passwords.
- Use secure, HTTP-only cookies for sessions, with production Secure and appropriate SameSite settings.
- Review CSRF protections for cookie-authenticated state-changing requests.
- Restrict CORS to known frontend origins.
- Validate and normalize untrusted input on the backend.
- Use parameterized database queries.
- Enforce authenticated user ownership in every private query and mutation.
- Apply sensible request size limits and rate limits, especially to authentication and import endpoints.
- Avoid returning internal stack traces to users.
- Keep dependencies updated and review security advisories.
- Do not upload real student records or sensitive personal data to the portfolio demo.
- Provide a data export and deletion path.
