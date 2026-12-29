# Testing Strategy — Initial

## Testing layers
1. Manual browser checks for layout, responsive behavior, keyboard use, and user flows.
2. Unit tests for calculations and business rules (for example progress and timebox outcomes).
3. API integration tests for validation, authentication, authorization, and status codes.
4. Database tests for constraints, relationships, migrations, and transaction behavior.
5. End-to-end tests for the most important user journeys, introduced when the app is stable enough.

## Minimum critical scenarios
- Guest cannot access private dashboard data.
- Unauthenticated requests cannot read or modify private records.
- User A cannot read, edit, or delete User B's project/task/learning data.
- Invalid input is rejected with a useful response.
- Completing a task updates dashboard summaries correctly.
- Study duration is calculated correctly across pause/resume.
- Quiz scoring matches the documented rules.
- Invalid imports do not partially change stored data.
- Refreshing or logging back in does not lose saved records.

## Evidence
For each task, record commands run, test names, pass/fail results, and any untested behavior. Never claim a test passed unless it was actually executed.
