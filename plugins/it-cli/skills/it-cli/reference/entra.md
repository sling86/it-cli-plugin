# Entra ID (`entra`)

Microsoft Entra ID (Azure AD) identity management — users, groups, licences, roles, sign-ins, security, directory, onboarding, Microsoft 365 service health, message centre.

> Auto-generated reference. Configure: `its entra setup`. For a command you can name, prefer live help `its docs show "entra <resource> <action>" --ai` (always current); to find one, `its docs search "<words>" --ai`. [Index](./index.md)

## health

### `its entra health overview`
Per-service health status across the tenant (Exchange, SharePoint, Teams, etc). The fast 'is it us or Microsoft?' check.
```bash
its entra health overview
its entra health overview --filter status=degradation
```

### `its entra health issues`
Service incidents and advisories. Use --active to hide resolved ones, --service to scope to one service.
Flags: `--service` Filter by exact service name (e.g. Exchange Online) · `--active` Only unresolved issues
```bash
its entra health issues
its entra health issues --active
its entra health issues --service "Exchange Online"
```

## messages

### `its entra messages`
Message-centre posts — planned changes, new features, action-required items. Use --days to show only recent posts.
Flags: `--days` Only posts modified in the last N days
```bash
its entra messages
its entra messages --days 30
its entra messages list --days 30
```

## users

### `its entra users`
List users from the Entra ID directory. Defaults to first 50 — use --all to page through every user, --filter for OData expressions, or --domain for a quick UPN-suffix match.
Flags: `--top` Number of results (max 100) · `--all` Fetch all results (overrides --top) · `--filter` OData filter expression · `--search` Fuzzy substring match across displayName, mail, and UPN (Graph $search) · `--enabled` Only show enabled accounts · `--domain` Filter by UPN domain (e.g. example.com) — server-side endsWith match
```bash
its entra users
its entra users --all
its entra users --enabled
its entra users --domain example.com
its entra users --search smith
its entra users --fields displayName,upn,jobTitle
```

### `its entra users update <id>`
Update user properties. Use named flags for common fields, --set k=v,k=v for any other Graph user property.
Flags: `--displayName` Display name · `--jobTitle` Job title · `--department` Department · `--company` Company name · `--office` Office location · `--phone` Mobile phone · `--business-phone` Business (desk) phone — replaces the current number; Graph holds at most one · `--employeeId` Employee ID (PeopleHR EmployeeId) · `--streetAddress` Street address · `--city` City · `--state` State/county · `--postalCode` Postal code · `--country` Country · `--usage` Usage location (e.g. GB) · `--manager` Set manager (UPN or GUID) · `--clear-manager` Remove the manager assignment (top of org) · `--set` Freeform Graph property passthrough, comma-separated key=value pairs (e.g. --set extensionAttribute1=foo,givenName=Bar)
```bash
its entra users update jane.smith@example.com --jobTitle "Finance Manager" --department Finance --confirm
its entra users update jane.smith@example.com --manager john.doe@example.com --confirm
its entra users update jane.smith@example.com --set extensionAttribute13=Leaver --confirm
its entra users update jane.smith@example.com --department "Marketing" --confirm
its entra users update jane.smith@example.com --manager boss@example.com --confirm
its entra users update jane.smith@example.com --set "officeLocation=London,jobTitle=Lead" --confirm
```

### `its entra users photo <user>`
Download a user's profile photo (JPEG/PNG) to --out, default <user>.jpg. Says so plainly when no photo is set.
Flags: `--out` File to write
```bash
its entra users photo jane.smith@example.com --out jane.jpg
```

### `its entra users set-photo <user>`
Upload a user's profile photo from a JPEG or PNG file (max 4 MB). Replaces any existing photo; reads it back to confirm.
Flags: `--file` JPEG or PNG to upload
```bash
its entra users set-photo jane.smith@example.com --file jane.jpg --confirm
```

### `its entra users search <query>`
Fuzzy substring search across displayName, mail, UPN, jobTitle, department. Server-side startsWith for fast filtering — best for partial-name lookups.
```bash
its entra users search "jane"
its entra users search "marketing"
```

### `its entra users get <id>`
Full user profile — display fields, manager, sign-in state, employee metadata, on-prem sync flag, business phones, additional mail aliases.
```bash
its entra users get jane.smith@example.com
its entra users get 8d3b9c8f-...-aaa
```

### `its entra users groups <id>`
All groups the user is a direct member of — security, M365, distribution, mail-enabled. Doesn't expand transitive (parent-of-parent) membership; use `users transitive-groups` for that.
```bash
its entra users groups jane.smith@example.com
```

### `its entra users chain <id>`
Follow manager pointers up the org tree and render the chain. Useful for access-request escalation — stops at no-manager or a cycle.
Flags: `--depth` Maximum manager depth to follow (default 10)
```bash
its entra users chain jane.smith@example.com
```

### `its entra users licences <id>`
Per-SKU licence assignments with service-plan level detail — which SKUs the user has, plus which features are enabled or disabled inside each.
```bash
its entra users licences jane.smith@example.com
```

### `its entra users invite`
Send a B2B guest invitation to an external user. Send an invitation; the recipient takes the action.
Flags: `--email` External email address (required) · `--name` Display name (defaults to email prefix) · `--redirect` Post-redemption redirect URL · `--message` Custom invitation message body · `--no-email` Create guest without sending the invitation email · `--usage` ISO country code — also sets usageLocation on the created user
```bash
its entra users invite --email contractor@partner.com --name "Alex Cole" --confirm
its entra users invite --email contractor@partner.com --name "Alex Cole" --no-email --confirm
its entra users invite contractor@vendor.com --redirect "https://myapps.microsoft.com" --confirm
its entra users invite contractor@vendor.com --no-email --redirect "https://myapps.microsoft.com" --confirm
```

### `its entra users create`
Create a new user. Idempotent on duplicate names — use update/edit to mutate an existing record.
Flags: `--displayName` Display name · `--upn` User principal name · `--password` Initial password (prefer --password-file) · `--password-file` Read the initial password from a file · `--jobTitle` Job title · `--department` Department · `--company` Company name · `--office` Office location · `--usage` Usage location (e.g. GB)
```bash
its entra users create --displayName "Jane Smith" --upn jane.smith@example.com --department Finance --confirm
its entra users create --upn jane.smith@example.com --displayName "Jane Smith" --password "TempP@ss!" --confirm
its entra users create --upn jane.smith@example.com --displayName "Jane Smith" --password "TempP@ss!" --json --confirm
```

### `its entra users enable <id>`
Enable a user account. Switch to active state. Idempotent.
```bash
its entra users enable jane.smith@example.com --confirm
its entra users enable jane.smith@example.com --json --confirm
```

### `its entra users bootstrap-admin <id>`
Macro: create a TAP for the user, then optionally exclude them from CA policies that would block initial sign-in (e.g. phishing-resistant MFA admin policy). Emits a checklist with re-inclusion reminders.
Flags: `--ttl` TAP lifetime (e.g. 1h, 4h, 1d). Default 1h · `--one-time` TAP usable only once · `--no-tap` Skip TAP creation (only run policy exclusions) · `--exclude-policies` Comma-separated CA policy IDs or displayNames to exclude the user from. Default empty — pass the Microsoft-managed phishing-resistant admin policy ID if you need it. · `--dry-run` Print actions without applying
```bash
its entra users bootstrap-admin jane.smith@example.com --dry-run
its entra users bootstrap-admin jane.smith@example.com --ttl 60 --one-time --confirm
its entra users bootstrap-admin newadmin@example.com --confirm
its entra users bootstrap-admin newadmin@example.com --json --confirm
```

