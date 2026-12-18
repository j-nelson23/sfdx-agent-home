# Salesforce DX Agentic Starter Kit

A ready-to-use, org-agnostic collection of AI coding agent instructions, custom
agent personas, scoped guidelines, reusable skills, and pull-request review
criteria for any Salesforce DX (`force-app/`) repository. Compatible with GitHub
Copilot, Claude Code, Codex, and other `AGENTS.md`-aware coding agents.

## What's Included

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Repo-wide entrypoint, workflows, production safety gates, and standards index |
| `.github/copilot-instructions.md` | Pull request review criteria (permissions, Draft Flows, tests, field descriptions, Salesforce correctness) |
| `.github/agents/sfdx_default.agent.md` | General Salesforce DX coding agent (bulk-safe, governor-aware Apex/LWC/tests) |
| `.github/agents/apex_domain_refactor.agent.md` | Refactoring agent for splitting large Apex classes into selectors, services, and helpers |
| `.github/instructions/*.instructions.md` | Auto-applied file-scoped reminders pointing to the canonical skills |
| `.github/skills/salesforce-deployments/SKILL.md` | Org-agnostic sandbox deployment rules, strict production approval gate, and CI/CD release path |
| `.github/skills/apex-sharing-context/SKILL.md` | Default Apex sharing & execution context policy (`without sharing` + system context unless user-mode is requested) |
| `.github/skills/salesforce-admin-standards/SKILL.md` | Declarative metadata standards (fields, FLS, profiles, permission sets, validation rules, Flows, Lightning pages) |
| `skills-lock.json` | Optional lockfile pinning public `forcedotcom/sf-skills` external skills |

## Quick Start

1. **Copy into your Salesforce DX repository root:**
   Copy `AGENTS.md`, `.github/`, and (optionally) `skills-lock.json` into the
   root of your SFDX repo. The kit works out of the box with no required
   find-and-replace.
2. **Optional — tailor to your org:**
   If you want to pin org-specific conventions, you can optionally customize:
   - **Sandbox aliases & branching model** in `AGENTS.md` and
     `.github/skills/salesforce-deployments/SKILL.md` (defaults work with any
     sandbox/scratch-org naming and any Git branching strategy while keeping
     production safeguards enforced)
   - **Test data factory name**, **shared permission sets**, **error logging
     object/subflow**, and **internal admin standards URL** in `AGENTS.md`,
     `.github/copilot-instructions.md`, and
     `.github/skills/salesforce-admin-standards/SKILL.md`
3. **Adjust the Apex sharing default (optional):**
   The included `apex-sharing-context` skill defaults to `without sharing` and
   system-context execution unless running-user permissions are explicitly
   requested. If your org prefers `with sharing` / `USER_MODE` by default,
   update or remove `.github/skills/apex-sharing-context/` and
   `.github/instructions/apex-sharing-context.instructions.md`.
4. **Install external Salesforce skills (optional):**
   If you want the pinned `forcedotcom/sf-skills` skill pack in `.agents/skills/`:
   ```bash
   npx skills experimental_install
   ```
