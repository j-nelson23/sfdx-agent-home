---
name: apex-sharing-context
description: "Use when creating, editing, refactoring, or reviewing any Apex class, trigger, or SOQL/DML in this Salesforce repository. Enforces the repository default of `without sharing` and system-context execution unless the user explicitly asks to apply the running user's permissions."
---

# Apex Sharing & System Context

## Default Rule

All Apex in this repository must be declared **`without sharing`** and execute
in **system context** unless the user explicitly states in the current request
that they want the running user's permissions applied.

This repository standard **overrides** upstream defaults in external
`forcedotcom/sf-skills` (such as `platform-apex-generate`, `platform-soql-query`,
and `platform-apex-test-generate`) that recommend `with sharing`,
`WITH USER_MODE`, or `AccessLevel.USER_MODE`.

## Requirements (Default — System Context)

1. **Class sharing declaration:**
   - Declare all top-level Apex classes as `without sharing` (services, trigger
     handlers, selectors, `@AuraEnabled` controllers, `@InvocableMethod`
     actions, batch/queueable/schedulable classes, REST resources, helpers).
   - Do **not** use `with sharing` or `inherited sharing` by default.
   - Omit sharing keywords only where Apex does not use them (for example,
     interfaces, exception classes, or `@isTest` classes).
2. **SOQL & DML execution context:**
   - Run SOQL and DML in **system context** by default.
   - Do **not** add `WITH USER_MODE`, `WITH SECURITY_ENFORCED`,
     `AccessLevel.USER_MODE`, `Security.stripInaccessible`, or manual
     `Schema.sObjectType` / `Schema.DescribeFieldResult` CRUD/FLS checks unless
     explicitly requested.
   - When specifying an explicit access mode on SOQL or `Database` DML methods
     (or when required by API version behavior), use `WITH SYSTEM_MODE` and
     `AccessLevel.SYSTEM_MODE`.
3. **What still applies in system context:**
   - Bulk-safe design (up to 200 records, no SOQL/DML in loops).
   - Server-side input validation and business-rule enforcement.
   - SOQL injection prevention (use bind variables; escape dynamic SOQL inputs
     with `String.escapeSingleQuotes`).
   - Safe error handling (do not leak secrets or sensitive internals to end
     users).

## Exception: Explicit Running-User Permissions

Apply user-context enforcement **only** when the user explicitly requests that
the Apex enforce the running user's sharing or object/field permissions:

- Use `with sharing` (or `inherited sharing` for shared selectors/helpers when
  appropriate).
- Enforce CRUD/FLS explicitly (`WITH USER_MODE`, `AccessLevel.USER_MODE`,
  `Security.stripInaccessible`, or explicit describe checks), since sharing
  declarations alone do not enforce CRUD/FLS.
- Document in the class or PR why running-user permissions are enforced.
