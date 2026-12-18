---
name: salesforce-admin-standards
description: "Use when creating or changing declarative Salesforce metadata in this repository: custom fields, field deprecation, field-level security, profiles, permission sets, validation rules, Flows, Lightning record pages, objects, or metadata cleanup. Encodes Salesforce Admin Standards (naming, descriptions, FLS, fault paths, page layout rules)."
---

# Salesforce Admin Standards

If your team maintains an internal admin standards wiki/doc, treat it as the
source of truth and keep this skill aligned with it.

Wherever a standard asks for "your name", use the contributor's
`git config user.name`. "Ticket" means the issue/ticket key for the current work
(e.g. `PROJ-230`).

## Fields

### New fields

- **Description** (`<description>`): `{Name} - {TICKET} - {what the field is
  for} {how it is populated}`. Example: `Jane Doe - PROJ-230 - 18-character
  parent account ID for matching and data loads. Formula: CASESAFEID(ParentId).`
- **Help text** (`<inlineHelpText>`): explain the field's purpose to the user.
- **Field usage**: `<businessStatus>Active</businessStatus>`.
- **Field-level security**:
  - **System Administrator** (`profiles/Admin.profile-meta.xml`) (and any
    explicitly designated QA/admin profile configured by your org) gets edit
    access to every new field. Formula, roll-up, auto-number and other read-only
    fields can't be editable, so grant read access only.
  - **Never** grant any access on a minimal/blank base profile.
  - All other access (internal profiles, integration users) follows the ticket's
    requirements and is granted through **permission sets**, not profiles.
    Access for **all standard users** belongs in your org's shared FLS
    permission set (typically part of your standard-user permission set group).

### Deprecating a field

1. **Label**: prepend `Deprecated - ` (e.g. `Deprecated - Segment`).
2. **Description**: prepend `Deprecated on {M/D/YY} - {TICKET} - ` to the
   existing description.
3. **Field usage**: `<businessStatus>DeprecateCandidate</businessStatus>`.
4. **Follow-up deletion ticket**, linked to the deprecation ticket:
   - Summary: `Field Deletion - {Field API Name} - {date + 60 days}`
   - Description: `**Background** - In {TICKET}, {Field API Name} was
     deprecated. This follow up ticket was created to delete the field on or
     after {date + 60 days}.`

## Profiles

- Don't create profiles or grant new access on profiles other than System
  Administrator (and any explicitly designated QA/admin profile); use permission
  sets.
- If a new profile is explicitly required:
  - Employee profile name: `{Company} {Department}` (e.g. `Sales`, `Support`).
  - Integration profile name: `API Integration {App Name}`; always clone your
    minimal/blank base profile and add login IP ranges.
  - Description: `{Name} - {TICKET} - {purpose}`.

## Permission sets

- **Label** conventions:

  | Type   | Pattern                                  | Example                                          |
  | ------ | ---------------------------------------- | ------------------------------------------------ |
  | Object | `Object \| Field \| CRED \| Description` | `Opportunity \| Vertical \| RE`                  |
  | App    | `App \| Description`                     | `App \| Asset Management`                        |
  | System | `Sys \| Name of System Permission`       | `Sys \| Create and Customize Reports`            |
  | API    | `API \| Description`                     | `API \| Event Monitoring Integration`            |
  | Tool   | `{Tool} \| Description`                  | `Analytics \| Admin`                             |

- **Description**: `{Name} - {TICKET} - {purpose}` (e.g. `Jane Doe - PROJ-1234 -
  Edit access to Opportunity Vertical field.`).
- Prefer adding to an existing shared/baseline permission set over creating a
  new one:
  - All standard users, field access → your org's shared FLS permission set.
  - All standard users, Apex controller access for LWC/Aura → your org's shared
    LWC Apex access permission set.
  - New Flows → your org's shared Flow execution permission set (see Flows).

## Validation rules

All validation rules must be reviewed and tested before production.

- **Name**: object, trigger/field and short description, e.g.
  `Opp_Stage1_ExitCriteria`.
