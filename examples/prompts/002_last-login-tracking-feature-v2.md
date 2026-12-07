---
id: "002"
name: Last Login Tracking Feature
created: "2026-12-07"
version: 2
supersedes: "001"
status: finalized
accepted_risks: []
---

# Implement User Last-Login Tracking

Add a `last_login` timestamp to user records, update it after successful authentication, and expose it through an authenticated API endpoint.

## Before implementation

Inspect the target repository's user model/schema, authentication flow, route and authorization middleware, logging conventions, migration setup, tests, API documentation, and available package scripts. Follow existing patterns and installed versions; do not assume paths, interfaces, commands, or dependencies exist just because they are named below. If repository conventions conflict with this prompt or a required capability is unavailable, explain the issue before choosing an alternative.

Keep changes scoped to this feature. Do not commit changes unless separately authorized.

## Requirements

### Database and migration

- Add a nullable, timezone-aware `last_login` column to the users table. Existing users with no recorded login must have a null value.
- Use the repository's Sequelize and PostgreSQL conventions for the model and migration.
- Make the migration safe to apply only once, using `IF NOT EXISTS` where supported or the migration system's established equivalent.
- Include reversible `up` and `down` behavior, and test applying and rolling back the migration using the project's migration workflow.

### Login behavior

- Update `last_login` to the current time only after credentials have been successfully authenticated. Failed authentication must not update it.
- If the timestamp update fails after authentication succeeds, allow the login to proceed as it normally would and log the error message using the project's established logger. Keep error handling narrowly scoped to the timestamp update; do not log credentials, tokens, or other secrets.

### API endpoint and access control

Add `GET /api/users/:id/last-login`.

- Require authentication.
- Allow users to read their own timestamp. Allow users with the repository's established administrator authorization to read any user's timestamp. Deny other cross-user access.
- Use the existing authentication identity, role definitions, and authorization middleware; do not invent a new role system.
- Return HTTP 200 with `{"last_login": "<ISO 8601 UTC timestamp>"}` or `{"last_login": null}` when no login has been recorded.
- For unauthenticated, unauthorized, or nonexistent-user requests, use the project's established error response conventions and appropriate status codes; document and test those outcomes.
- Ensure authorization is enforced server-side and no timestamp is returned to an unauthorized requester.

### Tests and documentation

Add focused tests following the repository's test structure. Cover:

- Successful login updates the timestamp.
- Failed authentication does not update it.
- A timestamp-update failure does not prevent login and is logged.
- A user can read their own timestamp; an administrator can read any user's timestamp; another user cannot.
- Unauthenticated access and nonexistent users follow the specified error behavior.
- A user with no recorded login receives `last_login: null`.
- Migration application and rollback.

Update the existing Swagger/OpenAPI documentation to describe the endpoint, response shape, access rules, and error responses. Place files in the requested locations when those match repository conventions; otherwise use the established locations and report any differences.

## Validation and completion report

Run the relevant available tests and migration checks, plus type-checking or lint checks if the project provides them. Do not invent commands or claim checks passed unless they were run. Report changed files, commands actually run and their outcomes, and any checks that could not be performed with the reason.
