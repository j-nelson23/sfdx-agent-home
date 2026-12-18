---
name: salesforce-deployments
description: "Use before running any sf project deploy, validate, quick, cancel, or destructive change against a Salesforce org. Guides agents through sandbox verification by org ID, the production approval gate, and the CI/CD release path. TRIGGER when deploying, validating, or releasing metadata, or when a task mentions deploying to a sandbox, scratch org, or production."
---

# Salesforce Deployments

Production releases use your team's CI/CD pipeline by default. A local
deployment skips the pipeline's review, validation, and release tracking and
requires explicit approval for that specific deployment.

## Environment targeting

**Approved implicit non-production org ID:** unset (ask for a named target).

- Use the target named for this task. Without one, `sf config get target-org`
  only identifies a candidate. Require its verified ID to match the approved
  implicit ID above. If unset, absent or mismatched, stop and ask. Shared or
  higher environments such as UAT and full-copy always require explicit naming,
  even if configured as the CLI default or mistakenly listed above.
- Resolve the candidate with `sf org list --all --json`. Identify a single
  connected org and username. Independently query the live org with
  `sf data query --target-org <username> --query "SELECT Id, IsSandbox FROM Organization" --json`.
  Compare the returned ID with the resolved org ID and intended target using
  consistent 18-character IDs. Verify scratch orgs against a matching active
  scratch entry; otherwise require `IsSandbox = true` for sandbox operations.
- If identity, type or authorization is missing, ambiguous or contradictory,
  stop. Treat a non-sandbox without verified scratch status as production for
  approval purposes. Never infer type from an alias. For confirmed production,
  require the production rules below; never promote an implicit target.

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

1. **Verify identity and environment** using the steps above before every write,
   validation or cancellation, including destructive changes and anonymous Apex.
2. **Bind the operation** to the verified username with `--target-org`. Never
   silently switch targets. Repeat verification if the identity changes.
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
