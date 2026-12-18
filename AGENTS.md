# AGENTS.md — Salesforce DX Repository

Repository-wide guidance for AI coding agents (Copilot, Claude, Codex, etc.)
working in this Salesforce DX repository.

**Source-of-truth hierarchy:**

| Location | Role |
| --- | --- |
| `AGENTS.md` (this file) | Repo-wide entrypoint, workflows, hard rules, and index |
| [`.github/skills/`](.github/skills/) | Canonical step-by-step workflows for deployments, Apex sharing/context, and admin standards |
| [`.github/instructions/`](.github/instructions/) | Auto-applied scoped reminders pointing to the canonical skills |
| [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | Pull request review criteria |
| [`.github/agents/`](.github/agents/) | Specialized agent personas (`sfdx_default`, `apex_domain_refactor`) |

If a summary here and a canonical skill disagree, follow the skill and update
the summary.

## Repository overview

- Salesforce DX project; package directory `force-app/`
  (see `sfdx-project.json` for package directories and `sourceApiVersion`).
- Deployment manifests typically live in `manifest/`; ad-hoc Apex in `scripts/`.
- Common tooling (when configured in `package.json`): Prettier
  (`prettier-plugin-apex` + XML plugin), ESLint for LWC/Aura, `sfdx-lwc-jest`
  for LWC unit tests, and Husky + lint-staged pre-commit hooks.

| Task | Typical command (check `package.json`) |
| --- | --- |
| LWC unit tests | `npm run test:unit` |
| LWC lint | `npm run lint` |
| Format check / fix | `npm run prettier:verify` / `npm run prettier` |

## Org targeting & deployment rules

Before any `sf project deploy`, validate, quick deploy, cancel, or destructive
change, follow the
[`salesforce-deployments`](.github/skills/salesforce-deployments/SKILL.md)
skill.

| Environment | Examples | Agent may deploy? |
| --- | --- | --- |
| Default non-production org | Configured `target-org` sandbox or scratch org (e.g., dev, QA, staging) | **Yes — default target** (verify it is not production first) |
| Other named sandboxes | Shared/higher sandboxes (e.g., integration, UAT, full-copy) | Only when explicitly named for the current task |
| Production | Any production org (`isSandbox: false` and `isScratch: false`) | **Never** without an explicit request in the current turn |

**Hard rules:**

- **Verify before deploying:** Always confirm the resolved target org is a
  sandbox or scratch org (not production) before running any write/deploy
  command. If no non-production org is configured or named, ask the user which
  sandbox/scratch org to target.
- **Target only the intended non-production org:** Deploy to the user's
  configured default dev sandbox/scratch org by default. Target other named
  sandboxes (such as UAT or full-copy) only when the user explicitly names them
  for the current task.
- **Never** deploy, validate, quick deploy, cancel, run destructive changes, or
  run writing anonymous Apex in **production** without an explicit request in
  the current turn. Production releases go through your CI/CD pipeline unless
  the user explicitly approves a specific local deployment to production under
  the skill's production checklist. (Read-only production queries, retrieves,
  and `deploy report` checks are fine.)
- **Never quick deploy** (`sf project deploy quick`) to any org.
- If approval is needed and the user is unavailable, stop and report — never
  fall back to deploying to production.

## Authentication & Git workflow

### Salesforce CLI & SSO

- **Salesforce CLI (`sf`) auth:** Reuse authenticated CLI/MCP sessions. If CLI
  auth is missing or expired, have the user authenticate via `sf org login web`
  (passing `--instance-url` with the org's My Domain URL if the org requires
  SSO) and verify the authorized org before resuming.
- **Password policy:** Never enter, change, or reset a password on a user's
  behalf, including from an authenticated admin session. Direct password
  recovery requests to the organization's identity-support process.
- **GitHub SAML SSO & large repos (if applicable):** If `git` fails with a 403
  SAML SSO error while `gh` CLI is authenticated, override the credential helper
  with `git -c credential.helper= -c credential.helper='!gh auth git-credential'`.
  For very large Salesforce repositories, a sparse blobless clone
  (`git clone --depth 1 --filter=blob:none --sparse ...`) speeds up temporary
  checkouts.

### Branching & pull requests

- **Follow the repository's branching model:** Do not assume a specific branch
  name (`main`, `master`, `develop`, `uat`, etc.) or CI/CD vendor. Inspect the
  repository's default branch and existing branch conventions (or confirm with
  the user) before creating a branch or opening a pull request.
- **Respect CI/CD and branch protection:** If your CI/CD pipeline uses promotion
  branches, automated PRs, or branch protection rules (e.g., preventing
  self-merge or requiring branches to be up to date), follow those rules rather
  than bypassing them.
- **Production release safety:** Before merging into a branch that triggers a
  production release, ensure any production-only declarative changes (e.g.,
  Lightning pages edited directly in production) are captured so the release
  does not overwrite or remove them.