- **Description**: ticket key and the business use case.
- **Error message**: prescriptive — say what's wrong and how to fix it.
- **Bypass**: every rule needs a way to exempt specific users. Prefer a custom
  permission (`$Permission.{Name}`). Don't hard-code record IDs, user IDs, or
  new profile-name checks.
- **Disable switch**: if your org supports disabling a rule without deactivating
  it (e.g. via Custom Settings or Custom Metadata), follow that mechanism; ask
  the user if the ticket doesn't specify one.

## Flows

- **Label**: `{Object} | {Type} - {BS/AS} - {Create / Update / Create/Update / Delete} - {Short description of entry criteria}`
  - Types: `RT` record-triggered, `SF` screen, `ST` scheduled, `PE` platform
    event, `AL` autolaunched.
  - Examples: `Opportunity | RT - BS - Update - Opp Stage ISCHANGED()`,
    `Opportunity | SF - Stage Checklist`,
    `Opportunity | AL - BS - Update - Close Date Stamp`.
- **Description**: what the flow does, the objects it touches, where it's
  invoked from, and the ticket. For changes to an existing flow, add a new line
  with the date and ticket.
- **Element names**:
  - Variables: `varB_` Boolean, `varD_` Date, `varDT_` DateTime, `forB_`
    Boolean formula, `recChoice_` record choice set, `picChoice_` picklist
    choice set. Give each variable a description.
  - Data elements: `Create/Get/Update/Delete {Object}` (e.g. `Get Quotes`).
  - Decisions: a question (`Ready to Close the Opportunity?`) with answer
    outcomes (`Close Deal`, `Keep Deal Open`).
  - Assignments: `Set {Field} to {value}` or `Set {Object} Fields`.
  - Loops: `Loop Through {Object}`; sorts: `Sort {Object}`; filters:
    `Filter for {Filter Types}`.
- **Fault paths**: every Create and Update element needs a fault path that
  creates an error log record in your org's error logging object (e.g.
  `Error_Log__c`) or calls a logging subflow, capturing:
  - Element label `Create Error Log`
  - Short description of what process failed
  - Full error message (`{!$Flow.FaultMessage}`)
  - Origin / Flow name
  - Triggering record ID (`{!$Record.Id}`)
- **Access**: add every new flow to your org's shared Flow execution permission
  set (when used).
- **Review**: new or changed automations should be peer-reviewed by a designated
  automation/admin reviewer before production.
- Flows may still be deployed to production as Draft (see AGENTS.md).

## Lightning record pages

- **Assignment**: one Lightning page per record type. With no record types,
  one page assigned as **Org Default**; with record types, assign by **App,
  Record Type and Profile**.
- **Template**: `Header and Right Sidebar` (or your org's standard template).
  - Header: Highlights Panel, alerts/banners (if applicable), Path.
  - Left: Tabs — Details (default), Related, Activity, then process-specific
    tabs (e.g. Approvals).
  - Right: Dynamic Related List - Single components.
- **Highlights Panel**: Dynamic Actions, ordered by process and frequency.
- **Details tab**: Field Sections (Dynamic Forms) placed on the Lightning page
  (not legacy page layouts), labelled by business process, 2 columns, aligned
  horizontally. Don't mix Field Sections with Record Details on the same page;
  it can break the New button.
- **Related lists**: Dynamic Related List - Single (Related List - Single where
  unsupported), type List, business-process label. Avoid Related List Quick
  Links, which depends on the legacy page layout.
- **Activity**: Activities component with tabbed view.
- **Launching flows**: a Custom Action that passes `recordId`, or the Flow
  component on the page passing `recordId`.
- **Page layouts are legacy**: don't add fields, related lists or actions to
  page layouts to display them; put them on the Lightning page.

## Objects

Apply the field and permission rules above to each custom object's fields and
access.

## Unused metadata

Metadata inactive for more than 60 days should be deleted. Use the field
deprecation process above for fields; deletions go through a PR and the normal
CI/CD pipeline.
