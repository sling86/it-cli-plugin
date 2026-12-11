# SharePoint (`sp`)

SharePoint Online — sites, document libraries, lists, files, search, permissions, pages.

> Auto-generated reference. Configure: `its sp setup`. For a command you can name, prefer live help `its sp <resource> help` (always current) — read this file to discover what exists. [Index](./index.md)

## sites

### `its sp sites`
List all SharePoint sites. Surfaces the most common fields; pass --json for raw shape.
Flags: `--all` Include personal (OneDrive) sites
```bash
its sp sites
its sp sites --watch
```

### `its sp sites get <siteId>`
Get site details by ID. Pass the id (or any natural identifier) as the positional arg.
```bash
its sp sites get <site-id>
```

### `its sp sites search <query>`
Search sites by name. Substring match across the most relevant fields; case-insensitive.
```bash
its sp sites search "marketing"
```

### `its sp sites root`
Get the root site. Returns the document library root.
```bash
its sp sites root
```

### `its sp sites subsites <siteId>`
List child sites. Returns child sites of the given site.
```bash
its sp sites subsites <site-id>
```

### `its sp sites structure <siteId>`
Get site structure (drives, lists, subsites). Walks the site hierarchy + drives.
```bash
its sp sites structure <site-id>
```

### `its sp sites storage [siteId]`
Storage usage per site and drive (used/total). Defaults to all sites (up to 100); pass one or more site ids to scope.

## drives

### `its sp drives <siteId>`
List document libraries on a site. Surfaces the most common fields; pass --json for raw shape.
```bash
its sp drives <site-id>
its sp drives <site-id> --watch
```

### `its sp drives root <siteId>`
List files at document library root. Returns the document library root.
Flags: `--drive` Drive ID · `--top` Number of items to return · `--all` Fetch all results (overrides --top)
```bash
its sp drives root <site-id>
```

### `its sp drives folder <siteId>`
List folder contents. Returns the contents of a folder by path.
Flags: `--drive` Drive ID · `--path` Item ID or /path to folder
```bash
its sp drives folder <site-id> --path "Shared Documents/Marketing"
```

### `its sp drives get <siteId>`
Get file or folder details. Pass the id (or any natural identifier) as the positional arg.
Flags: `--drive` Drive ID · `--item` Item ID, or a path inside the drive (e.g. "/Archive/CC&D office (ex )/report.pdf") · `--path` Path inside the drive — the same as passing a path to --item, spelled explicitly
```bash
its sp drives get <site-id> --drive <drive-id> --item <item-id>
```

### `its sp drives recent <siteId>`
Recently modified items in a drive over the last N days (delta query). Requires --drive.
Flags: `--drive` Drive ID (from `its sp drives <siteId>`) · `--days` Look-back window in days

## lists

### `its sp lists <siteId>`
List all lists on a site. Surfaces the most common fields; pass --json for raw shape.
Flags: `--all` Include hidden lists
```bash
its sp lists <site-id>
its sp lists <site-id> --watch
```

### `its sp lists get <siteId>`
Get list details. Pass the id (or any natural identifier) as the positional arg.
Flags: `--list` List ID
```bash
its sp lists get <site-id> --list <list-id>
```

### `its sp lists columns <siteId>`
Get column definitions for a list. Returns column definitions for a list.
Flags: `--list` List ID · `--all` Include hidden columns
```bash
its sp lists columns <site-id> --list <list-id>
```

### `its sp lists items <siteId>`
List items from a list. Returns rows of a list, with column values.
Flags: `--list` List ID · `--top` Number of items to return · `--filter` OData filter expression · `--orderby` OData orderBy expression
```bash
its sp lists items <site-id> --list <list-id>
```

