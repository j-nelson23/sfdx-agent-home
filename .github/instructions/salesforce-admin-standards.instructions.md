---
description: "Use when creating or modifying declarative metadata in this Salesforce repository (fields, profiles, permission sets, validation rules, Flows, Lightning pages, layouts, objects)."
applyTo: "force-app/main/default/objects/**,force-app/main/default/profiles/**,force-app/main/default/permissionsets/**,force-app/main/default/permissionsetgroups/**,force-app/main/default/flows/**,force-app/main/default/flexipages/**,force-app/main/default/layouts/**"
---

# Salesforce Admin Standards

When creating or changing declarative metadata, load and follow the
[salesforce-admin-standards skill](../skills/salesforce-admin-standards/SKILL.md).

- New fields: description `{Name} - {TICKET} - {purpose and how populated}`,
  help text, `<businessStatus>Active</businessStatus>`.
- FLS on new fields: edit (read-only for formula/read-only fields) on the
  System Administrator profile (and any explicitly designated QA/admin profile);
  nothing on a minimal/blank base profile; everything else through permission
  sets (your org's shared FLS permission set for all standard users).
- New permission sets: `Type | ...` label convention and
  `{Name} - {TICKET} - {purpose}` description.
- Flows: `{Object} | {Type} - {BS/AS} - {Trigger} - {Entry criteria}` label,
  fault paths that log to your org's error logging object or logging subflow,
  and add new flows to your shared Flow permission set (when used).
- Validation rules: ticket and use case in the description, prescriptive error
  message, custom-permission bypass, no hard-coded IDs.
- Lightning pages over page layouts; deprecate fields with the
  `Deprecated - ` / `DeprecateCandidate` process.
