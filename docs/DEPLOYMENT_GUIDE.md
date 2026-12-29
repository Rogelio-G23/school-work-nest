# Deployment Guide — Planned

No deployment has been performed yet.

## Proposed services
- Render Static Site: React production build.
- Render Web Service: Express API.
- Neon: PostgreSQL.
- GitHub: source repository and CI.

## Before deployment
- Verify current free-tier quotas, acceptable-use terms, inactivity behavior, and region availability.
- Confirm the database is persistent and exportable; do not rely on temporary preview databases for permanent data.
- Configure production environment variables in provider dashboards.
- Configure exact frontend origin in backend CORS settings.
- Ensure cookies and HTTPS settings are correct.
- Run migrations against the intended database after reviewing them.
- Run automated tests and a production build.

## Operational considerations
- Render free web services may spin down after inactivity; first request after idle time may be delayed.
- Neon Free currently documents scale-to-zero after five minutes and monthly compute/network/storage quotas; recheck the provider's current plan documentation before launch.
- Provide a loading/retry state for cold starts.
- Keep periodic database exports. A free plan's restore history is not a substitute for an independent backup.
- Document how to restore data and redeploy.

## Release checklist
- [ ] Production build succeeds.
- [ ] CI checks pass.
- [ ] Environment secrets are configured outside Git.
- [ ] Database migrations applied.
- [ ] Authentication and ownership tests pass.
- [ ] HTTPS and CORS verified.
- [ ] Guest and registered user flows tested.
- [ ] Import/export tested.
- [ ] Backup/export procedure tested.
- [ ] README contains live links and known free-tier limitations.
