---
name: salesforce-deployments
description: "Use before running any sf project deploy, validate, quick, cancel, or destructive change against a Salesforce org. Enforces org-agnostic sandbox verification, the production approval gate, and the CI/CD release path. TRIGGER when deploying, validating, or releasing metadata, or when a task mentions deploying to a sandbox, scratch org, or production."
---

# Salesforce Deployments

Production releases use your team's CI/CD pipeline by default. A local
deployment skips the pipeline's review, validation, and release tracking and
requires explicit approval for that specific deployment.

## Environment targeting

| Environment | Examples | Agent may deploy? |
| --- | --- | --- |
| Default non-production org | Configured `target-org` sandbox or scratch org (e.g., dev, QA, staging) | **Yes — default target** (after verifying it is not production) |
| Other named sandboxes | Shared or higher sandboxes (e.g., integration, UAT, full-copy) | Only when the user explicitly names that org for the current task |
| Production | Any production org (`isSandbox: false` and `isScratch: false`) | **Never without an explicit request** (see below) |

## Authentication (CLI)

Follow the authentication rules in [AGENTS.md](../../../AGENTS.md):

- **Salesforce CLI (`sf`) auth:** Reuse authenticated CLI/MCP sessions. If a CLI
  org authorization is missing or expired, have the user authenticate via:
  ```bash
  sf org login web --alias <org-alias>
  ```
  (passing `--instance-url https://<my-domain>--<sandbox>.sandbox.my.salesforce.com`
  or the org's My Domain URL when SSO is required) and verify the authorized org
  before retrying.
- **Password policy:** Never enter, change, or reset a password on a user's
  behalf, including from an authenticated admin session. Direct password
  recovery requests to the organization's identity-support process.

## Rules

1. **Always verify the target org is non-production.** Before any deploy,
   validate, destructive change, or writing anonymous Apex, verify the resolved
   org via `sf org display --target-org <alias> --json` (or `sf config get target-org`)
   and confirm it is a sandbox or scratch org — never assume an alias or default
   `target-org` is safe without checking.
2. **Default to the configured non-production org.** When the user asks to
   "deploy" without naming an org, use their configured default non-production
   sandbox or scratch org. If no default non-production org is configured (or if
   the default points to production), stop and ask which sandbox/scratch org to
   target. Deploy to other named sandboxes (e.g., UAT, full-copy) only when the
   user explicitly names them for the current task — earlier tasks don't count.
3. **Production is strictly gated.** Never run any command that targets a
   production org unless the user explicitly asks for that production action in
   the current request. This covers `sf project deploy start`,
   `deploy validate`, `deploy quick`, `deploy cancel`, destructive changes, and
   anonymous Apex that writes data. Wanting a change in production ("I want this
   change") is not a request to deploy it; the change ships through the CI/CD
   pipeline.
4. **Never quick deploy.** Don't run `sf project deploy quick` against any org,
   even after a successful validation.
5. **No fallback to production.** If the user is unavailable or doesn't answer,
   don't deploy to production. Stop and report what's ready, with a prepared
   command, for them to approve.
6. **Read-only production access is fine.** Retrieves, SOQL queries, and
   `deploy report` on existing jobs don't change the org and don't need approval.
7. **Local production deployment exception.** Use a pull request and your CI/CD
   pipeline unless the user explicitly requests a local deploy to production in
   the current request. For example, "Deploy `ApexClass:Example` directly to
   production from my local workspace" authorizes `sf project deploy start` for
   that component only. Follow the production checklist below. Urgency,
   validation approval, and prior deployments do not authorize a local deploy.

## Before deploying to a sandbox

- Retrieve the org's current copy of each component you're about to deploy and
  diff it against your local copy. If the org has newer changes from someone
  else, merge them first instead of overwriting.
- Run the smallest test set that covers the change, and include every test
  class needed to meet per-class coverage (e.g., 75% per class).
- Run standalone `--code-coverage` test runs only after all metadata deploys
  and Agentforce publishes have finished; running them concurrently can hit an
  org recompilation lock that discards coverage results.
- Report the deploy ID, status, and test results.

## Production approval checklist (only when explicitly requested)

1. Confirm the exact components, the target production org, and that the user
   explicitly approved this specific production action in the current turn.
2. Prefer a validation the user can review over a direct deploy, and still never
   quick deploy it.
3. Report the job ID and results, and remind the user that the repository's
   release branch and CI/CD pipeline must reflect what was deployed.
