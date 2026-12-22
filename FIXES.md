# Fixes

## Bug 1: Syntax error in request model

- File: src/models/ServiceRequest.js

- Why it happened: A comma was missing after the priority field, so the app could not start.

- Fix: Added the comma.

## Bug 2: Any user passed the admin check

- File: src/middleware/auth.js

- Why it happened: The condition used = (assignment) instead of === (comparison), so it was always true.

- Fix: Changed it to ===.

## Bug 3: Students could read other students' requests

- File: src/routes/requests.js

- Why it happened: GET /api/requests/:id had no ownership check.

- Fix: Return 403 unless the user is the owner or an admin.

## Bug 4: Statistics counted closed requests

- File: src/routes/requests.js

- Why it happened: The query excluded only Resolved, so Closed requests were counted as unresolved.

- Fix: Count only Submitted, Assigned and In Progress.

## Bug 5: Status steps could be skipped

- File: src/utils/workflow.js

- Why it happened: canTransition allowed any later status.

- Fix: Allow only the next status.

## Bug 6: Password hash sent in responses

- File: src/models/User.js

- Why it happened: The user document was returned with its password field.

- Fix: Remove password when the user is converted to JSON.

## Bug 7: Errors leaked stack traces and used wrong status codes

- File: src/middleware/errorHandler.js

- Why it happened: The handler sent the stack trace, and invalid ids or values returned 500.

- Fix: Removed the stack and return 400 or 409 for input errors.

## Warning: duplicate email index

- File: src/models/User.js

- Why it happened: The email index was declared twice (unique: true and schema.index), so Mongoose warned.

- Fix: Removed the extra schema.index line.
