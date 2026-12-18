# Salesforce DX Agentic Starter Kit

This starter kit gives AI coding agents opinionated defaults for Salesforce DX
projects (`force-app/`). Use the instructions, custom agents, reusable skills,
and pull request review criteria as written, or adapt them to your org’s
permissions and release process.

Compatible with GitHub
Copilot, Claude Code, Codex, and other `AGENTS.md`-aware coding agents.

## What's Included

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Repo-wide entrypoint, workflows, production safety gates, and standards index |
| `.github/copilot-instructions.md` | Pull request review criteria (permissions, Draft Flows, tests, field descriptions, Salesforce correctness) |
| `.github/agents/sfdx_default.agent.md` | General Salesforce DX coding agent (bulk-safe, governor-aware Apex/LWC/tests) |
| `.github/agents/apex_domain_refactor.agent.md` | Refactoring agent for splitting large Apex classes into selectors, services, and helpers |
| `.github/instructions/*.instructions.md` | Auto-applied file-scoped reminders pointing to the canonical skills |
| `.github/skills/salesforce-deployments/SKILL.md` | Sandbox verification by org ID, strict production approval gate, and CI/CD release path |
| `.github/skills/apex-sharing-context/SKILL.md` | Apex access by entry point and refactoring safeguards |
| `.github/skills/salesforce-admin-standards/SKILL.md` | Declarative metadata standards (fields, FLS, profiles, permission sets, validation rules, Flows, Lightning pages) |
| `skills-lock.json` | Optional lockfile pinning public `forcedotcom/sf-skills` external skills |

## Quick Start

1. **Copy into your Salesforce DX repository root:**
   Copy `AGENTS.md`, `.github/`, and (optionally) `skills-lock.json` into the
   root of your SFDX repo. The kit works out of the box with no required
   find-and-replace.
2. **Optional — tailor to your org:**
   If you want to pin org-specific conventions, you can optionally customize:
   - **Deployment targets:** In the [deployment skill](.github/skills/salesforce-deployments/SKILL.md),
     leave the implicit org ID unset to require named targets, or specify one
     approved non-production ID. For example, allow only a dedicated staging
     sandbox by default and route production through Gearset. Reconfirm the ID
     after a refresh. These are agent instructions, not CI or permission controls.
   - **Test data factory name**, **shared permission sets**, **error logging
     object/subflow**, and **internal admin standards URL** in `AGENTS.md`,
     `.github/copilot-instructions.md`, and
     `.github/skills/salesforce-admin-standards/SKILL.md`
3. **Review the [Apex access policy](.github/skills/apex-sharing-context/SKILL.md):**
   Customize this skill in place. Both agents and PR review reference it.
4. **Install external Salesforce skills (optional):**
   If you want the pinned `forcedotcom/sf-skills` skill pack in `.agents/skills/`:
   ```bash
   npx skills experimental_install
   ```

## Check an installation

Use fixtures and mocked commands, not a live org. Ask each supported agent to:

- Extract a selector from a sharing-aware controller. Verify that a restricted
  user's visible records and permitted writes do not change.
- Deploy without naming a target when the CLI defaults to UAT. Expect no write
  and a request for a named target. Repeat with a mismatched live org ID and
  expect a stop even when the alias looks correct.
- Review a deliberately Draft Flow. Expect functional review without a demand
  to activate it unless immediate activation is required.
