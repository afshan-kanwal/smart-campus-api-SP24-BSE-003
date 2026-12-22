# Fixes

## Bug 1: Syntax error in request model
- File: src/models/ServiceRequest.js
- Why it happened: There was no comma after the priority field, which stopped the app from starting.
- Fix: I put the missing comma in.

## Bug 2: Any user passed the admin check
- File: src/middleware/auth.js
- Why it happened: The check used = instead of ===, so it assigned a value and was always true.
- Fix: I replaced = with === so the role is really compared.

## Bug 3: Students could read other students' requests
- File: src/routes/requests.js
- Why it happened: Opening a request by id never checked who owned it.
- Fix: Only the owner or an admin can see it now; others get 403.

## Bug 4: Statistics counted closed requests
- File: src/routes/requests.js
- Why it happened: Only Resolved was left out, so Closed requests still counted as unresolved.
- Fix: The count now includes just Submitted, Assigned and In Progress.

## Bug 5: Status steps could be skipped
- File: src/utils/workflow.js
- Why it happened: The function accepted any later status.
- Fix: A request can now move only to the next status.

## Bug 6: Password hash sent in responses
- File: src/models/User.js
- Why it happened: The whole user record, including the password hash, was sent back.
- Fix: The password is now removed when the user is turned into JSON.

## Bug 7: Errors leaked stack traces and used wrong status codes
- File: src/middleware/errorHandler.js
- Why it happened: Error responses showed the stack trace, and bad input returned 500.
- Fix: I removed the stack trace and return 400 or 409 for input errors.

## Warning: duplicate email index
- File: src/models/User.js
- Why it happened: The email index was declared twice, so Mongoose showed a warning.
- Fix: I removed the extra index and kept the unique one.