### `its entra users stale`
Find users with no recent successful sign-in — candidates for offboarding/clean-up. Defaults to enabled accounts with `lastSuccessfulSignInDateTime` older than 90 days; pass --days, --include-disabled, --include-guests to widen.
Flags: `--days` Threshold — flag accounts with no successful sign-in within this many days (default 90) · `--include-disabled` Include accounts where accountEnabled is false (default: only enabled) · `--include-guests` Include guest (#EXT#) accounts (default: only members) · `--include-never` Also flag accounts that have never had a successful sign-in (lastSuccessfulSignInDateTime is null) · `--top` Page size for the underlying Graph query (default 999) · `--all` Fetch every user (paginates) instead of capping at --top
```bash
its entra users stale
its entra users stale --days 180
its entra users stale --include-disabled
```

### `its entra users disable <id>`
Disable a user account (requires --confirm). Pass --revoke-sessions to also invalidate refresh tokens and session cookies. Revocation can take a few minutes to reach every app.
Flags: `--confirm` Confirm the disable · `--revoke-sessions` Also call /revokeSignInSessions to invalidate refresh tokens and session cookies
```bash
its entra users disable jane.smith@example.com --confirm
its entra users disable jane.smith@example.com --revoke-sessions --confirm
```

### `its entra users revoke-sessions <id>`
Revoke sign-in sessions for a user (POST /users/{id}/revokeSignInSessions) without disabling the account. Revocation can take a few minutes to reach every app.
Flags: `--confirm` Confirm the revoke
```bash
its entra users revoke-sessions jane.smith@example.com --confirm
its entra users revoke-sessions jane.smith@example.com
```

### `its entra users set-password <id>`
Set a user's password (requires --confirm). The calling principal needs Password Administrator / User Administrator — app-only User.ReadWrite.All returns 403. Add --force-change to require a reset at next sign-in.
Flags: `--password` New password (prefer --password-file) · `--password-file` Read the new password from a file · `--force-change` Force a password change at next sign-in · `--confirm` Confirm the password set
```bash
its entra users set-password jane.smith@example.com --password '<generated>' --force-change --confirm
```

### `its entra users delete <id>`
Soft-delete a user (requires --confirm). Recoverable for 30 days via directory/deletedItems.
Flags: `--confirm` Confirm the deletion
```bash
its entra users delete jane.smith@example.com
its entra users delete jane.smith@example.com --confirm
```

### `its entra users transfer <id>`
Internal transfer (Company A→B): rename UPN + swap primary SMTP (optionally keep old as alias) + set company / department / manager in one pass. Requires --confirm. Cloud-only accounts (proxyAddresses must be Entra-writable).
Flags: `--new-upn` New userPrincipalName (also becomes primary SMTP) · `--new-company` New companyName · `--new-department` New department · `--new-manager` New manager (UPN or GUID) · `--keep-old-smtp-as-alias` Keep the old primary SMTP as a secondary alias · `--confirm` Confirm the transfer
```bash
its entra users transfer jane.smith@example.com --new-upn jane.smith@newco.example.com --new-company NewCo --keep-old-smtp-as-alias --confirm
```

### `its entra users reinstate <id>`
Reverse a recent offboarding (requires --confirm): re-enable the account, optionally reset the password, and replay the directory audit log from the last N minutes to re-add removed group memberships. Licence removals are reported (re-assign manually).
Flags: `--from-audit-minutes` Audit window to replay group re-adds from (default 60) · `--password` Also set a new password (prefer --password-file) · `--password-file` Read the new password from a file · `--force-change` Force password change at next sign-in (with --password) · `--confirm` Confirm the reinstate
```bash
its entra users reinstate jane.smith@example.com --from-audit-minutes 120 --confirm
```

## groups

### `its entra groups`
List Entra ID groups. Use --dynamic to narrow to dynamic-membership groups via server-side $filter (auto-fetches all pages).
Flags: `--top` Number of results · `--all` Fetch all results (overrides --top) · `--filter` OData filter expression · `--dynamic` Only dynamic-membership groups. Server-side $filter (groupTypes/any(t:t eq 'DynamicMembership')); auto-fetches all pages so the result is the true tenant count.
```bash
its entra groups --top 200
its entra groups --filter "startswith(displayName,'IT')"
its entra groups --top 200 --watch
```

### `its entra groups search <query>`
Search groups by name. Substring match across the most relevant fields; case-insensitive.
```bash
its entra groups search "all staff"
```

### `its entra groups get <group_id>`
Get group details. Pass the id (or any natural identifier) as the positional arg.
```bash
its entra groups get <group-id>
```

### `its entra groups members <group_id>`
List members of a group. Pass --include-sps (or --all) to also surface service principals, nested groups, and devices — useful for groups like 'Fabric Admin API Service Principals' that the user-only view shows as empty.
Flags: `--include-sps` Include service principals + non-user members (SPs, nested groups, devices) · `--all` Alias for --include-sps
```bash
its entra groups members <group-id>
its entra groups members <group-id> --all
```

### `its entra groups create`
Create a group: a security group (default) or a Microsoft 365 group (--type m365: shared mailbox, calendar and Teams-capable). Optionally set owners at creation. Idempotent on duplicate names — use update/edit to mutate an existing record.
Flags: `--type <security|m365>` security (default) or m365 · `--owner` Owner(s) — UPN or GUID, comma-separated · `--displayName` Group display name · `--description` Group description · `--mail` Mail-enabled
```bash
its entra groups create --displayName "IT Admins" --description "IT team" --confirm
its entra groups create --displayName "All Staff" --mail --confirm
its entra groups create --displayName "Marketing" --confirm
its entra groups create --displayName "Marketing" --json --confirm
```

### `its entra groups owners <group_id>`
List a group's owners.

### `its entra groups add-owner <group_id>`
Make a user an owner of a group. Reads the owners back to confirm.
Flags: `--user` User UPN or GUID
```bash
its entra groups add-owner <group-id> --user jane.smith@example.com --confirm
```

### `its entra groups remove-owner <group_id>`
Take a user off the owners of a group. Reads the owners back to confirm.
Flags: `--user` User UPN or GUID
```bash
its entra groups remove-owner <group-id> --user jane.smith@example.com --confirm
```

### `its entra groups add-member <group_id>`
Add a user to a group. Refuses dynamic-membership groups — Graph accepts the call but the dynamic engine immediately overrides. Also refuses if the candidate is disabled / a leaver / has an active namesake (lesson 326 — Adam picked the wrong Steve/Colette/Nick). Pass --force to override either guard.
Flags: `--user` User ID or UPN to add · `--device` Device to add instead of a user: exact name, directory object id or deviceId · `--force` Override the dynamic-group guard AND the leaver / disabled / namesake guard · `--skip-leaver-check` Skip just the leaver/disabled/namesake guard (still enforces the dynamic-group guard)
```bash
its entra groups add-member 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --user jane.smith@example.com --confirm
its entra groups add-member <group-id> --user jane.smith@example.com --confirm
its entra groups add-member <group-id> --user jane.smith@example.com --json --confirm
```

### `its entra groups remove-member <group_id>`
Remove a user from a group (requires --confirm). Refuses dynamic-membership groups; pass --force to override.
Flags: `--user` User ID or UPN to remove · `--device` Device to remove instead of a user: exact name, directory object id or deviceId · `--confirm` Confirm the removal · `--force` Override the dynamic-group guard
```bash
its entra groups remove-member 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --user jane.smith@example.com --confirm
its entra groups remove-member <group-id> --user jane.smith@example.com --confirm
```

### `its entra groups edit-rule <group_id>`
Edit a dynamic group's membershipRule. --add-upn appends an OR exception (grants a user who doesn't match the rule); --remove-upn strips one; --set-rule replaces the whole rule. add/remove never drop existing members. --confirm required; without it, prints the current→new diff
Flags: `--add-upn` Append `or (user.userPrincipalName -eq "<upn>")` to the rule · `--remove-upn` Strip the OR exception for this UPN from the rule · `--set-rule` Replace the ENTIRE membershipRule (re-evaluates the whole group) · `--confirm` Apply the change · `--force` Skip the --add-upn existence check (allow a UPN that doesn't resolve)
```bash
its entra groups edit-rule 8f1c2d3e-... --add-upn jane.smith@example.com --confirm
its entra groups edit-rule 8f1c2d3e-... --remove-upn jane.smith@example.com --confirm
```

### `its entra groups make-dynamic <group_id>`
Convert a static (assigned) group to dynamic membership. Once the rule runs, Entra REMOVES every current member the rule does not match — so without --confirm this only previews. --paused converts with evaluation held (membershipRuleProcessingState=Paused); resume later with --resume. Keeps Unified (M365) type.
Flags: `--rule` The membershipRule, e.g. (user.department -eq "Sales") · `--paused` Convert with rule evaluation paused · `--resume` Turn rule evaluation On for an already-dynamic group · `--confirm` Apply the change
```bash
its entra groups make-dynamic 8f1c2d3e-... --rule '(user.department -eq "Sales")'
its entra groups make-dynamic 8f1c2d3e-... --rule '(user.department -eq "Sales")' --paused --confirm
```

### `its entra groups audit-rules [group_id]`
Scan dynamic groups' membershipRules for dead user exceptions — hardcoded userPrincipalName/objectId/mail clauses whose account no longer exists (missing) or is disabled (a leaver still pinned). Pass a group ID to scan one; default scans all dynamic groups. --all also lists the OK refs.
Flags: `--all` Include refs that resolve OK, not just dead/disabled

## licences

### `its entra licences`
List all subscribed SKUs/licences. Available column gets a ⚠ marker when fewer than 10% of seats remain (or none) — useful for catching exhaustion before the next assign request fails.
```bash
its entra licences
its entra licences --filter available=0
its entra licences --watch
```

### `its entra licences assign <user_id>`
Assign one or more licences to a user. Pass --sku as a comma-separated list to assign several atomically in a single Graph call (parallel single-assigns trip 409 Directory_ConcurrencyViolation). Idempotent.
Flags: `--sku` SKU GUID, part number (ENTERPRISEPACK) or friendly name ("Office 365 E3") — comma-separate several
```bash
its entra licences assign jane@x.com --sku ENTERPRISEPACK --confirm
its entra licences assign jane@x.com --sku SPE_E3,EMS,POWER_BI_PRO --confirm
its entra licences assign jane.smith@example.com --sku SPB --confirm
its entra licences assign jane.smith@example.com --sku SPB,ENTERPRISEPACK --confirm
```

### `its entra licences remove <user_id>`
Remove a licence from a user (requires --confirm). Permanent — use --confirm.
Flags: `--sku` SKU GUID, part number (ENTERPRISEPACK) or friendly name ("Office 365 E3") · `--confirm` Confirm the removal
```bash
its entra licences remove jane.smith@example.com --sku ENTERPRISEPACK --confirm
its entra users licences jane.smith@example.com
its entra licences remove jane.smith@example.com --sku SPB --confirm
its entra onboarding convert-mailbox jane.smith@example.com --confirm
```

### `its entra licences user <user_id>`
How one user got each licence: assigned directly or by a group (and which group), its state, and any licence assigned more than once. Needed before removing a licence: a group-assigned one cannot be removed from the user, only by changing the group.

### `its entra licences users <sku>`
List users assigned a specific licence SKU, named by GUID, part number or friendly name. List by resource membership; use --json for the raw shape.
```bash
its entra licences users SPB
```

### `its entra licences unlicensed`
Find enabled users with no licence assignments. Read-only — useful for billing audits.
```bash
its entra licences unlicensed
```

### `its entra licences audit`
Licence usage report with availability and over-allocation warnings.
```bash
its entra licences audit
```

### `its entra licences waste`
Find disabled accounts with reclaimable licences. Read-only — useful for finding reclaimable seats.
Flags: `--sku` Filter to specific SKU ID
```bash
its entra licences waste
```

## roles

### `its entra roles`
List activated directory roles.
```bash
its entra roles
its entra roles --watch
```

### `its entra roles members <role>`
List members of a directory role. Returns direct members; nested groups aren't expanded.
```bash
its entra roles members <role-id>
```

### `its entra roles assign <user>`
Assign a directory role to a user, permanently (always on). For a role they switch on when needed, use `its entra pim assign`. The user can be a UPN, email or ID; the role a display name or ID. --dry-run shows the resolved IDs.
Flags: `--role` Role display name or role definition ID
```bash
its entra roles assign jane.smith@example.com --role "User Administrator" --confirm
its entra roles assign jane.smith@example.com --role "User Administrator" --dry-run
its entra roles assign jane.smith@example.com --role <role-def-id> --confirm
its entra roles assign jane.smith@example.com --role <role-def-id> --json --confirm
```

### `its entra roles remove <user>`
Remove a directory role from a user (requires --confirm, or --dry-run to preview with resolved IDs). The user can be a UPN, email or ID; the role a display name or ID. Permanent.
Flags: `--role` Role display name or role definition ID · `--confirm` Confirm the removal
```bash
its entra roles remove jane.smith@example.com --role "User Administrator" --confirm
its entra roles remove jane.smith@example.com --role <role-def-id> --confirm
```

### `its entra roles assignments`
List all role assignments with role names. Returns the assignment record, not the principal — pair with `users get` for the readable name.
```bash
its entra roles assignments
```

## signin

### `its entra signin`
List recent sign-in logs.
Flags: `--filter` OData filter expression · `--top` Number of results · `--all` Fetch all results (overrides --top) · `--user` Filter by user ID or UPN (auto-detected) · `--app` Filter by app display name · `--failed` Only failed sign-ins (errorCode ne 0) · `--status <success|failure>` Filter by sign-in status (alias for --failed=true when 'failure', --failed=false when 'success') · `--since` Look-back window (e.g. 1h, 6h, 1d, 7d) · `--type <interactive|non-interactive|all>` Which sign-ins: interactive (default), non-interactive (apps and background tokens, beta API) or all · `--device` Find sign-ins from one PC (name, object id or deviceId). Matched client-side, as the server-side filter times out. Uses --user, else the device's registered owner; searches both types over --since (default 7d)
```bash
its entra signin --since 1h
its entra signin --failed --since 24h
its entra signin --user jane.smith@example.com --since 7d
its entra signin --app "Microsoft Teams" --since 1d
```

### `its entra signin summary <user_id>`
Sign-in summary for a user (last sign-in timestamps). Quick one-screen view — designed for dashboards / `--watch`.
```bash
its entra signin summary jane.smith@example.com
its entra signin summary jane.smith@example.com --watch
```

### `its entra signin explain <id>`
Decode a single sign-in event: error code, failureReason, and the CA policies that fired (appliedConditionalAccessPolicies). Pass the sign-in ID from `signin list`.
```bash
its entra signin explain <signin-id>
```

### `its entra signin suspicious`
List sign-ins with risk indicators. Bounded by --since; defaults to last 24h.
Flags: `--days` Look-back period in days · `--since` Look-back window (e.g. 6h, 7d) — same spelling as `signin list --since`
```bash
its entra signin suspicious --days 7
```

## tap

### `its entra tap create <user_id>`
Create a Temporary Access Pass for a user (does not work for B2B guests).
Flags: `--ttl` Lifetime (e.g. 30m, 1h, 8h, 1d). Default 1h · `--one-time` Pass is usable only once · `--start-time` ISO 8601 timestamp for scheduled start (e.g. 2026-04-21T09:00:00Z)
```bash
its entra tap create jane.smith@example.com --ttl 60 --one-time --confirm
its entra tap create jane.smith@example.com --confirm
its entra tap create jane.smith@example.com --ttl 8h --confirm
```

### `its entra tap <user_id>`
List active Temporary Access Passes for a user (codes redacted).
```bash
its entra tap
its entra tap --watch
```

### `its entra tap revoke <user_id> <method_id>`
Revoke a Temporary Access Pass. Reverse an assignment. --confirm where required.
Flags: `--confirm` Confirm revocation
```bash
its entra tap revoke jane.smith@example.com 3f2b1c94-... --confirm
its entra tap list jane.smith@example.com
its entra tap revoke jane.smith@example.com <method-id>
```

## ca

### `its entra ca`
List all Conditional Access policies.
Flags: `--state <enabled|disabled|reportOnly>` Filter by state
```bash
its entra ca
its entra ca --watch
```

### `its entra ca enabled`
List only enabled CA policies. Filters by `state eq 'enabled'`.
```bash
its entra ca enabled
```

### `its entra ca get <id_or_name>`
Show full CA policy JSON by id or displayName. Pass the id (or any natural identifier) as the positional arg.
```bash
its entra ca get <policy-id>
```

### `its entra ca patch <id_or_name>`
Patch a CA policy (state or full JSON body). PATCH semantics — only the supplied fields change.
Flags: `--state <enabled|disabled|reportOnly>` New state · `--body` Raw JSON body to PATCH (overrides --state) — inline or @path/to/file.json · `--dry-run` Print the PATCH request without sending
```bash
its entra ca patch "Block legacy auth" --state enabledForReportingButNotEnforced --dry-run
its entra ca patch "Block legacy auth" --state enabled --confirm
its entra ca patch <policy-id> --state enabled --confirm
its entra ca patch <policy-id> --state enabledForReportingButNotEnforced --confirm
```

### `its entra ca exclude-guests <id_or_name>`
Add 'All guest and external users' to excludeGuestsOrExternalUsers on a policy.
Flags: `--dry-run` Print the PATCH request without sending
```bash
its entra ca exclude-guests "Require compliant device" --dry-run
its entra ca exclude-guests <policy-id> --confirm
its entra ca exclude-guests <policy-id> --json --confirm
```

### `its entra ca create`
Create a Conditional Access policy from a JSON body or file (@path).
Flags: `--body` Inline JSON or @path/to/policy.json — the POST body for the new policy · `--dry-run` Print the POST request without sending
```bash
its entra ca create --body @./policy.json --dry-run
its entra ca create @./policy.json --confirm
its entra ca create @./policy.json --json --confirm
```

### `its entra ca delete <id_or_name>`
Delete a Conditional Access policy by id or displayName. Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record.
Flags: `--dry-run` Print the DELETE request without sending · `--confirm` Confirm deletion
```bash
its entra ca delete "Block legacy auth" --dry-run
its entra ca delete "Block legacy auth" --confirm
```

### `its entra ca exclude-user <id_or_name> <user>`
Add a user to a CA policy's excludeUsers — atomic mutation, no need to rebuild the users object.
Flags: `--dry-run` Print the PATCH request without sending
```bash
its entra ca exclude-user "Require MFA" jane.smith@example.com --confirm
its entra ca exclude-user <policy-id> jane.smith@example.com --confirm
its entra ca exclude-user "Require MFA for admins" jane.smith@example.com --confirm
```

### `its entra ca unexclude-user <id_or_name> <user>`
Remove a user from a CA policy's excludeUsers list. Reverse of `exclude-user`. Idempotent.
Flags: `--dry-run` Print the PATCH request without sending
```bash
its entra ca unexclude-user "Require MFA" jane.smith@example.com --confirm
its entra ca unexclude-user <policy-id> jane.smith@example.com --confirm
its entra ca unexclude-user <policy-id> jane.smith@example.com --json --confirm
```

### `its entra ca why-blocked <user>`
Show which enabled CA policies target a user, plus the grant controls each requires. Resolves group + role membership.
Flags: `--include-disabled` Also evaluate disabled and reportOnly policies
```bash
its entra ca why-blocked jane.smith@example.com
```

### `its entra ca report-only [policy]`
Sign-ins that report-only CA policies WOULD have blocked or interrupted if enforced (results reportOnlyFailure / reportOnlyInterrupted). The dry run before switching a policy on. Optional [policy] narrows to one policy by id or name.
Flags: `--since` Look-back window, e.g. 24h, 7d (sign-in logs keep 30 days) · `--max-pages` Stop after this many 1000-row pages (default 20)
```bash
its entra ca report-only "Block sign-ins from outside allowed countries" --since 7d
```

### `its entra ca named-locations`
List trusted/named locations referenced by CA policies.
```bash
its entra ca named-locations
```

### `its entra ca create-named-location <name>`
Create a Conditional Access named location: an IP range list (--ip, CIDR, comma-separated) or countries (--countries, two-letter codes). Previews without --confirm. Creating one changes nothing until a policy uses it.
Flags: `--ip` IP ranges in CIDR form, comma-separated (e.g. 203.0.113.0/24) · `--countries` Two-letter country codes, comma-separated (e.g. GB,IE) · `--trusted` Mark an IP location as trusted · `--confirm` Create it
```bash
its entra ca create-named-location "Chi office" --ip 203.0.113.0/24 --trusted --confirm
```

### `its entra ca update-named-location <location>`
Edit an existing IP named location: add or remove CIDR ranges (v4 and v6), rename it, or flip trusted. Graph REPLACES ipRanges on PATCH, so this reads the location, merges, and sends the full list. Refuses to remove the last range. Previews the before/after without --confirm; reads back after. Country locations are not supported (recreate them).
Flags: `--add-range` CIDR range(s) to add, comma-separated · `--remove-range` CIDR range(s) to remove, comma-separated · `--name` New display name · `--trusted <on|off>` Mark trusted or not · `--confirm` Apply the change
```bash
its entra ca update-named-location "Chi office" --add-range 198.51.100.0/24 --confirm
```

## authmethods

### `its entra authmethods require-reregister <user_id>`
Make a user register MFA again: deletes ALL their authentication methods except the password (Authenticator, phone, FIDO2, TAP, email, OATH, Windows Hello), then revokes their sign-in sessions. Without --confirm it lists every method that would go. Refuses a break-glass account (ENTRA_BG01_UPN / ENTRA_BG02_UPN must be set) and the account you are signed in as. Reads the methods back afterwards. Falls back to the app for the deletes like `authmethods remove`.
Flags: `--confirm` Actually delete (without it, only a preview)
```bash
its entra authmethods require-reregister jane.smith@example.com
its entra authmethods require-reregister jane.smith@example.com --confirm
```

### `its entra authmethods user <user_id>`
List one user's registered authentication methods (Authenticator, FIDO2, phone, OATH, email, Windows Hello, TAP, password) with the ids `authmethods remove` takes. Always reads live.
```bash
its entra authmethods user jane.smith@example.com
```

### `its entra authmethods remove <user_id>`
Remove one of a user's authentication methods by id (from `authmethods user`). Shows what it would delete unless --confirm is given, then reads the list back. Needs UserAuthenticationMethod.ReadWrite.All: if the signed-in token lacks it (usual — admins get .Read.All) it retries once as the app, which holds it as an app role, and says so in `ranAs`.
Flags: `--method-id` Method id from `authmethods user` · `--confirm` Actually delete (without it, only a preview)
```bash
its entra authmethods remove jane.smith@example.com --method-id 3f2b1c94-...
its entra authmethods remove jane.smith@example.com --method-id 3f2b1c94-... --confirm
```

### `its entra authmethods mfa-state <user_id>`
One user's legacy per-user MFA state (disabled, enabled or enforced) from beta /authentication/requirements, next to whether they have an MFA method registered. This is the old per-user MFA setting, not Conditional Access. Read-only; always live.
```bash
its entra authmethods mfa-state jane.smith@example.com
```

### `its entra authmethods set-mfa-state <user_id>`
Set a user's legacy per-user MFA state: disabled, enabled or enforced (beta, PATCH /authentication/requirements). Previews current → new unless --confirm, then reads back. Needs Policy.ReadWrite.AuthenticationMethod. Setting `enabled` on someone who already has an MFA method becomes `enforced` by itself — that counts as success. Don't set `enforced` for a user with no method registered: they get locked into registration at next sign-in.
Flags: `--state <disabled|enabled|enforced>` New state · `--confirm` Apply the change (without it, only a preview)
```bash
its entra authmethods set-mfa-state jane.smith@example.com --state disabled
its entra authmethods set-mfa-state jane.smith@example.com --state disabled --confirm
```

### `its entra authmethods sspr <user_id>`
One user's self-service password reset (SSPR) status from Graph userRegistrationDetails: registered, enabled by policy, capable, plus MFA readiness and methods. The report can lag up to 36 hours. Needs AuditLog.Read.All. Read-only.
```bash
its entra authmethods sspr jane.smith@example.com
```

### `its entra authmethods report`
Tenant-wide report of which sign-in methods every user has registered (Graph userRegistrationDetails). Answers 'who can still be reached with a text or call?' and 'which admins have no phishing-resistant method (FIDO2, passkey, Windows Hello)?'. Needs AuditLog.Read.All. Read-only.
Flags: `--phone` Only users with a phone method (mobile, alternate mobile or office phone: SMS or voice) · `--no-mfa` Only users with no MFA registered · `--admins` Only users who hold an admin role · `--no-strong` Only users with no phishing-resistant method (FIDO2 key, passkey, Windows Hello for Business)
```bash
its entra authmethods report --phone
its entra authmethods report --admins --no-strong
its entra authmethods report --no-mfa
```

### `its entra authmethods policy`
Fetch the full Authentication Methods Policy — shows which methods (TAP, FIDO2, SMS, etc.) are enabled tenant-wide and any per-method targets.
```bash
its entra authmethods policy
```

### `its entra authmethods get <method>`
Get a single authentication method configuration by id (TemporaryAccessPass, Fido2, Sms, MicrosoftAuthenticator, Email, Voice, X509Certificate, etc.).
```bash
its entra authmethods get TemporaryAccessPass
```

### `its entra authmethods enable <method>`
Enable a method tenant-wide (sets state=enabled on the method configuration). Pass --target <groupId> or --target all-users to scope.
Flags: `--target` Optional include target — group ID or 'all_users'. Adds a default include target if specified. · `--dry-run` Print the PATCH request without sending · `--confirm` Confirm this tenant-wide policy change
```bash
its entra authmethods enable fido2 --confirm
its entra authmethods enable fido2 --target 8f1c2d3e-... --confirm
its entra authmethods enable Fido2
```

### `its entra authmethods disable <method>`
Disable a method tenant-wide (state=disabled). Switch to inactive state. Idempotent.
Flags: `--dry-run` Print the PATCH request without sending · `--confirm` Confirm this tenant-wide policy change
```bash
its entra authmethods disable sms --dry-run
its entra authmethods disable Sms
```

### `its entra authmethods patch <method>`
Patch a method configuration with a custom body (inline or @path/to/file.json).
Flags: `--body` Inline JSON or @path/to/body.json — the PATCH body for the method config · `--dry-run` Print the PATCH request without sending · `--confirm` Confirm this tenant-wide policy change
```bash
its entra authmethods patch fido2 --body @./fido2.json --confirm
its entra authmethods patch TemporaryAccessPass @./tap-policy.json
```

### `its entra authmethods migration`
Show the authentication methods policy migration state (legacy MFA/SSPR method settings → the authentication methods policy), or change it with `migration set pre-migration|migration-in-progress|migration-complete`. SETTING migration-complete turns OFF the legacy MFA and SSPR method settings TENANT-WIDE. Without --confirm a change only previews, then it reads back. Needs Policy.ReadWrite.AuthenticationMethod.
Flags: `--dry-run` Print the PATCH body without sending · `--confirm` Apply this TENANT-WIDE change
```bash
its entra authmethods migration
its entra authmethods migration set migration-complete
its entra authmethods migration set migration-in-progress --confirm
```

### `its entra authmethods campaign`
Show the registration campaign (nudges users to set up Microsoft Authenticator), or change it with `campaign set --state enabled|disabled [--snooze-days 0-14] [--include-group <ids|all_users>]`. Only the fields you give change; the rest is kept. Without --confirm it previews, then reads back. Needs Policy.ReadWrite.AuthenticationMethod.
Flags: `--state <enabled|disabled>` Campaign state · `--snooze-days` Days a user may snooze the nudge (0-14) · `--include-group` Comma-separated group object ids, or all_users, to target (replaces the current targets) · `--dry-run` Print the PATCH body without sending · `--confirm` Apply this TENANT-WIDE change
```bash
its entra authmethods campaign
its entra authmethods campaign set --state enabled --snooze-days 3 --confirm
```

## sspr

### `its entra sspr`
Show who self-service password reset applies to and which methods are on. Read-only: Graph exposes allowedToUseSSPR (authorizationPolicy) and the method configurations, but has no write for SSPR scope (that is in the portal / legacy SSPR settings). Needs Policy.Read.All.
```bash
its entra sspr
```

## consent

### `its entra consent <client_app_id>`
List delegated OAuth2 permission grants for a client app (existing consent).
Flags: `--resource-app-id` Filter by resource appId (default: Microsoft Graph). Use '*' for all.
```bash
its entra consent <app-id>
its entra consent <app-id> --watch
```

### `its entra consent add-scope <client_app_id> <scopes>`
Safely add delegated scope(s) to an app — UNION with existing scope, never replaces.
Flags: `--resource-app-id` Resource appId (default: Microsoft Graph) · `--principal-id` Grant on behalf of a specific user (consentType=Principal). Default: AllPrincipals (tenant-wide) · `--dry-run` Print the request without sending
```bash
its entra consent add-scope 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f User.Read,Mail.Read --dry-run
its entra consent add-scope <app-id> Mail.Read --confirm
its entra consent add-scope <app-id> Mail.Read --json --confirm
```

### `its entra consent remove-scope <client_app_id> <scopes>`
Remove delegated scope(s) from an existing grant — keeps others intact.
Flags: `--resource-app-id` Resource appId (default: Microsoft Graph) · `--principal-id` Per-user grant — default AllPrincipals (tenant-wide) · `--dry-run` Print the request without sending
```bash
its entra consent remove-scope 8f1c2d3e-... Mail.Read --dry-run
its entra consent remove-scope <app-id> Mail.Read --confirm
its entra consent remove-scope <app-id> Mail.Read --json --confirm
```

### `its entra consent app-roles <client_app_id>`
List application-permission grants (appRoleAssignments) for a client app.
```bash
its entra consent app-roles <app-id>
```

### `its entra consent app-role-grant <client_app_id> <role>`
Grant an application-permission (app-role) to a client app — equivalent to consenting an Application permission in the portal.
Flags: `--resource-app-id` Resource appId (default: Microsoft Graph) · `--dry-run` Print the request without sending
```bash
its entra consent app-role-grant 8f1c2d3e-... User.Read.All --dry-run
its entra consent app-role-grant <app-id> User.Read.All --confirm
its entra consent app-role-grant <app-id> User.Read.All --json --confirm
```

### `its entra consent app-role-revoke <client_app_id> <assignment_id>`
Revoke an app-role assignment by id. Revokes a previously-granted app-role grant. Permanent.
Flags: `--resource-app-id` Resource appId (default: Microsoft Graph) · `--confirm` Confirm the revoke
```bash
its entra consent app-role-revoke 8f1c2d3e-... 9a8b7c6d-... --confirm
its entra consent app-role-revoke <app-id> <assignment-id>
```

## xtenant

### `its entra xtenant default`
Show the default cross-tenant access policy. Returns the tenant-default policy / record.
```bash
its entra xtenant default
```

### `its entra xtenant trust-mfa <on_off>`
Toggle inboundTrust.isMfaAccepted on the default policy.
Flags: `--dry-run` Print the PATCH without sending
```bash
its entra xtenant trust-mfa on --dry-run
its entra xtenant trust-mfa on --confirm
its entra xtenant trust-mfa on --json --confirm
```

### `its entra xtenant trust-device <on_off>`
Toggle inboundTrust.isCompliantDeviceAccepted on the default policy.
Flags: `--dry-run` Print the PATCH without sending
```bash
its entra xtenant trust-device off --dry-run
its entra xtenant trust-device on --confirm
its entra xtenant trust-device on --json --confirm
```

### `its entra xtenant partners`
List per-partner cross-tenant access overrides. Returns per-partner overrides — use `partner-set` to mutate.
```bash
its entra xtenant partners
```

### `its entra xtenant partner-add <tenant_id>`
Start a per-partner cross-tenant access config. Bootstraps a fresh per-partner override record.
```bash
its entra xtenant partner-add 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --confirm
its entra xtenant list --confirm
its entra xtenant partner-add <partner-tenant-id> --confirm
its entra xtenant partner-add <partner-tenant-id> --json --confirm
```

### `its entra xtenant partner-set <tenant_id>`
Patch a partner cross-tenant access record. Patches an existing partner record.
Flags: `--trust-mfa <on|off>` on or off · `--trust-device <on|off>` on or off · `--trust-haadj <on|off>` on or off (Hybrid Azure AD Joined) · `--dry-run` Print the PATCH without sending
```bash
its entra xtenant partner-set 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --trust-mfa true --dry-run
its entra xtenant partner-set <partner-tenant-id> --trust-mfa on --confirm
its entra xtenant partner-set <partner-tenant-id> --trust-mfa on --json --confirm
```

## audit

### `its entra audit`
List directory audit logs.
Flags: `--filter` OData filter expression · `--top` Number of results · `--all` Fetch all results (overrides --top) · `--category` Filter by category · `--initiated-by` Filter by initiating user ID (GUID) or app ID · `--target` Filter by target resource ID (GUID) · `--activity` Filter by activityDisplayName (exact match, e.g. 'Add member to group') · `--result <success|failure|timeout>` Filter by result
```bash
its entra audit --filter "activityDateTime ge 2024-01-01T00:00:00Z"
its entra audit --target <user-id>
its entra audit --filter "activityDateTime ge 2024-01-01T00:00:00Z" --watch
```

## security

### `its entra security risky`
List risky users from Identity Protection. Returns users with non-none risk score.
```bash
its entra security risky
```

### `its entra security mfa <user_id>`
Check MFA readiness for a user. Returns user's strong-auth methods plus a readiness flag.
```bash
its entra security mfa
```

### `its entra security admin-mfa`
Audit all admin users for MFA readiness. Audit pass — flags any admin without strong MFA.
```bash
its entra security admin-mfa
```

## directory

### `its entra directory org`
Get tenant organisation details. Returns the tenant organisation profile.
```bash
its entra directory org
```

### `its entra directory domains`
List verified domains. Returns verified + provisioning domains.
```bash
its entra directory domains
```

### `its entra directory deleted`
List recently deleted users. Returns soft-deleted users still within the 30-day restore window.
Flags: `--top` Number of results · `--all` Fetch all results (overrides --top)
```bash
its entra directory deleted
```

### `its entra directory tree <user_id>`
Build org tree from a root user (recursive). Recursive — pass --depth to bound the walk.
Flags: `--depth` Max depth (1-5, default 3)
```bash
its entra directory tree
```

### `its entra directory summary`
Aggregate users by company, department, location. Quick one-screen view — designed for dashboards / `--watch`.
```bash
its entra directory summary
its entra directory summary --watch
```

### `its entra directory app-usage`
Licence and app usage summary. Aggregated app + licence usage across the tenant.
```bash
its entra directory app-usage
```

## devices

### `its entra devices join-policy`
Show who may Entra-join devices (tenant-wide device registration policy, beta). To change it use `devices join-policy-set`. Needs Policy.Read.All.
```bash
its entra devices join-policy
```

### `its entra devices join-policy-set`
Change who may Entra-join devices. TENANT-WIDE: it applies to every user in the tenant straight away. Reads the policy, swaps only azureADJoin.allowedToJoin, PUTs it back (beta) and reads it back. Without --confirm it only previews. Needs Policy.ReadWrite.DeviceConfiguration.
Flags: `--azure-ad-join <all|none|selected>` Who may join devices · `--users` With selected: comma-separated user object ids · `--groups` With selected: comma-separated group object ids · `--confirm` Apply this TENANT-WIDE change
```bash
its entra devices join-policy-set --azure-ad-join none
its entra devices join-policy-set --azure-ad-join selected --groups 8f1c2d3e-... --confirm
```

### `its entra devices`
List Entra-registered and Entra-joined devices. Wider than `its intune devices`, which only sees Intune-managed ones — filter with --filter isManaged=false to find registered-but-unenrolled devices. Needs Device.Read.All.
Flags: `--search` Match on display name · `--top` Maximum devices to return (default all)
```bash
its entra devices list
its entra devices list --search -UD
its entra devices list --filter isManaged=false
```

### `its entra devices search <query>`
Search Entra devices by display name. Paginates matching results instead of searching only the first list page.
Flags: `--top` Maximum matches (default all)

### `its entra devices get <device>`
Get one device by directory object id, deviceId, or exact display name. Needs Device.Read.All.
```bash
its entra devices get -UD-MP27XZ31
its entra devices get 12345678-90ab-cdef-1234-567890abcdef
```

### `its entra devices delete <device>`
Delete an Entra device RECORD (not the PC, not its Intune record). Previews without --confirm. Refuses Intune-managed devices unless --force: deleting their Entra record breaks sign-in trust and compliance until the PC re-registers. Checks the record is gone afterwards.
Flags: `--force` Allow deleting the record of an Intune-managed device · `--confirm` Delete the record
```bash
its entra devices delete OLD-PC-01
its entra devices delete OLD-PC-01 --confirm
```

## onboarding

### `its entra onboarding summary <user_id>`
Onboarding snapshot: user profile, licences, groups, manager.
```bash
its entra onboarding summary jane.smith@example.com
its entra onboarding summary jane.smith@example.com --watch
```

### `its entra onboarding copy-groups`
Copy group memberships from one user to another. Idempotent — already-shared groups are skipped.
Flags: `--source` Source user ID or UPN · `--target` Target user ID or UPN
```bash
its entra onboarding copy-groups --source john.doe@example.com --target jane.smith@example.com --confirm
its entra onboarding copy-groups --source peer@example.com --target jane.smith@example.com --confirm
its entra onboarding copy-groups --source peer@example.com --target jane.smith@example.com --json --confirm
```

### `its entra onboarding convert-mailbox <user_id>`
Convert user mailbox to shared (disable + remove licences). Requires --confirm.
Flags: `--confirm` Confirm the conversion
```bash
its entra onboarding convert-mailbox jane.smith@example.com --confirm
```

## offboarding

### `its entra offboarding summary <user_id>`
Offboarding checklist: disable account, list licences and groups to remove.
```bash
its entra offboarding summary jane.smith@example.com
its entra offboarding summary jane.smith@example.com --watch
```

### `its entra offboarding run <user_id>`
Execute offboarding: disable account, revoke licences, remove from groups. Requires --confirm.
Flags: `--confirm` Confirm the offboarding
```bash
its entra offboarding run jane.smith@example.com --confirm
```

## break-glass

### `its entra break-glass audit`
Audit your two break-glass accounts (BG01 password + BG02 FIDO2) — GA role, CA exclusions, sign-in hygiene, password age, FIDO2. Non-zero exit on any gap. Set the UPNs via ENTRA_BG01_UPN / ENTRA_BG02_UPN (or --bg01/--bg02).
Flags: `--bg01` Override BG01 UPN (defaults to ENTRA_BG01_UPN env) · `--bg02` Override BG02 UPN (defaults to ENTRA_BG02_UPN env)
```bash
its entra break-glass audit
```

## whoami

### `its entra whoami show`
Dump the current Entra CLIENT_ID, app display name, Graph app-role assignments (application permissions), delegated scopes, and the live access token's claims. Use before any mutation to check 'will I have permission'
```bash
its entra whoami
```

## doctor

### `its entra doctor`
Parallel health check on tenant — expiring secrets, admin MFA gaps, risky users, licensed-disabled accounts, stale guests.
Flags: `--secret-warn-days` Flag app credentials expiring within this many days (default 60) · `--stale-days` Threshold for stale enabled accounts (default 90)
```bash
its entra doctor
its entra doctor --watch
```

## apps

### `its entra apps register <name>`
Bootstrap a new Entra app registration end-to-end — creates the application, its service principal, and a 12-month client secret. Returns the appId, objectId, SP id, and the plaintext secret (only shown once).
Flags: `--redirect-uri` Web redirect URI. Repeatable — pass multiple --redirect-uri flags or comma-separate. · `--audience <single|multi|consumer|personal>` Sign-in audience · `--secret-name` Display name for the client secret · `--months` Client secret lifetime in months · `--no-secret` Skip generating a client secret · `--cert` Certificate (PEM or DER) to add instead of a secret — implies --no-secret. Only the public part is sent.
```bash
its entra apps register "its CLI" --redirect-uri http://localhost --months 12 --confirm
```

### `its entra apps add-cert <app>`
Add a certificate credential to an app registration WITHOUT dropping the existing ones (Graph replaces the whole keyCredentials list, so this sends existing + new). Refuses a certificate whose thumbprint is already on the app. Reads back and prints the thumbprint and expiry.
Flags: `--cert` Certificate file (PEM or DER). Private key, if present, is never sent. · `--name` Display name for the credential
```bash
its entra apps add-cert its-sp-groups-reader --cert ./its-sp.pem --name its-sp-2026 --confirm
```

### `its entra apps remove-cert <app> <cert>`
Remove one certificate (by keyId or SHA-1 thumbprint) from an app registration. Graph replaces the whole keyCredentials list, so this sends the existing list minus that one. Refuses when it is the app's last credential (no other certificate or client secret). Previews without --confirm; reads back after.
Flags: `--confirm` Remove it
```bash
its entra apps remove-cert its-sp-groups-reader 48F2F8FF9C32A8448E965CE0C3CCBFE609F1EE8A --confirm
```

### `its entra apps remove-password <app> <key_id>`
Remove one client secret (by keyId) from an app registration. Anything still using that secret stops signing in. Refuses when it is the app's last live credential (secret or certificate). Previews without --confirm; reads back after.
Flags: `--confirm` Remove it
```bash
its entra apps remove-password "Entra MCP Server" 4971a5d2-e663-46fd-875f-2c9e2f418d24 --confirm
```

### `its entra apps remove-permission <app> <permissions>`
Remove declared permissions from an app registration's requested list (requiredResourceAccess). The opposite of what `apps apply` adds; it does not touch grants that already exist (see `consent remove-scope` / `consent app-role-revoke`) and warns about them. Previews without --confirm; reads back after.
Flags: `--type <role|scope>` role = application permission, scope = delegated · `--resource-app-id` Resource appId (default: Microsoft Graph) · `--confirm` Remove them
```bash
its entra apps remove-permission c15df88c-3070-4606-a95b-27a871b6a7da Mail.ReadWrite,Mail.Send --type role --confirm
```

### `its entra apps add-password <app>`
Rotate / add a client secret on an existing app registration. The plaintext secretText is only returned once.
Flags: `--name` Display name for the secret · `--months` Lifetime in months
```bash
its entra apps add-password "its CLI" --name 2026-rotation --months 12 --confirm
```

### `its entra apps secrets`
Credential expiry dashboard — every client secret and certificate across all app registrations, with days-left and a status of EXPIRED, expiring (within --warn-days), long-lived (>2y), or ok.
Flags: `--warn-days` Flag credentials expiring within this many days · `--expiring` Only show EXPIRED and expiring credentials

### `its entra apps rotate <app>`
Mint a new client secret on an app registration and store it straight into the OS keychain (--env-key), Bitwarden (--bw), and/or a mode-0600 file (--to-file, for handing straight to `dokploy env set --from-file`). Additive — existing credentials are untouched unless --prune-expired. Output carries a fingerprint, never the secret (unless --include-secrets). Fails closed: if every storage target fails (locked vault, unavailable keychain) the new credential is rolled back and nothing is printed — pass --include-secrets to accept the secret on stderr instead.
Flags: `--name` Display name for the new secret (default its-rotated-YYYY-MM) · `--months` Lifetime in months · `--env-file` Fall back to ~/.its/.env (plaintext, 0600) when the OS keychain and Bitwarden are both unavailable. Opt-in: without it, rotate fails closed rather than silently downgrading where the secret is stored. · `--env-key` Store the secret in the OS keychain under this env var name (must be a known secret key, e.g. CLIENT_SECRET) · `--bw` Upsert a "<app> - <secret name>" login item in the Bitwarden Infrastructure folder · `--to-file` Also write the secret to this path (created 0600 / owner-only) so it can be handed to another command — pairs with `its dokploy env set <app> KEY --from-file <path>`. Delete the file once consumed. · `--prune-expired` Also remove credentials that had already expired before this rotation (prompts per credential unless --confirm) · `--cert` Rotate a CERTIFICATE instead of a secret: add this public certificate file (PEM/DER) next to the existing ones. Needs --confirm; previews without it. No secret is minted, so the sink flags are not used. · `--remove-old` With --cert: a SECOND run, once the new certificate is live on whatever uses it, that removes EVERY other certificate from the app (it refuses unless the --cert one is already on it). Client secrets are untouched. · `--confirm` Skip the interactive confirmation
```bash
its entra apps rotate "its CLI" --env-key CLIENT_SECRET --months 12 --confirm
its entra apps rotate "its CLI" --bw --prune-expired --confirm
its entra apps rotate "Entra MCP" --bw --to-file /dev/shm/sec --confirm
```

### `its entra apps plan`
Diff the apps manifest against live tenant state — read-only. Shows what apply would create or grant (+), change (~), plus warnings (!) and manual steps (✋). Declaration (requiredResourceAccess) and grant (appRoleAssignments / delegated consent) are diffed separately. Manifest resolution: --manifest > ITS_APPS_MANIFEST > manifest/entra-apps.jsonc (cwd-relative).
Flags: `--manifest` Path to the JSONC apps manifest · `--app` Only plan one manifest entry (by name or appId) · `--exit-code` Exit 1 when there is actionable drift (CI guard) · `--changes-only` Hide manual-step and report-only rows — show only actionable changes and warnings
```bash
its entra apps plan
its entra apps plan --exit-code --changes-only
```

### `its entra apps apply`
Execute the manifest plan against the tenant — ADDITIVE ONLY, nothing is ever removed. Per app: create app → create SP → refetch → add owners → one coalesced requiredResourceAccess PATCH → redirect/public-client PATCHes → app-role grants → delegated scope-union grants. Needs Graph permissions Application.ReadWrite.All + AppRoleAssignment.ReadWrite.All + DelegatedPermissionGrant.ReadWrite.All — easiest run as an admin via --auth az, or a delegated admin sign-in (its auth login). Use --dry-run for a write-free preview.
Flags: `--manifest` Path to the JSONC apps manifest · `--app` Only apply one manifest entry (by name or appId) · `--confirm` Skip the interactive confirmation · `--write-appid` After creating an app, insert its appId into the manifest entry (so a re-run cannot create a duplicate)
```bash
its entra apps apply --confirm
```

### `its entra apps permissions <app>`
What an app ACTUALLY holds — declared (requiredResourceAccess) and granted (appRoleAssignments / delegated consent) side by side, with permission GUIDs resolved to names. The two drift independently and in both directions, so neither alone answers "can this app do X?".
```bash
its entra apps permissions 12345678-90ab-cdef-1234-567890abcdef
its entra apps permissions <appId> --filter status~^(granted|declared)-only$
```

### `its entra apps export <appIds>`
Reverse-map live app registrations into manifest fragments — declared permission GUIDs resolve back to value names via each resource SP (unresolved ids stay as raw GUIDs with a note), owners become UPNs, redirect URIs keep their web/publicClient buckets. Paste the output into the manifest's "apps" array. Never dumps the tenant — pass explicit appIds.

### `its entra apps audit`
Security-posture audit across all app registrations — god-apps (app-role grant counts near the ~40-role token roles-claim overflow that broke Intune), expired and long-lived secrets, credential-less and secret-only apps, ownerless apps, stale sign-in activity (beta report, degrades gracefully), and apps missing from the manifest (when one is readable). Unused-grants is out of scope — no per-permission usage signal exists without premium logs.
Flags: `--god-threshold` App-role grant count above which an app is critical · `--stale-days` Days without a sign-in before an app counts as stale · `--max-secret-months` Flag secrets whose lifetime exceeds this many months · `--manifest` Path to the JSONC apps manifest for the not-in-manifest check · `--severity <info|warn|crit>` Only show findings at or above this severity
```bash
its entra apps audit --severity high
```

### `its entra apps usage`
Per-app usage report for one enterprise app (name or appId): who is assigned (users, groups, disabled users; flags assignment not enforced) and sign-ins over --since, split interactive vs non-interactive, with distinct users, active days, per-resource split and weekly counts. The window is cut into 5-day slices fetched in parallel (a single long query times out); a slice that fails is named in the output and the totals are marked INCOMPLETE. TRAPS: (1) BC MCP users sign in through the shared 'Claude AI MCP Client' app, so read the resource split, not the app total. (2) Non-interactive counts are mostly token refreshes: distinct active days is the honest measure of use, not the sign-in count. Needs AuditLog.Read.All and Directory.Read.All.
Flags: `--since` Look-back window (e.g. 7d, 30d)
```bash
its entra apps usage 'Claude AI MCP Client' --since 30d
```

### `its entra apps assignments <app>`
Who is assigned to an enterprise app (users, groups, the role each holds). App is an appId, service principal object id or exact display name; an ambiguous name is an error.
```bash
its entra apps assignments 'Claude AI MCP Client'
```

### `its entra apps assign <app>`
Assign users and/or groups to an enterprise app (POST appRoleAssignedTo). Without --confirm, previews. Already-assigned principals are reported, not re-posted. Reads the assignments back. Group names must match exactly (works with '&'); an ambiguous name or app is an error.
Flags: `--group` Group id or exact display name (repeat for several) · `--user` User UPN or id (repeat for several) · `--role` App role value or id (needed when the app defines several) · `--confirm` Apply the change (without it, a preview)
```bash
its entra apps assign 'My App' --group 'BC Users' --confirm
its entra apps assign <appId> --user jane.smith@example.com --role Reader --confirm
```

### `its entra apps unassign <app>`
Remove users and/or groups from an enterprise app (DELETE appRoleAssignedTo). Without --confirm, previews. Principals that are not assigned are reported, not an error. Reads the assignments back.
Flags: `--group` Group id or exact display name (repeat for several) · `--user` User UPN or id (repeat for several) · `--role` App role value or id (needed when the app defines several) · `--confirm` Apply the change (without it, a preview)
```bash
its entra apps unassign 'My App' --group 'BC Users' --confirm
```

## admin-bootstrap

### `its entra admin-bootstrap run <user_id>`
Unblock an admin who can't sign in for phishing-resistant MFA. Tries TAP first; falls back to a per-policy excludeUsers on the Microsoft-managed phish-resistant admin policy. Always emits a re-inclusion checklist.
Flags: `--ttl` TAP lifetime in minutes (default 60) · `--one-time` TAP is single-use · `--no-fallback` Don't exclude from the phish-resistant policy if TAP fails — just report. · `--dry-run` Show the plan without mutating
```bash
its entra admin-bootstrap run jane.smith@example.com --ttl 60 --one-time --dry-run
```

## pim

### `its entra pim`
My directory roles: the ones I can switch on (eligible) and the ones I hold now (active), with when each ends. Uses your own sign-in.
```bash
its entra pim list
```

### `its entra pim activate <role>`
Switch on one of my eligible roles for --hours (default 4, max 8). A reason is required.
Flags: `--hours` Hours to keep it on (1-8) · `--reason` Why you need it (recorded by Entra)
```bash
its entra pim activate "User Administrator" --hours 4 --reason "Offboarding ticket 1234" --confirm
```

### `its entra pim deactivate <role>`
Switch off a role I switched on earlier. Permanent assignments can't be switched off.
```bash
its entra pim deactivate "User Administrator" --confirm
```

### `its entra pim assign <user>`
Make a user ELIGIBLE for a directory role: they can switch it on with `pim activate`, it isn't on until they do. Permanent unless --days is given. Needs a reason. Uses your own sign-in (Privileged Role Administrator).
Flags: `--role` Role display name or role definition ID · `--days` Eligible for this many days, then it ends (default: no end) · `--permanent` Eligible with no end date (the default) · `--reason` Why (recorded by Entra)
```bash
its entra pim assign jane@example.com --role "User Administrator" --reason "Helpdesk cover" --confirm
its entra pim assign jane@example.com --role "User Administrator" --days 90 --reason "Project" --dry-run
```

### `its entra pim unassign <user>`
Take away a user's ELIGIBILITY for a directory role. Doesn't touch a role they have switched on right now. Needs a reason.
Flags: `--role` Role display name or role definition ID · `--reason` Why (recorded by Entra)
```bash
its entra pim unassign jane@example.com --role "User Administrator" --reason "Left the team" --confirm
```

### `its entra pim eligible [user]`
Who is eligible for which directory role, and when it ends. Give a user to see just theirs. Uses your own sign-in.
```bash
its entra pim eligible
```

### `its entra pim settings <role>`
What a person has to do to switch a directory role on: longest time, MFA, justification, approval and who gets alerted. Uses your own sign-in.
```bash
its entra pim settings "User Administrator"
```

### `its entra pim set <role>`
Change what it takes to switch a directory role on. Only the settings you name are touched; --dry-run shows before and after for each. Uses your own sign-in (Privileged Role Administrator).
Flags: `--max-hours` Longest it can stay on (1-24 hours) · `--mfa <on|off>` Require MFA to switch it on · `--justification <on|off>` Require a reason to switch it on · `--approver` Require approval from these people (UPNs, comma-separated) · `--no-approval` Don't require approval · `--notify` Also email these addresses when it is switched on (comma-separated, or "none")
```bash
its entra pim set "User Administrator" --max-hours 4 --mfa on --justification on --dry-run
```

## sync

### `its entra sync status <app>`
Health of an app's SCIM provisioning job — quarantine, successive failures, paused schedule or staleness against its own cycle. Pass the enterprise application name (or its service-principal object ID).
```bash
its entra sync status Wrike
```

### `its entra sync logs <app>`
Provisioning log for an app — what the SCIM job did to each user and whether the target accepted it. The place a 'why is this leaver still there' question gets answered.
Flags: `--action <create|update|disable|delete|other>` Provisioning action to show · `--status <success|failure|skipped|warning>` Outcome to show · `--user` Filter to one source identity by display name · `--limit` Maximum entries (default 50)
```bash
its entra sync logs Wrike --action disable --status failure
its entra sync logs Wrike --user 'Jane Doe'
```

### `its entra sync provision <app>`
Force an immediate provisioning evaluation for one user against an app's SCIM job, instead of waiting for the next cycle. For a user who has fallen out of the job's scoping filter — a disabled leaver — this is what pushes the deprovision. Needs --confirm.
Flags: `--user` UPN or object ID of the user to evaluate · `--rule-id` Synchronization rule to apply (default: the job's own user rule, read from its schema) · `--confirm` Actually run the provisioning evaluation
```bash
its entra sync provision Wrike --user jane.doe@example.com --confirm
its entra sync provision Wrike --user jane.doe@example.com
```

## graph

### `its entra graph get <path>`
Raw Graph GET — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal) · `--all` Follow @odata.nextLink and merge every page's value (stops at 50 pages) · `--raw` Return the response body as raw bytes (no JSON decode). Required for binary endpoints like /content. Currently honoured by the `sp` provider. · `--out` Write the response to this file path instead of stdout. Implies --raw.
```bash
its entra graph get /users
its entra graph get /administrativeUnits --beta
its entra graph get /users --header ConsistencyLevel=eventual
its entra graph get "/users?$top=5"
its entra graph get "/identityGovernance" --beta
```

### `its entra graph post <path>`
Raw Graph POST — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--body` Request body — inline JSON string or @file.json to read from disk · `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal)
```bash
its entra graph post /users --body '{"displayName":"Jane Smith"}' --confirm
its entra graph post /administrativeUnits --beta --confirm
its entra graph post /users --header ConsistencyLevel=eventual --confirm
its entra graph post "/users/$count" --body @./payload.json --confirm
its entra graph post "/users/$count" --body @./payload.json --json --confirm
```

