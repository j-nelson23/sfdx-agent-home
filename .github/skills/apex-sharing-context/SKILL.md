---
name: apex-sharing-context
description: "Use when creating, editing, refactoring or reviewing Apex, triggers, SOQL or DML. Choose access by entry point and preserve existing authorization during refactors."
---

# Apex sharing and data access

Trace callers before choosing an execution context. This policy takes precedence
over external skill defaults. If the intended audience is unclear, ask before
granting broader access.

## New code

- For user-facing entry points (including LWC/Aura controllers, REST resources
  and user-invoked Flow actions), declare classes `with sharing`. Use
  `inherited sharing` for helpers only when they should honor the caller's
  sharing context. Check every caller, including asynchronous paths.
- Sharing controls records, not object or field permissions. Use
  `WITH USER_MODE` for SOQL and `as user` or `AccessLevel.USER_MODE` for DML.
  Handle access failures explicitly. If partial results are required, enforce
  sharing and CRUD, use `Security.stripInaccessible` and operate only on the
  sanitized records. Never retry denied operations in system mode.
- For triggers, jobs and automation, identify the business operation and actor.
  A background job is not itself authorization to elevate. Document why any
  privileged access is necessary, who may invoke it and which records and
  fields it covers. Check authorization before crossing that boundary. Isolate
  `without sharing` or system-mode operations to the smallest necessary scope.
- Validate inputs server-side, bind query values and allowlist dynamic identifiers.
  Keep queries and DML outside loops and avoid sensitive details in errors.

## Refactoring and review

Preserve effective record access and CRUD/FLS behavior, including when moving
queries into selectors. Report any existing policy gap separately; do not change
access as a side effect of extraction. Require an explicit requirement for an
access change. Test both allowed and denied reads and writes with representative
users. Use `System.runAs` to select the user, not as a substitute for enforcing
CRUD/FLS in the operation. Assert denied writes leave records unchanged.
