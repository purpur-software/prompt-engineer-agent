# Implement User Last-Login Tracking Feature

Add a `last_login` timestamp column to the `users` table and update the authentication flow to record login timestamps.

## Requirements

1. Add a `last_login` column (TIMESTAMP WITH TIME ZONE) to the `users` table.
2. Update the login endpoint to set `last_login` to the current timestamp on successful authentication.
3. Add an API endpoint `GET /api/users/:id/last-login` that returns the last login timestamp.
4. Write tests for the new functionality.
5. Update the API documentation.

## Technical Context

- Database: PostgreSQL
- Backend: Node.js with Express
- ORM: Sequelize
- Testing: Jest
- API docs: Swagger/OpenAPI

## Migration Guidelines

- Create a migration file in `db/migrations/` with a timestamp prefix.
- Include both `up` and `down` migration functions.
- Use `IF NOT EXISTS` to make the migration idempotent.
- Test the migration locally before committing.

## Code Guidelines

- Follow existing code patterns in `src/auth/` and `src/users/`.
- Use TypeScript for all new code.
- Add proper error handling and validation.
- Ensure the new endpoint is protected by authentication middleware.

## Testing Requirements

- Unit tests for the login timestamp update logic.
- Integration test for the new API endpoint.
- Test the migration rollback.

## Deliverables

- Migration file(s) in `db/migrations/`.
- Updated authentication logic in `src/auth/`.
- New API endpoint in `src/users/`.
- Test files in `tests/`.
- Updated Swagger documentation in `docs/api.yaml`.