### `its sp lists create-item <siteId>`
Create a list item. Idempotent on natural-key collision; use update-item to mutate.
Flags: `--list` List ID · `--fields` JSON string of field values
```bash
its sp lists create-item example.sharepoint.com,1a2b3c4d,5e6f7a8b --list "IT Assets" --fields '{"Title":"Dell 5540","Serial":"ABC123"}' --confirm
its sp lists create-item <site-id> --list <list-id> --json '{"Title":"New row"}' --confirm
its sp lists create-item <site-id> --list <list-id> --json '{"Title":"New ticket","Priority":"High","Assignee":"jane.smith@example.com"}' --confirm
```

### `its sp lists update-item <siteId>`
Update a list item. PATCH — only supplied fields change.
Flags: `--list` List ID · `--item` Item ID · `--fields` JSON string of field values to update
```bash
its sp lists update-item example.sharepoint.com,1a2b3c4d,5e6f7a8b --list "IT Assets" --item 42 --fields '{"Status":"Retired"}' --confirm
its sp lists update-item <site-id> --list <list-id> --item <item-id> --json '{"Title":"Updated"}' --confirm
its sp lists update-item <site-id> --list <list-id> --item <item-id> --json '{"Status":"Closed","ResolvedBy":"jane.smith@example.com"}' --confirm
```

### `its sp lists delete-item <siteId>`
Delete a list item. Permanent — use --confirm.
Flags: `--list` List ID · `--item` Item ID · `--confirm` Confirm deletion
```bash
its sp lists delete-item example.sharepoint.com,1a2b,3c4d --list "IT Assets" --item 42 --confirm
its sp lists delete-item <site-id> --list <list-id> --item <item-id> --confirm
```

## libraries

### `its sp libraries settings <site> <library>`
Versioning, major/minor version limits, require check-out and content approval for a document library (SharePoint REST).
```bash
its sp libraries settings https://example.sharepoint.com/sites/Finance "Documents"
```

### `its sp libraries set <site> <library>`
Change a document library's settings: versioning, major version limit, minor versions, require check-out, content approval. Only the flags you give change. Lowering --major-limit deletes the oldest versions of each file on its next edit. Without --confirm, shows the change and warnings and does nothing. Reads it back.
Flags: `--versioning <on|off>` Keep version history · `--major-limit` Major versions to keep (1-50000; needs versioning on) · `--minor <on|off>` Draft (minor) versions · `--require-checkout <on|off>` People must check a file out to edit it · `--approval <on|off>` Content approval · `--confirm` Apply the change
```bash
its sp libraries set https://example.sharepoint.com/sites/Finance "Documents" --versioning on --major-limit 50 --dry-run
its sp libraries set https://example.sharepoint.com/sites/Finance "Documents" --require-checkout off --confirm
```

## files

### `its sp files checked-out <site> <library>`
Files checked out in a document library, who has them and when they were last modified (a checked-out file keeps its last-modified time from when it was checked out). SharePoint REST.
```bash
its sp files checked-out https://example.sharepoint.com/sites/Finance "Documents"
```

### `its sp files check-in <site> <library> [path]`
Check in checked-out files in a library as a major version: --all, or server-relative paths starting with /. Not the same as `files checkin`, which does one item by Graph id. Without --confirm, lists what would be checked in and does nothing. Reports each file and reads the list back.
Flags: `--all` Check in every checked-out file in the library · `--comment` Check-in comment (up to 1023 characters) · `--confirm` Check the files in
```bash
its sp files check-in https://example.sharepoint.com/sites/Finance "Documents" --all --dry-run
its sp files check-in https://example.sharepoint.com/sites/Finance "Documents" "/sites/Finance/Shared Documents/a.docx" --comment "Done" --confirm
```

### `its sp files download`
Download a drive item to disk (--out) or pipe binary-safe to stdout. Resolves the pre-signed @microsoft.graph.downloadUrl from item metadata and fetches that — `sp graph get .../content` corrupts binary on the UTF-8 path.
Flags: `--site` Site ID (with --drive --item|--path) · `--user` User UPN — operate on /users/<upn>/drive · `--drive` Drive ID (with --item or --path) · `--item` Drive item ID · `--path` Item path relative to drive root (e.g. /Folder/file.docx) · `--url` Pre-signed @microsoft.graph.downloadUrl (skips metadata lookup) · `--out` Local file path to write to. Omit to pipe to stdout.
```bash
its sp files download --user jane.smith@example.com --item 01Q3JEFHMUOTAVKHPGWNBJPEDKM376OQH6 --out out.docx
its sp files download --site <siteId> --drive <driveId> --path "/Folder/file.pdf" --out file.pdf
its sp files download --url "https://.../download" --out file.bin
its sp files download --user jane.smith@example.com --item <id> | sha256sum
```