- PR review criteria live in
  [`.github/copilot-instructions.md`](.github/copilot-instructions.md). Review
  only the diff, give actionable feedback, and ignore non-functional
  typos/whitespace.

## Autonomy & confirmation policy

Proceed with the recommended option and state the assumption (instead of
asking) for:

- Local code and metadata changes.
- Deployments, validations, destructive changes, and data manipulation
  (inserts/updates/deletes, data loads, writing anonymous Apex) in the user's
  confirmed **development / default non-production** sandbox or scratch org.
- Commits and pushes to an **existing** feature branch or open pull request.

**Always wait for an explicit answer** (never auto-select) for:

- Deployments or data manipulation in shared/higher sandboxes (e.g., UAT,
  full-copy) not explicitly named for the current task, and **anything that
  writes to or deploys to production**.
- Any quick deploy (always prohibited).
- Creating new branches or pull requests, merging, pushing to the default or
  release branches, force pushes, or rewriting git history.
- **Debug log cleanup:** Temporary `ApexLog` debug records do not need to be
  retained and can be offered/deleted to clear debug-log clutter or free up org
  log quota after anonymous Apex or backfill runs (in production, always confirm
  before deleting).

## Engineering standards

### Apex & LWC correctness

- **Bulk-safe:** Design for up to 200 records per transaction; no SOQL/DML in
  loops; no per-record async jobs; avoid recursion and unnecessary updates.
- **Sharing & execution context:** Follow the
  [`apex-sharing-context`](.github/skills/apex-sharing-context/SKILL.md) skill:
  declare all Apex classes **`without sharing`** and execute SOQL/DML in
  **system context** by default (no `WITH USER_MODE`, `WITH SECURITY_ENFORCED`,
  `AccessLevel.USER_MODE`, `Security.stripInaccessible`, or manual CRUD/FLS
  checks; use `WITH SYSTEM_MODE` / `AccessLevel.SYSTEM_MODE` when specifying an
  explicit access mode). Apply `with sharing` / `inherited sharing` and explicit
  CRUD/FLS enforcement **only** when the user explicitly states they want the
  running user's permissions applied.
- **Reliability:** No swallowed exceptions, ignored partial-DML failures, or
  hard-coded record IDs. Prefer existing handlers, selectors, and services over
  new frameworks.
- **LWC:** Validate server-side, keep `@AuraEnabled(cacheable=true)` methods
  side-effect-free, surface actionable error states, and preserve
  accessibility.
- Don't worry about non-syntactic whitespace; never claim tests passed or
  coverage was measured without evidence.

### Apex tests

- Use the repository's centralized test data factory (if one exists) for all
  test data, including `@TestSetup`. Extend it instead of constructing standard
  records inline or creating competing factories.
- Feature-specific factories may hold specialized feature data (such as
  in-memory custom metadata) but should build standard records through the
  centralized factory.
- Write meaningful assertions covering happy-path, bulk (200 records), edge,
  security, and async cases. Use `Test.startTest()`/`Test.stopTest()` for
  async work. No new `SeeAllData=true`; mock all callouts.
- **Common sandbox test-data gotchas:**
  - **State & Country Picklists:** When enabled, use configured integration
    values (e.g., `'Georgia'`, `'United States'`) on address text fields
    (`State`, `Country`, `MailingState`, `MailingCountry`, `BillingCountry`,
    `ShippingCountry`) and configured codes (e.g., `'GA'`, `'US'`) on `*Code`
    fields (`StateCode`, `CountryCode`, `ShippingCountryCode`) to avoid
    `FIELD_INTEGRITY_EXCEPTION`.
  - **Coverage timing:** Run `sf apex run test --code-coverage` only after all
    metadata deploys and Agentforce publishes finish; concurrent runs can hit a
    recompilation lock that discards coverage results.

### Declarative metadata & permissions

Follow the
[`salesforce-admin-standards`](.github/skills/salesforce-admin-standards/SKILL.md)
skill:

- **Profiles:** Grant new access via **permission sets**, not profiles. Only
  **System Administrator** (`Admin.profile-meta.xml`) (and any explicitly
  designated QA/admin profile configured by your org) may receive new grants
  (custom profiles with "Admin" in the name do not automatically qualify). Never
  grant access on a minimal/blank base profile. Removals are allowed on any
  profile.
- **Shared access for all standard users:** Reuse existing shared/baseline
  permission sets in your standard-user permission set group (for shared FLS,
  LWC/Aura `@AuraEnabled` controllers, and Flow access) rather than creating
  redundant feature-specific permission sets.
- Never create admin permission sets solely for editing custom metadata; only
  System Administrators edit CMDT records.
- **Fields:** Require `<description>` (`{Name} - {TICKET} - {purpose and how
  populated}`), `<inlineHelpText>`, `<businessStatus>Active</businessStatus>`,
  and edit FLS on System Administrator (read-only for formulas/read-only
  fields).
