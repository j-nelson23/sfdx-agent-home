# Copilot Pull Request Review Instructions

These instructions govern GitHub Copilot's pull request reviews for this
Salesforce repository. They are review criteria, not an agent or skill workflow.

## Review scope and feedback

- Review the PR diff against its base for introduced defects, regressions, and
  violations of the policies below. Do not flag unrelated pre-existing issues.
- Provide actionable comments tied to changed code, explaining the concrete
  impact. Avoid speculative findings and cosmetic refactoring suggestions.
- Do not call out misspellings, grammar, naming typos, or cosmetic whitespace
  unless they affect compilation, execution, metadata references, integrations,
  or other functional behavior. Do not suggest renaming working API identifiers
  merely to correct spelling.

## Profile permissions

- All new permissions must be granted through permission sets, with limited
  exceptions that may receive permission grants: the standard **System
  Administrator** profile (`force-app/main/default/profiles/Admin.profile-meta.xml`)
  and any explicitly designated QA/admin profile configured by the org. Custom
  profiles with "Admin" in their names do not automatically qualify.
- Flag any new access granted on a minimal/blank base profile.
- For new fields, flag missing field access on the System Administrator profile
  (edit access, or read access for non-editable fields such as formulas).
- Access meant for all standard users belongs in the org's shared/baseline
  permission sets (for shared FLS, LWC/Aura `@AuraEnabled` controllers, and
  Flows) rather than new feature-specific permission sets created only to grant
  controller class access. Also flag new admin permission sets created solely
  for editing custom metadata (only System Administrators edit custom metadata
  records).
- Flag new or increased object access and field-level security (FLS) on any
  other profile. This includes object create/read/edit/delete/view-all/modify-all
  and other object access flags, plus field read/edit access.
- Flag other new profile permission grants, such as Apex class access,
  Visualforce page access, and system permissions, outside that exception.
  Recommend permission sets instead.
- Allow permission removals and reductions on every profile. Do not flag
  unchanged legacy grants, XML reordering, or entries with only disabled flags.
- Compare effective access against the PR base: a newly enabled grant or a
  `false`-to-`true` access flag is an increase. For mixed changes, report only
  prohibited increases, not permitted removals.

## Production Flow deployments

- Deploying Flows to production as **Draft** (`<status>Draft</status>`) is allowed.
  Do not flag Draft status as a defect or require activation merely because the
  target is production.
- Activation is a separate rollout decision. Flag a missing activation only when
  explicit PR requirements require the new version to run immediately.
- Still review Draft Flows for functional defects, broken references, missing
  dependencies, fault handling, and bulk/governor-limit risks.
- Flag unintended changes to the currently active version or activation state,
  not the intentional deployment of a new Draft version.

## Apex tests

- When the repository has a centralized test data factory, Apex tests should
  use it for test-data creation, including `@TestSetup`.
- Flag newly introduced inline test-record construction or competing factories
  when a centralized factory exists. Recommend reusing or extending the
  centralized factory when a scenario is unsupported. Direct construction
  inside the factory itself is allowed.
- Exception: a feature-specific factory may hold that feature's specialized test
  data (for example in-memory custom metadata), provided it builds standard
  records through the centralized factory rather than duplicating them.
- Tests may customize factory-returned records and persist those changes.
- Review changed tests for meaningful assertions and relevant happy-path, bulk,
  edge-case, regression, security, and async coverage. Flag reliance on org
  business data or new `SeeAllData=true` used to bypass factory support.
- Check appropriate `Test.startTest()` / `Test.stopTest()` use for async behavior.

## New field descriptions

- Every new field must have a meaningful, non-empty `<description>` in its field
  metadata explaining its purpose. A label, help text, or placeholder alone does
  not satisfy this requirement.
- Flag missing, blank, or placeholder descriptions on fields introduced by the PR,
  whether in separate field files or embedded in object metadata.
- Do not flag pre-existing fields with missing descriptions unless the PR
  introduces them as new fields.
- New fields should also have help text (`<inlineHelpText>`) and a description
  that includes the issue/ticket key. Flag these as suggestions, not defects.

## Flows and validation rules

- New or changed Create/Update elements in Flows need a fault path that logs to
  the org's error logging object or calls a logging subflow. Flag missing fault
  paths.
- New Flows should be added to the org's shared Flow execution permission set
  (when used).
- New validation rules need a bypass (preferably a custom permission) and a
  prescriptive error message. Flag hard-coded record or user IDs.

## Salesforce correctness

- Check bulk safety for up to 200 trigger records, SOQL/DML in loops, per-record
  async jobs, governor limits, recursion, and unnecessary updates.
- Apex in this repository defaults to `without sharing` and system-context
  execution (no `WITH USER_MODE`, `WITH SECURITY_ENFORCED`,
  `AccessLevel.USER_MODE`, `Security.stripInaccessible`, or manual CRUD/FLS
  checks; use `WITH SYSTEM_MODE` / `AccessLevel.SYSTEM_MODE` when specifying an
  explicit access mode). Do not flag `without sharing` or omitted CRUD/FLS
  checks as defects; flag `with sharing` or user-mode enforcement introduced
  without an explicit requirement to enforce running-user permissions. When
  running-user permissions *are* explicitly required, verify both sharing
  declarations and explicit CRUD/FLS enforcement.
- Flag swallowed errors, ignored partial-DML failures, unmocked test callouts,
  hard-coded record IDs, and broken metadata dependencies.
- For LWC, check server-side validation, side-effect-free cacheable reads,
  actionable error states, and accessibility regressions.
- Prefer existing handlers, selectors, services, and Salesforce-native patterns.
  Do not demand new frameworks or abstractions solely as a stylistic preference.
- Do not claim tests passed or coverage was measured without supporting evidence.