### `its sp files upload <siteId>`
Upload a text file. Stream a local file to the resource.
Flags: `--drive` Drive ID · `--path` Parent path (default /) · `--name` File name · `--content` Text content to upload · `--content-file` Read --content from a local UTF-8 file (use for content > ~15KB — Windows command-line cap)
```bash
its sp files upload example.sharepoint.com,1a2b3c4d,5e6f7a8b --drive b!xY7 --path /Policies --content-file ./policy.md --confirm
its sp files upload <site-id> --drive <drive-id> --path "Shared Documents" --name report.pdf --content-file ./report.pdf --confirm
its sp files upload <site-id> --drive <drive-id> --path "Shared Documents" --name report.pdf --content-file ./report.pdf --json --confirm
```

### `its sp files folder <siteId>`
Create a folder under a parent item.
Flags: `--drive` Drive ID · `--parent` Parent item ID · `--name` Folder name
```bash
its sp files folder example.sharepoint.com,1a2b3c4d,5e6f7a8b --drive b!xY7 --parent root --name "2026 Audits" --confirm
its sp files folder <site-id> --drive <drive-id> --parent <parent-id> --name "New Folder" --confirm
its sp files folder <site-id> --drive <drive-id> --parent <parent-id> --name "New Folder" --json --confirm
```

### `its sp files delete <siteId>`
Delete a file or folder (moves to recycle bin). Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record.
Flags: `--drive` Drive ID · `--item` Item ID · `--confirm` Confirm deletion
```bash
its sp files delete example.sharepoint.com,1a2b,3c4d --drive b!xY7 --item 01Q3JEFH --confirm
its sp files delete <site-id> --drive <drive-id> --item <item-id> --confirm
```

### `its sp files share <siteId>`
Create a sharing link for a file/folder (Graph createLink) and return its URL. --type view|edit, --scope organisation|anonymous (anonymous may be tenant-blocked). --to a@x,b@y makes a specific-people link only they can open.
Flags: `--drive` Drive ID · `--item` Item ID · `--type <view|edit>` Link type · `--scope <organization|anonymous|users>` Link scope · `--to` Comma-separated emails — makes a specific-people link only they can open · `--notify` With --to: email the link to the recipients
```bash
its sp files share example.sharepoint.com,1a2b,3c4d --drive b!xY7 --item 01Q3JEFH --type view --scope organization --confirm
its sp files share example.sharepoint.com,1a2b,3c4d --drive b!xY7 --item 01Q3JEFH --type view --scope anonymous --confirm
```

### `its sp files copy <siteId>`
Copy a file or folder, including across drives/sites. Preview without --confirm; wait for the background copy and return the new item. A timeout does not cancel the copy. Paths start with /; replace overwrites existing files (not folders).
Flags: `--drive` Source drive ID · `--item` Source item ID · `--to-drive` Target drive ID (default source drive) · `--to-folder` Target folder ID or /path (default source parent, or root in another drive) · `--name` New name (default source name) · `--conflict <fail|replace|rename>` Name conflict behaviour · `--timeout` Maximum seconds to wait for the copy (does not cancel it) · `--confirm` Run the copy
```bash
its sp files copy <site> --drive <drive> --item <item> --to-drive <target-drive> --to-folder /Archive --name "Copy.docx" --confirm
```