### `its entra graph patch <path>`
Raw Graph PATCH — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--body` Request body — inline JSON string or @file.json to read from disk · `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal)
```bash
its entra graph patch /users --body '{"displayName":"Jane Smith"}' --confirm
its entra graph patch /administrativeUnits --beta --confirm
its entra graph patch /users --header ConsistencyLevel=eventual --confirm
its entra graph patch "/users/<id>" --body '{"jobTitle":"Lead"}' --confirm
its entra graph patch "/users/<id>" --body @./patch.json --json --confirm
```

### `its entra graph put <path>`
Raw Graph PUT — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--body` Request body — inline JSON string or @file.json to read from disk · `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal)
```bash
its entra graph put /users --body '{"displayName":"Jane Smith"}' --confirm
its entra graph put /administrativeUnits --beta --confirm
its entra graph put /users --header ConsistencyLevel=eventual --confirm
its entra graph put "/users/<id>/photo/$value" --body @./photo.jpg --confirm
its entra graph put "/users/<id>/photo/$value" --body @./photo.jpg --json --confirm
```

### `its entra graph delete <path>`
Raw Graph DELETE — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal)
```bash
its entra graph delete /groups/8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --confirm
its entra graph delete /administrativeUnits --beta --confirm
its entra graph delete /users --header ConsistencyLevel=eventual --confirm
its entra graph delete "/users/<id>" --confirm
```