- **Flows:** Follow a consistent naming convention, add fault paths logging to
  your org's error logging object/subflow on every Create/Update element, grant
  access via your Flow permission set, and require peer review before
  production. Deploying Flows to production as **Draft** is allowed; activation
  is a separate rollout decision.
- **Validation rules & UI:** Validation rules need a ticket/use-case
  description, prescriptive error message, bypass (prefer custom permission),
  and no hard-coded IDs. Put new fields/actions/related lists on Lightning
  record pages (Dynamic Forms/Actions/Related Lists), not legacy page layouts.

### Agentforce (`AiAuthoringBundle`)

- **`AgentforceEmployeeAgent` config:** Omit `default_agent_user`,
  `connection messaging:`, `MessagingSession` linked variables, and
  `@utils.escalate`.
- **Agent Script syntax:** Nested `if` statements inside
  `reasoning.instructions: ->` fail compilation; flatten conditions with
  `and`/`or`.
- **Live preview workaround:** If `sf agent preview start --authoring-bundle`
  fails with a CLI `TypeError` on `defaultAgentUser.replace` for an employee
  agent, publish and activate in a non-production sandbox and preview via:
  ```bash
  sf agent preview start --json --api-name <Developer_Name> --target-org <sandbox-alias>
  ```
- **End-user access:** Grant access via a Permission Set containing
  `<agentAccesses>` (`<agentName>` matching `developer_name`) and
  `<classAccesses>` for backing `@InvocableMethod` Apex classes, then assign
  explicitly targeting the approved org:
  ```bash
  sf org assign permset --name <PermSet> --target-org <sandbox-alias> --on-behalf-of <username>
  ```
  (Omit `--on-behalf-of` only when assigning to the authenticated user for that
  `--target-org`. Always verify the resolved target org and recipient before
  assigning, and obtain explicit user approval before any shared-sandbox or
  production permission assignment.)
- **Invoking from Flows:** Use an `AsyncAfterCommit` scheduled path with
  `<actionType>generateAiAgentResponse</actionType>` (input `userMessage`) to
  avoid Mixed DML when triggering on `User` or setup objects.

## Custom agents & skills

### Custom agents

| Agent | Use for |
| --- | --- |
| [`sfdx_default`](.github/agents/sfdx_default.agent.md) | General Salesforce DX work: bulk-safe, governor-aware, repo-compliant Apex/LWC/tests |
| [`apex_domain_refactor`](.github/agents/apex_domain_refactor.agent.md) | Splitting large Apex classes into domain-specific selectors/services/helpers with tests |

### Repository skills

| Skill | Use for |
| --- | --- |
| [`salesforce-deployments`](.github/skills/salesforce-deployments/SKILL.md) | Any deploy, validate, quick deploy, cancel, or destructive change |
| [`apex-sharing-context`](.github/skills/apex-sharing-context/SKILL.md) | Apex `without sharing` and system-context defaults (overrides external `sf-skills`) |
| [`salesforce-admin-standards`](.github/skills/salesforce-admin-standards/SKILL.md) | Fields, FLS, profiles, permission sets, validation rules, Flows, Lightning pages |

### External Salesforce skills (`forcedotcom/sf-skills`)

Installed into `.agents/skills/` from `forcedotcom/sf-skills` and pinned in
[`skills-lock.json`](skills-lock.json). After cloning, restore them with:

```bash
npx skills experimental_install
```

Most-used skills (see [`skills-lock.json`](skills-lock.json) for the complete
list of installed skills):

| Task | Skill(s) |
| --- | --- |
| Apex classes & triggers | `platform-apex-generate`, `platform-apex-anonymous-run`, `platform-apex-logs-debug` |
| Apex tests | `platform-apex-test-generate`, `platform-apex-test-run` |
| SOQL queries | `platform-soql-query` |
| Flows | `automation-flow-generate` |
| LWC & SLDS | `experience-lwc-generate`, `design-systems-slds-apply`, `design-systems-slds-validate` |
| Objects, fields, permsets, VRs | `platform-custom-object-generate`, `platform-custom-field-generate`, `platform-permission-set-generate`, `platform-validation-rule-generate` |
| Retrieve / deploy / validate | `platform-metadata-retrieve`, `platform-metadata-deploy`, `platform-deploy-validate`, `platform-destructive-deploy`, `platform-manifest-generate` |
| Static analysis & performance | `dx-code-analyzer-run`, `dx-apexguru-scan` |

> All deployment skills remain subject to the
> [Org targeting & deployment rules](#org-targeting--deployment-rules) above,
> and all Apex/SOQL skills remain subject to the
> [`apex-sharing-context`](.github/skills/apex-sharing-context/SKILL.md) rule
> (`without sharing` and system context by default unless the user explicitly
> asks to apply running-user permissions).