### `its sp files move <siteId>`
Move or rename a file. Move an item between folders (reversible).
Flags: `--drive` Drive ID · `--item` Item ID · `--name` New file name · `--parent` New parent folder ID
```bash
its sp files move example.sharepoint.com,1a2b3c4d,5e6f7a8b --drive b!xY7 --item 01Q3JEFH --name "policy-v2.docx" --confirm
its sp files move example.sharepoint.com,1a2b3c4d,5e6f7a8b --drive b!xY7 --item 01Q3JEFH --parent 01ARCHIVE --confirm
its sp files move <site-id> --drive <drive-id> --item <item-id> --name "new.docx" --parent <parent-id> --confirm
its sp files move <site-id> --drive <drive-id> --item <item-id> --name "new.docx" --parent <parent-id> --json --confirm
```

### `its sp files checkout <siteId>`
Check out a file for editing. Locks the item against concurrent edits.
Flags: `--drive` Drive ID · `--item` Item ID
```bash
its sp files checkout example.sharepoint.com,1a2b3c4d,5e6f7a8b --drive b!xY7 --item 01Q3JEFH --confirm
its sp files checkout <site-id> --drive <drive-id> --item <item-id> --confirm
its sp files checkout <site-id> --drive <drive-id> --item <item-id> --json --confirm
```

### `its sp files checkin <siteId>`
Check in a file. Releases the lock after editing.
Flags: `--drive` Drive ID · `--item` Item ID · `--comment` Check-in comment · `--type` Check-in type: minor, major, or overwrite
```bash
its sp files checkin example.sharepoint.com,1a2b3c4d,5e6f7a8b --drive b!xY7 --item 01Q3JEFH --comment "Updated section 4" --confirm
its sp files checkin <site-id> --drive <drive-id> --item <item-id> --comment "v2" --confirm
its sp files checkin <site-id> --drive <drive-id> --item <item-id> --comment "v2" --json --confirm
```

### `its sp files versions <siteId>`
List file version history. Returns version history for a file.
Flags: `--drive` Drive ID · `--item` Item ID
```bash
its sp files versions --item <item-id>
```

### `its sp files restore <siteId>`
Restore a file to a previous version. Restore a soft-deleted item from trash.
Flags: `--drive` Drive ID · `--item` Item ID · `--version` Version ID to restore · `--confirm` Confirm restore
```bash
its sp files restore example.sharepoint.com,1a2b3c4d,5e6f7a8b --drive b!xY7 --item 01Q3JEFH --version 3.0 --confirm
its sp files restore <site-id> --item <item-id> --version <version-id>
```

## search

### `its sp search <query>`
Microsoft Search across the tenant. --type driveItem (files, incl. OneDrive, Loop and OneNote sections), listItem, list, site run as the app and see everything; chatMessage and event run as the SIGNED-IN user and see only their own (choose whose with --profile). Mail: use `its outlook mail search`. --top pages past the first page.
Flags: `--type <driveItem|listItem|list|site|chatMessage|event>` Entity type · `--top` Maximum results to return (pages as needed, up to 1000)
```bash
its sp search "holiday policy"
its sp search "printer" --type chatMessage --profile me
its sp search "supplier review" --type event --profile me
its sp search "quarterly report"
its sp search "quarterly report" --watch
```

## permissions

### `its sp permissions find-group <groupId>`
Reverse-lookup: which sites grant an Entra group access, directly or nested inside a site's Owners/Members group. Run this before retiring a security group. Reports sites it could not read rather than counting them as clear — absence of hits only proves the group is unused if every site was readable.
Flags: `--include-personal` Also scan personal OneDrive sites (skipped by default — there are usually several times more of them than team sites) · `--concurrency` Sites scanned in parallel (default 6)
```bash
its sp permissions find-group 462e4d2a-1f3c-4b8e-9d21-7a5e0c9b1234
its sp permissions find-group <groupId> --include-personal --concurrency 10
```

