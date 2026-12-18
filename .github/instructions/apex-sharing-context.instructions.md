---
description: "Use when creating, modifying, or refactoring Apex in this Salesforce repository: enforces without sharing and system-context execution by default."
applyTo: "**/*.cls,**/*.trigger,**/*.apex"
---

# Apex Sharing & System Context

When creating, modifying, or refactoring Apex, load and follow the
[apex-sharing-context skill](../skills/apex-sharing-context/SKILL.md).

- Declare Apex classes **`without sharing`** by default (do not default to
  `with sharing` or `inherited sharing`).
- Run SOQL and DML in **system context** by default: do not add `WITH USER_MODE`,
  `WITH SECURITY_ENFORCED`, `AccessLevel.USER_MODE`, `Security.stripInaccessible`,
  or manual CRUD/FLS checks. Use `WITH SYSTEM_MODE` / `AccessLevel.SYSTEM_MODE`
  when specifying an explicit access mode.
- Apply `with sharing` / `inherited sharing` and explicit CRUD/FLS enforcement
  **only** when the user explicitly states they want the running user's
  permissions applied.
- This repository rule overrides the `with sharing` / `USER_MODE` defaults in
  external `forcedotcom/sf-skills` (e.g., `platform-apex-generate`).
