---
description: "Applies to every task in this Salesforce repository: sandbox verification and the production deployment gate."
applyTo: "**"
---

# Salesforce Deployments

Before any `sf project deploy`, validate, quick deploy, or destructive change,
load and follow the [salesforce-deployments skill](../skills/salesforce-deployments/SKILL.md).

- Always verify the resolved target org is a sandbox or scratch org before
  deploying. Default to the user's configured non-production `target-org`;
  target other named sandboxes only when explicitly named for the current task.
- Never deploy, validate, quick deploy, cancel, or run destructive changes in
  any **production** org unless the user explicitly asks for that production
  action in the current request. Production releases go through your CI/CD
  pipeline unless the user explicitly approves a specific local deployment under
  the skill's production checklist.
- Never quick deploy (`sf project deploy quick`) to any org.
- If approval is needed and the user is unavailable, stop and report; never
  fall back to deploying to production.