### `its sp permissions roles [site]`
Who holds which permission level on each site's root web — users, Entra groups and SharePoint groups, with Full Control / Edit / Read etc. One site, or every team site when none is given. Reports sites it could not read. SharePoint groups are shown as themselves; use `find-group` to see an Entra group nested inside one.
Flags: `--principal` Only principals whose name or login contains this · `--role` Only assignments holding this level (e.g. "Full Control") · `--include-personal` Also scan personal OneDrive sites (skipped by default — there are usually several times more of them than team sites) · `--concurrency` Sites read in parallel (default 6)
```bash
its sp permissions roles
its sp permissions roles https://example.sharepoint.com/sites/Finance
its sp permissions roles --role "Full Control"
its sp permissions roles --principal jane.smith
```

### `its sp permissions <siteId>`
List app-level site permissions. Surfaces the most common fields; pass --json for raw shape.
```bash
its sp permissions <site-id>
its sp permissions <site-id> --watch
```

### `its sp permissions item <siteId>`
List sharing permissions on a file or folder. Single record detail.
Flags: `--drive` Drive ID · `--item` Item ID
```bash
its sp permissions item <site-id> --item <item-id>
```

### `its sp permissions share <siteId>`
Create a sharing link. Creates a sharing link / direct grant.
Flags: `--drive` Drive ID · `--item` Item ID · `--type` Link type: view, edit, or embed · `--scope` Link scope: anonymous, organization, or users (with --to) · `--to` Comma-separated emails — makes a specific-people link only they can open · `--notify` With --to: email the link to the recipients
```bash
its sp permissions share example.sharepoint.com,1a2b,3c4d --drive b!xY7 --item 01Q3JEFH --type view --scope users --confirm
its sp permissions share <site-id> --item <item-id> --type view --scope organization --confirm
its sp permissions share <site-id> --item <item-id> --type view --scope organization --json --confirm
```

### `its sp permissions links <siteId>`
Every sharing link on a site's document libraries — who it's for (anyone / organisation / named people), view or edit, expiry, password. Scans every library for items with their own permissions (a link breaks inheritance), then reads only those. --max-items caps the scan, with a warning. Link URLs are credentials and stay redacted unless --include-secrets.
Flags: `--max-items` Stop scanning after this many files/folders (default 500000) · `--library` Only this document library (by name)
```bash
its sp permissions links https://example.sharepoint.com/sites/Finance
its sp permissions links <site> --filter scope=anonymous
```

### `its sp permissions grant-app <siteId>`
Grant the it-cli app (or another app via --app) a Sites.Selected role on one site. Useful for bootstrapping the role needed by `its sp groups *`. Requires Sites.FullControl.All on the CALLING credentials — typically via a separate admin app (SP_ADMIN_CLIENT_ID/SP_ADMIN_CLIENT_SECRET) or a one-off elevation.
Flags: `--role <read|write|fullcontrol>` Role to grant: read, write, or fullcontrol · `--app` Client (object) id of the app to grant. Defaults to the current SP_CLIENT_ID / CLIENT_ID. · `--name` Display name to store with the grant. Defaults to 'its-cli'.
```bash
its sp permissions grant-app example.sharepoint.com,1a2b,3c4d --app 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --role write --name "its CLI" --confirm
```

### `its sp permissions remove <siteId>`
Remove a sharing permission. Permanent — use --confirm.
Flags: `--drive` Drive ID · `--item` Item ID · `--permission` Permission ID to remove · `--confirm` Confirm removal
```bash
its sp permissions remove example.sharepoint.com,1a2b3c4d,5e6f7a8b --drive b!xY7 --item 01Q3JEFH --permission aTowIzQuZg --confirm
its sp permissions remove <site-id> --drive <drive-id> --item <item-id> --permission <permission-id> --confirm
```

