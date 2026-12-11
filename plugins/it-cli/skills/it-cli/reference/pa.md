# Power Platform (`pa`)

Power Platform admin API — environments, Power Automate cloud flows, Power Apps canvas apps, connections.

> Auto-generated reference. Configure: `its pa setup`. For a command you can name, prefer live help `its pa <resource> help` (always current) — read this file to discover what exists. [Index](./index.md)

## environments

### `its pa environments`
List Power Platform environments (admin). Surfaces the most common fields; pass --json for raw shape.
```bash
its pa environments
its pa environments --watch
```

### `its pa environments get <environment_id>`
Show details for one environment. Pass the id (or any natural identifier) as the positional arg.
```bash
its pa environments get <env-id>
```

## flows

### `its pa flows`
List Power Automate cloud flows. Defaults to all environments — use --environment <id> to scope.
Flags: `--environment` Limit to a single environment (id from `its pa environments`) · `--state <Started|Stopped|Suspended>` Filter by state
```bash
its pa flows --environment <env-id>
its pa flows --environment <env-id> --state Suspended
its pa flows --environment <env-id> --watch
```

### `its pa flows get <flow_id>`
Show flow details (definition, triggers, actions). Pass the id (or any natural identifier) as the positional arg.
Flags: `--environment` Environment id (required)
```bash
its pa flows get <flow-id> --environment <env-id>
```

### `its pa flows permissions <flow_id>`
List a flow's owners/co-owners (ACL entries). Each entry's `aclId` is the id used to remove it — not the principal's object id.
Flags: `--environment` Environment id (required)

### `its pa flows export <flow_id>`
Save a flow's full definition (read-only) as JSON, as a backup before delete. Written with mode 0600 (a definition can hold inline secrets). Refuses to overwrite a file unless --force.
Flags: `--environment` Environment id (required) · `--out` File to write (required) · `--force` Overwrite an existing file
```bash
its pa flows export 8f1c2d3e-... --environment Default-1a2b3c4d --out weekly-calls.json
```

### `its pa flows stop <flow_id>`
Turn a flow off (admin). Microsoft's stop call re-saves the flow, so it fails (401) when the flow's connections are dead, e.g. a leaver's disabled account; there is no admin call that stops it without the re-save. Move the flow to a live connection first (`its pa connections list --owner <upn>`, `its pa connrefs set`), or delete it (`its pa flows export` keeps a backup).
Flags: `--environment` Environment id (required)
```bash
its pa flows stop 8f1c2d3e-... --environment Default-1a2b3c4d --confirm
its pa flows stop <flow-id> --environment <env-id> --confirm
```

### `its pa flows start <flow_id>`
Turn a flow on (admin). Start the resource. Idempotent.
Flags: `--environment` Environment id (required)
```bash
its pa flows start 8f1c2d3e-... --environment Default-1a2b3c4d --confirm
its pa flows start <flow-id> --environment <env-id> --confirm
its pa flows start <flow-id> --environment <env-id> --json --confirm
```

### `its pa flows delete <flow_id>`
Delete a flow (admin). Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record.
Flags: `--environment` Environment id (required) · `--confirm` Confirm deletion
```bash
its pa flows delete 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --environment Default-1a2b3c4d --confirm
its pa flows list --environment Default-1a2b3c4d
its pa flows delete <flow-id> --environment <env-id> --confirm
```

### `its pa flows set-owner <flow_id>`
Change ownership / permissions on a cloud flow (admin). --owner <upn|guid> upserts a principal (default role CanEdit = full co-owner); --remove <upn|guid> revokes one. Idempotent. Used to reclaim flows from disabled accounts during licence reclaim
Flags: `--environment` Environment id (required) · `--owner` Principal to grant the role to (UPN or AAD object id). Mutually exclusive with --remove. · `--remove` Principal to revoke (UPN or AAD object id). Mutually exclusive with --owner. · `--role <CanEdit|CanViewWithShare|CanView>` Permission tier when granting · `--confirm` Required to execute the mutation
```bash
its pa flows set-owner 8f1c2d3e-... --environment Default-1a2b3c4d --owner jane.smith@example.com --role CanEdit --confirm
its pa flows set-owner 8f1c2d3e-... --environment Default-1a2b3c4d --remove jane.smith@example.com --confirm
```

### `its pa flows runs <flow_id>`
List recent runs for a flow. Returns historical run records.
Flags: `--environment` Environment id (required) · `--top` Max runs to fetch (default 50)
```bash
its pa flows runs <flow-id> --environment <env-id>
```

## apps

### `its pa apps`
List Power Apps canvas apps. Defaults to all envs — scope with --environment <id>.
Flags: `--environment` Limit to a single environment
```bash
its pa apps --environment <env-id>
its pa apps --environment <env-id> --watch
```

### `its pa apps get <app>`
Get one Power App by id (the id column from `apps list`) or display name. Without --environment every environment is searched, which costs one call per environment — pass it when you know it.
Flags: `--environment` Environment to look in (skips the cross-env search)
```bash
its pa apps get 3f1b2c40-... --environment Default-abc123
its pa apps get "Stock Take"
```

## connections

### `its pa connections`
List connections (read-only): connector, display name, created by, status (Connected/Error). Defaults to every environment you can see; --owner <upn> shows one person's connections, e.g. a leaver's dead ones.
Flags: `--environment` Limit to one environment (default: all) · `--owner` Only connections created by this UPN or email · `--status <Connected|Error>` Only connections with this status
```bash
its pa connections list --owner jane.smith@example.com
its pa connections list --environment Default-1a2b3c4d --status Error
its pa connections --environment <env-id>
its pa connections --environment <env-id> --watch
```

## connrefs

### `its pa connrefs`
List connection references (Dataverse) in an environment (read-only): the connection each solution-aware flow points at. Needs a Dataverse database and the caller to have a Dataverse user there.
Flags: `--environment` Environment id (required)

### `its pa connrefs set <reference_id>`
Point a connection reference at a different, existing connection (Dataverse). Use it to move a solution-aware flow off a leaver's connection. Find the new connection id with `its pa connections list`. Needs --confirm; without it you get a preview. It cannot create a connection: a user's first connection needs their own interactive consent in the portal.
Flags: `--environment` Environment id (required) · `--connection` Id of the connection to use (required) · `--confirm` Required to make the change
```bash
its pa connrefs set 3b1c... --environment Default-1a2b3c4d --connection shared-office365-... --confirm
```