### `its sp permissions grant <site> <item>`
Give people or groups direct access to a folder or file, with no sharing link (Graph /invite, sign-in required). Refuses external or guest addresses unless --allow-external. On an item that inherits, the first grant breaks inheritance and copies the parent's permissions onto it. Without --confirm, shows who, what role, which item and its current permissions, and changes nothing. Reads it back.
Flags: `--to` Comma-separated UPNs or group email addresses · `--role <read|write>` read or write · `--drive` Drive ID (default: the site's main document library) · `--notify` Email the people (default: no email) · `--message` Text for the email (with --notify) · `--allow-external` Allow addresses outside the tenant (guests) · `--confirm` Make the grant
```bash
its sp permissions grant https://example.sharepoint.com/sites/Finance "/Payroll" --to jo@example.com --role read
its sp permissions grant https://example.sharepoint.com/sites/Finance "/Payroll" --to jo@example.com,al@example.com --role write --confirm
```

### `its sp permissions revoke <site> <item>`
Take away the direct grant a person or group holds on a folder or file. Only direct permissions held by that one principal are deleted; inherited permissions, sharing links and permissions shared with other people are never touched (they are listed as skipped). Without --confirm, shows what would go. Reads it back.
Flags: `--to` Comma-separated UPNs or group email addresses · `--drive` Drive ID (default: the site's main document library) · `--confirm` Delete the grant
```bash
its sp permissions revoke https://example.sharepoint.com/sites/Finance "/Payroll" --to jo@example.com
its sp permissions revoke https://example.sharepoint.com/sites/Finance "/Payroll" --to jo@example.com --confirm
```

### `its sp permissions inheritance <site> <target>`
Does a list, library, folder or file have its own permissions (inheritance broken) or inherit from its parent? Give a list or library title, or a server-relative path starting with / for a folder or file. A library's root folder has no item of its own, so use the library title for the whole library.
```bash
its sp permissions inheritance https://example.sharepoint.com/sites/Finance "Documents"
its sp permissions inheritance https://example.sharepoint.com/sites/Finance "/sites/Finance/Shared Documents/Payroll"
```

### `its sp permissions set-level <site>`
Change the permission level a group or person already holds on a site, list, library, folder, file or list item (e.g. Visitors from Read to Edit). Adds the new level first, then removes the old one, so access is never dropped. Limited Access is left alone. Refuses on something that inherits its permissions unless --break-inheritance (which copies the current grants first). Without --confirm, shows current level -> new level and changes nothing. Reads it back.
Flags: `--principal` Group name, user email/UPN or login name that already holds access · `--level` Permission level: Read, Contribute, Edit, Full Control or a custom level name · `--list` List or library title (default: the site itself) · `--item` Server-relative path (starts with /) of a folder or file, or a list item id with --list · `--break-inheritance` Allow breaking inheritance (copying current grants) when the object inherits · `--confirm` Change the level
```bash
its sp permissions set-level https://example.sharepoint.com/sites/Finance --principal "Finance Visitors" --level Edit
its sp permissions set-level https://example.sharepoint.com/sites/Finance --list Documents --principal jo@example.com --level Contribute --confirm
its sp permissions set-level https://example.sharepoint.com/sites/Finance --item "/sites/Finance/Shared Documents/Payroll" --principal "Finance Visitors" --level Read --break-inheritance --confirm
```

### `its sp permissions break-inheritance <site> <target>`
Stop a list, library, folder or file inheriting permissions from its parent. By default the current grants are copied across first, so nobody loses access; --no-copy starts it empty (only the person running this keeps access). Items below it that already had their own permissions are left alone. Without --confirm, shows the current state only. Reads it back.
Flags: `--no-copy` Start with no grants instead of copying the inherited ones · `--confirm` Break inheritance
```bash
its sp permissions break-inheritance https://example.sharepoint.com/sites/Finance "/sites/Finance/Shared Documents/Payroll" --dry-run
its sp permissions break-inheritance https://example.sharepoint.com/sites/Finance "/sites/Finance/Shared Documents/Payroll" --confirm
its sp permissions break-inheritance https://example.sharepoint.com/sites/Finance "Payroll" --no-copy --confirm
```

### `its sp permissions restore-inheritance <site> <target>`
Make a list, library, folder or file inherit from its parent again. This THROWS AWAY its own permissions, including any sharing links made on it, so people who only had access through them lose it. Without --confirm, shows the current state only. Reads it back.
Flags: `--confirm` Restore inheritance
```bash
its sp permissions restore-inheritance https://example.sharepoint.com/sites/Finance "Payroll" --dry-run
its sp permissions restore-inheritance https://example.sharepoint.com/sites/Finance "Payroll" --confirm
```

## links

### `its sp links activity <siteId> [path]`
When sharing links were last used: who opened an item through a link (anyone / organisation / specific people), from where and when, read from the unified audit log (Graph beta /security/auditLog/queries). Creates an audit query, waits for it (--wait seconds, default 300), reads the records. If it times out it prints the query id: re-check with --query <id>. --with-links also scans the site for its links so unused ones show as 'not used in N days' (slow on a big site). The audit log names the item and link type, not the individual link. Needs the delegated AuditLogsQuery-SharePoint.Read.All (or AuditLogsQuery.Read.All).
Flags: `--days` Look back this many days (1-180, default 30) · `--wait` Seconds to wait for the audit query (default 300) · `--query` Read an audit query already created (its id), instead of creating one · `--with-links` Also list the site's links so unused ones show up
```bash
its sp links activity https://example.sharepoint.com/sites/Finance
its sp links activity <site> 'Shared Documents/Budgets' --days 90 --with-links
its sp links activity <site> --query <query-id>
```

## groups

### `its sp groups <site>`
List SharePoint site groups (Owners/Members/Visitors + custom) on a site. Pass a site URL or Graph site id.

### `its sp groups members <site> <group>`
List members of an SP site group. Accept group id or title.

### `its sp groups add-member <site> <group> <principal>`
Add a UPN, Entra security-group object id, or pre-formed claim LoginName to an SP site group. Idempotent.
```bash
its sp groups add-member example.sharepoint.com,1a2b3c4d,5e6f7a8b "IT Owners" jane.smith@example.com --confirm
its sp groups add-member example.sharepoint.com,1a2b3c4d,5e6f7a8b "IT Owners" 8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --confirm
```

### `its sp groups remove-member <site> <group> <principal>`
Remove a member from an SP site group. Destructive — use --confirm.
Flags: `--confirm` Confirm removal
```bash
its sp groups remove-member example.sharepoint.com,1a2b3c4d,5e6f7a8b "IT Owners" jane.smith@example.com --confirm
```

## recycle-bin

### `its sp recycle-bin <site>`
List the site recycle bin. Reads classic SP REST (/_api/web/RecycleBin) — Graph's /drives surface has no recycle-bin sub-resource. Pass the site id or web URL as the positional arg.
```bash
its sp recycle-bin list <siteId>
its sp recycle-bin list https://example.sharepoint.com/sites/IT
```

## onenote

### `its sp onenote notebooks`
OneNote notebooks — yours by default, or a site's (--site) or group's (--group). Delegated Notes.Read.All.
Flags: `--site` Notebooks on this SharePoint site (id or URL) · `--group` Notebooks of this Microsoft 365 group (id)

### `its sp onenote sections <notebook_id>`
Sections in a notebook (all of them, including those inside section groups).
Flags: `--site` Notebooks on this SharePoint site (id or URL) · `--group` Notebooks of this Microsoft 365 group (id)

### `its sp onenote pages <section_id>`
Pages in a section, newest first.
Flags: `--site` Notebooks on this SharePoint site (id or URL) · `--group` Notebooks of this Microsoft 365 group (id)

### `its sp onenote page <page_id>`
One page's content as readable text (--html for the raw OneNote HTML). Ink and images are not text and are left out.
Flags: `--site` Notebooks on this SharePoint site (id or URL) · `--group` Notebooks of this Microsoft 365 group (id) · `--html` Return the raw page HTML

## pages

### `its sp pages <siteId>`
List modern pages on a site. Surfaces the most common fields; pass --json for raw shape.
```bash
its sp pages <site-id>
its sp pages <site-id> --watch
```

### `its sp pages get <siteId>`
Get page details. Pass the id (or any natural identifier) as the positional arg.
Flags: `--page` Page ID
```bash
its sp pages get <site-id> --page <page-id>
```

### `its sp pages create <site>`
Create a modern page (draft, not published). With --text it holds one text web part (plain text: blank line = new paragraph, # heading). Without --confirm, shows the request body and changes nothing. Reads the page back. Publish it with `pages publish`.
Flags: `--name` File name, must end .aspx, no path characters · `--title` Page title · `--layout <article|home>` Page layout (default article) · `--text` Plain text for one text web part · `--confirm` Create the page
```bash
its sp pages create https://example.sharepoint.com/sites/IT --name it-help.aspx --title "IT help" --text "Call 1234."
its sp pages create https://example.sharepoint.com/sites/IT --name it-help.aspx --title "IT help" --layout article --confirm
```

### `its sp pages publish <site> <page>`
Publish a page, by id or file name. Without --confirm, names the page and changes nothing. Reads the state back.
Flags: `--confirm` Publish the page
```bash
its sp pages publish https://example.sharepoint.com/sites/IT it-help.aspx --confirm
```

## dashboard

### `its sp dashboard`
Comprehensive SharePoint overview. Surfaces the most common fields; pass --json for raw shape.
```bash
its sp dashboard
its sp dashboard --watch
```

## graph

### `its sp graph get <path>`
Raw Graph GET — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal) · `--all` Follow @odata.nextLink and merge every page's value (stops at 50 pages) · `--raw` Return the response body as raw bytes (no JSON decode). Required for binary endpoints like /content. Currently honoured by the `sp` provider. · `--out` Write the response to this file path instead of stdout. Implies --raw.
```bash
its sp graph get /users
its sp graph get /administrativeUnits --beta
its sp graph get /users --header ConsistencyLevel=eventual
its sp graph get "/sites/<site-id>/lists"
```

### `its sp graph post <path>`
Raw Graph POST — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--body` Request body — inline JSON string or @file.json to read from disk · `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal)
```bash
its sp graph post /users --body '{"displayName":"Jane Smith"}' --confirm
its sp graph post /administrativeUnits --beta --confirm
its sp graph post /users --header ConsistencyLevel=eventual --confirm
its sp graph post "/sites/<site-id>/lists" --body @./new-list.json --confirm
its sp graph post "/sites/<site-id>/lists" --body @./new-list.json --json --confirm
```

### `its sp graph patch <path>`
Raw Graph PATCH — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--body` Request body — inline JSON string or @file.json to read from disk · `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal)
```bash
its sp graph patch /users --body '{"displayName":"Jane Smith"}' --confirm
its sp graph patch /administrativeUnits --beta --confirm
its sp graph patch /users --header ConsistencyLevel=eventual --confirm
its sp graph patch "/sites/<site-id>/lists/<list-id>" --body '{"displayName":"Renamed"}' --confirm
its sp graph patch "/sites/<site-id>/lists/<list-id>" --body @./patch.json --json --confirm
```

### `its sp graph put <path>`
Raw Graph PUT — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--body` Request body — inline JSON string or @file.json to read from disk · `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal)
```bash
its sp graph put /users --body '{"displayName":"Jane Smith"}' --confirm
its sp graph put /administrativeUnits --beta --confirm
its sp graph put /users --header ConsistencyLevel=eventual --confirm
its sp graph put "/sites/<site-id>/drive/items/<item-id>/content" --body @./file.bin --confirm
its sp graph put "/sites/<site-id>/drive/items/<item-id>/content" --body @./file.bin --json --confirm
```

### `its sp graph delete <path>`
Raw Graph DELETE — pass any /v1.0 or /beta path (use --beta for beta).
Flags: `--beta` Use /beta instead of /v1.0 · `--header` Extra headers as comma-separated K=V pairs (e.g. Prefer=return=minimal)
```bash
its sp graph delete /groups/8f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f --confirm
its sp graph delete /administrativeUnits --beta --confirm
its sp graph delete /users --header ConsistencyLevel=eventual --confirm
its sp graph delete "/sites/<site-id>/lists/<list-id>" --confirm
```
