# Dokploy (`dokploy`)

Dokploy self-hosted PaaS management — projects, apps, databases, deployments, domains, registries, notifications.

> Auto-generated reference. Configure: `its dokploy setup`. For a command you can name, prefer live help `its dokploy <resource> help` (always current) — read this file to discover what exists. [Index](./index.md)

## projects

### `its dokploy projects`
Every project in this Dokploy server, with a per-project tally of applications and databases. The starting point for navigating most other dokploy commands.
```bash
its dokploy projects
its dokploy projects --watch
```

### `its dokploy projects get <projectId>`
Full project detail — owner, env, plus the contained apps/databases/composes. Use the project ID from `dokploy projects`.
```bash
its dokploy projects get <project-id>
```

### `its dokploy projects create`
Create an empty Dokploy project. Apps and databases are added afterwards via `dokploy apps create` / `databases create`.
Flags: `--name` Project name · `--description` Project description
```bash
its dokploy projects create --name web --description "Customer-facing sites" --confirm
its dokploy projects create --name "my-app" --confirm
its dokploy projects create --name "my-app" --json --confirm
```

### `its dokploy projects delete <projectId>`
Permanently delete a project AND every app/database it contains. Destructive — needs --confirm.
Flags: `--confirm` Confirm deletion
```bash
its dokploy projects delete xK9mPqR2
its dokploy projects delete xK9mPqR2 --confirm
its dokploy projects list
its dokploy projects delete <project-id> --confirm
```

## apps

### `its dokploy apps`
Every application across every project — name, project, status, last-deploy. Filter with --project to scope to one project.
Flags: `--project` Filter by project name
```bash
its dokploy apps
its dokploy apps --project my-project
its dokploy apps --ai | its dokploy apps health --stdin
```

### `its dokploy apps get <applicationId>`
Get full detail for an application — source config, mounts, env keys, replicas, last deploy, and live container image.
```bash
its dokploy apps get <app-id>
```

### `its dokploy apps create`
Scaffold an empty application inside a project. Wire it to a source (git, docker, dockerfile) afterwards via `dokploy apps set-source`.
Flags: `--project` Project ID · `--name` Application display name · `--appName` Docker app name (auto-slugified from name if omitted) · `--description` Application description
```bash
its dokploy apps create --project xK9mPqR2 --name storefront --confirm
its dokploy apps create --project <project-id> --name "my-api" --confirm
its dokploy apps create --project <project-id> --name "my-api" --json --confirm
```

### `its dokploy apps delete <applicationId>`
Permanently delete an application — container, build artefacts, env. Destructive — needs --confirm. The project remains.
Flags: `--confirm` Confirm deletion
```bash
its dokploy apps delete aB3xY7pL --confirm
its dokploy apps list --project web
its dokploy apps delete <app-id> --confirm
```

### `its dokploy apps deploy <app>`
Pull the configured source, build it and deploy. Use after a git push; waits for the new deployment with --wait. Do not trigger this while an auto-deploy webhook is still queued.
Flags: `--wait` Wait for the deployment this trigger creates to finish (done or error) · `--timeout` With --wait: seconds to wait, including time queued behind other builds (default 600) · `--logs` Show last 50 lines of logs after deploy
```bash
its dokploy apps deploy storefront --confirm
its dokploy apps deploy storefront --wait --logs --confirm
its dokploy apps deploy <app-id> --confirm
its dokploy apps deploy <app-id> --wait --confirm
```

### `its dokploy apps stop <applicationId>`
Stop the running container without deleting it. Restart via `dokploy apps start`.
```bash
its dokploy apps stop storefront --confirm
its dokploy apps stop <app-id> --confirm
```

### `its dokploy apps start <applicationId>`
Start a previously stopped container. Idempotent — no-op if already running.
```bash
its dokploy apps start storefront --confirm
its dokploy apps start <app-id> --confirm
its dokploy apps start <app-id> --json --confirm
```

### `its dokploy apps restart <applicationId>`
Stop + start in one call. Doesn't rebuild — use `dokploy apps deploy` if the image needs to change.
```bash
its dokploy apps restart storefront --confirm
its dokploy apps restart <app-id> --confirm
its dokploy apps restart <app-id> --json --confirm
```

### `its dokploy apps set-auto-deploy <app> <state>`
Turn an application's Auto Deploy on or off. Sends only applicationId and autoDeploy, then reads the app back and fails if the flag did not change.
Flags: `--dry-run` Print the planned request without sending
```bash
its dokploy apps set-auto-deploy storefront on --confirm
its dokploy apps set-auto-deploy storefront off --dry-run
```

### `its dokploy apps set-registry <app> <registryId>`
Set or clear an application's Cluster Settings registry (registryId). With a registry set Dokploy pushes the image after pulling it; use `none` to clear. Reads the app back and fails if it did not change.
Flags: `--dry-run` Print the planned request without sending
```bash
its dokploy apps set-registry storefront reg_123 --confirm
its dokploy apps set-registry storefront none --confirm
```

### `its dokploy apps set-limits <app>`
Set an application's resource limits and reservations. Memory takes 512m / 2g / bytes (Dokploy stores bytes); CPU takes cores like 0.5 (Dokploy stores nano-CPUs, 1 core = 1000000000). `none` clears one. Only the flags you pass change. Reads the app back and fails if a value did not stick. Redeploy for the swarm to pick them up.
Flags: `--memory-limit` Hard memory cap, e.g. 1g (or none) · `--memory-reservation` Memory guaranteed to the app, e.g. 512m (or none) · `--cpu-limit` Hard CPU cap in cores, e.g. 1 (or none) · `--cpu-reservation` CPU guaranteed to the app in cores, e.g. 0.25 (or none) · `--dry-run` Print the planned request without sending
```bash
its dokploy apps set-limits storefront --memory-limit 1g --memory-reservation 512m --cpu-limit 1 --confirm
its dokploy apps set-limits storefront --memory-limit none --confirm
```

### `its dokploy apps set-source <app>`
Wire an application to a source provider. --type github links a GitHub App repo; --type docker pins to a registry image.
Flags: `--type <github|docker>` Source type · `--github-id` Dokploy GitHub provider ID (its dokploy git list) · `--owner` GitHub owner / org · `--repo` GitHub repository name · `--branch` Branch (default main) · `--build-path` Path inside the repo to use as build context (default /) · `--watch-paths` Comma-separated glob list to limit auto-deploy triggers (default ** = any change) · `--image` Docker image reference (for --type docker) · `--username` Registry username (optional, for private registries) · `--password` Registry password / token (optional) · `--registry-url` Registry URL — e.g. ghcr.io or docker.io. Leave blank for Docker Hub. · `--dry-run` Print the planned request without sending
```bash
its dokploy apps set-source storefront --type github --owner acme --repo storefront --branch main --confirm
its dokploy apps set-source storefront --type docker --image ghcr.io/acme/storefront:latest --confirm
its dokploy apps set-source storefront --type github --owner acme --repo storefront --branch main --dry-run
its dokploy apps set-source <app-id> --type github --repo owner/repo --branch main --confirm
its dokploy apps set-source <app-id> --type github --repo owner/repo --branch main --json --confirm
```

### `its dokploy apps set-build <app>`
Set build type for an application (dockerfile, nixpacks, heroku_buildpacks, paketo_buildpacks, static, railpack). Dockerfile path/context configurable.
Flags: `--type <dockerfile|nixpacks|heroku_buildpacks|paketo_buildpacks|static|railpack>` Build type · `--dockerfile` Path to the Dockerfile (default Dockerfile) · `--context` Docker build context (default .) · `--stage` Multi-stage build target stage · `--publish-dir` Static SPA publish directory (type=static only) · `--dry-run` Print the planned request without sending
```bash
its dokploy apps set-build storefront --type dockerfile --dockerfile ./Dockerfile --context . --confirm
its dokploy apps set-build storefront --type nixpacks --confirm
its dokploy apps set-build <app-id> --type nixpacks --confirm
its dokploy apps set-build <app-id> --type dockerfile --dockerfile "./Dockerfile" --confirm
```

### `its dokploy apps rebuild <app>`
Rebuild and deploy Dokploy's last-pulled source. This maps to application.deploy and does NOT fetch a newer commit; after a git push use `apps deploy`/`apps redeploy` instead.
```bash
its dokploy apps rebuild storefront --confirm
its dokploy apps rebuild <app-id> --confirm
its dokploy apps rebuild <app-id> --json --confirm
```

### `its dokploy apps wait-deploy <app>`
Poll an application's deployments until the latest (or --since <id>) transitions from running to done/error. Exit code reflects the final state: 0 on done, 1 on error or timeout. Suitable for GitHub Actions
Flags: `--timeout` Timeout in seconds (default 600) · `--interval` Poll interval in seconds (default 5) · `--since` Wait for this specific deployment ID. Avoids the race where two deploys fire close together and the latest snapshot changes mid-poll. · `--new` Ignore deployments that exist now and wait for the next one to appear — use straight after a git push, before the webhook's deployment is listed
```bash
its dokploy apps wait-deploy storefront --timeout 600
its dokploy apps wait-deploy storefront --since dep_8f1c2d3e
its dokploy apps wait-deploy <app-id> --timeout 600
```

### `its dokploy apps redeploy <applicationId>`
Pull the configured source, build it and deploy. This is the legacy direct form of `apps deploy`; use it when a webhook has not appeared after a few minutes.
```bash
its dokploy apps redeploy aB3xY7pL --confirm
its dokploy apps redeploy <app-id> --confirm
its dokploy apps redeploy <app-id> --json --confirm
```

### `its dokploy apps logs <app>`
Show container logs for an application via Dokploy API (no SSH). Pass --follow to stream live (SSH-based) or --build to read the latest deployment build log via the API (the build log is the only place where 'image build failed' errors are visible).
Flags: `--follow` Follow log output (uses SSH stream) · `--tail` Number of lines to show · `--since` Show logs since duration (e.g. 1h, 30m). Only honoured by container --follow / --ssh paths; ignored for --build. · `--build` Read the latest deployment build log via the API, with SSH fallback · `--ssh` Force SSH path even without --follow (legacy fallback)
```bash
its dokploy apps logs <app-id>
its dokploy apps logs <app-id> --tail 200
```

### `its dokploy apps monitoring <app>`
Resource-usage snapshot for a running app — CPU%, memory MB, disk, network rx/tx, block I/O. Empty arrays mean Dokploy hasn't sampled the container yet (first sample takes ~1 min).
Flags: `--samples` Latest N samples to show (default 5)
```bash
its dokploy apps monitoring storefront
its dokploy apps monitoring storefront --samples 5
its dokploy apps monitoring <app-id>
```

### `its dokploy apps traefik <app>`
Show the Traefik routing config (router + service + middlewares) Dokploy generated for the application. Useful for debugging 404/SSL/redirect issues at the proxy layer.
```bash
its dokploy apps traefik storefront
its dokploy apps traefik <app-id>
```

### `its dokploy apps status <app>`
Show container state, uptime, restart count, image, and domain.
```bash
its dokploy apps status <app-id>
its dokploy apps status <app-id> --watch
```

### `its dokploy apps clone <source> <newName>`
Clone an application — copies Docker settings, env vars, and creates a domain.
Flags: `--domain` Domain hostname for the new app · `--image` Override the Docker image · `--env-override` Override env var (KEY=VALUE, repeatable via comma-separated)
```bash
its dokploy apps clone storefront storefront-staging --domain staging.example.com --confirm
its dokploy apps clone <source-id> "my-api-staging" --confirm
its dokploy apps clone <source-id> "my-api-staging" --json --confirm
```

### `its dokploy apps shell <app> [cmd]`
Open an interactive shell in the running container via SSH + docker exec. Pass [cmd] for a one-shot (e.g. 'bun run db:migrate'). Defaults to sh.
Flags: `--shell` Shell to use when no [cmd] is given (default sh)
```bash
its dokploy apps shell storefront --confirm
its dokploy apps shell storefront "ls -la /app" --shell sh --confirm
its dokploy apps shell <app-id> --confirm
its dokploy apps shell <app-id> --json --confirm
```

### `its dokploy apps migrate <app>`
Run a migration command inside the running app container. Defaults to `bun run db:migrate`. Lighter wrapper than `apps shell <id> '<cmd>'` — useful for ad-hoc migrations on apps that don't auto-migrate on boot.
Flags: `--cmd` Migration command (default `bun run db:migrate`). Use `npm run db:migrate` etc. for non-bun projects.
```bash
its dokploy apps migrate storefront --confirm
its dokploy apps migrate storefront --cmd "bun run db:seed" --confirm
its dokploy apps migrate <app-id> --confirm
its dokploy apps migrate <app-id> --cmd "bun run db:seed" --confirm
```

### `its dokploy apps env-runtime <app>`
Read the env vars actually present in the running container (via docker exec) — the ground truth, not the saved record. Use this to catch the Swarm bug where saved vars never reach the container Keys shown; values redacted unless --show-values. Pass --diff to compare against the saved record.
Flags: `--show-values` Show actual values (otherwise redacted as ***) · `--diff` Compare the saved record against the runtime — flags vars in the record but missing from the container (un-applied) and runtime-only vars
```bash
its dokploy apps env-runtime storefront
its dokploy apps env-runtime storefront --diff
```

### `its dokploy apps apply-env <app>`
Make the saved env actually reach the container. On Docker Swarm a plain redeploy does NOT converge env-only changes — this stops the app (removes the swarm service), redeploys so Dokploy recreates it from the current env, then verifies every saved var is live. Causes a brief outage.
Flags: `--timeout` Deploy timeout in seconds (default 600)
```bash
its dokploy apps apply-env storefront --timeout 300 --confirm
```

### `its dokploy apps health`
Lightweight health sweep across ALL apps — replicas / last deploy / domain reachable. One row per app. Use `apps doctor <id>` for the deep dive on a specific app.
Flags: `--project` Filter by project name · `--fail-only` Show only apps with non-OK verdict
```bash
its dokploy apps health
its dokploy apps health --fail-only
its dokploy apps health --project web
its dokploy apps health <app-id>
its dokploy apps health <app-id> --watch
```

### `its dokploy apps env-drift`
Fleet sweep comparing each app's SAVED env record against its LIVE runtime env (via docker exec printenv). Flags apps where saved vars never reached the container — the generalised Swarm env-freeze bug One row per app. Fix a flagged app with `its dokploy apps apply-env <id>`.
Flags: `--project` Filter by project name · `--drift-only` Show only apps where the record and container diverge
```bash
its dokploy apps env-drift
its dokploy apps env-drift --project my-project
its dokploy apps env-drift --drift-only
```

### `its dokploy apps doctor <app>`
Run a battery of parallel checks (env, mounts, webhook, replicas, image, healthcheck, recent log scan, last build). One green/red checklist instead of probing five separate commands.
Flags: `--no-ssh` Skip checks that need SSH (host-path verify, build/service log scan)
```bash
its dokploy apps doctor storefront
its dokploy apps doctor storefront --no-ssh
its dokploy apps doctor <app-id>
```

### `its dokploy apps bootstrap <name>`
Bootstrap a new Dokploy app end-to-end: resolves or creates the project, creates the application, wires the GitHub source, sets the build type, pushes env vars, creates the domain, and triggers the first deploy. Idempotent — re-running with the same --name skips already-completed steps. Use --dry-run first.
Flags: `--repo` GitHub source as <owner/repo> · `--branch` Git branch (default main) · `--domain` Domain to assign (e.g. app.example.com) · `--port` Container port the app listens on (default 3000) · `--env-file` Path to .env file to push · `--project` Project name or id (default: same as --name; created if missing) · `--github-id` Dokploy GitHub provider id. Default: the installation that can actually see --repo (each installation only sees the repos it was granted; bootstrap probes them and fails with the candidate list rather than guessing) · `--dockerfile` Dockerfile path inside the repo (default Dockerfile) · `--context` Docker build context (default .) · `--build-type <dockerfile|nixpacks|heroku_buildpacks|paketo_buildpacks|static|railpack>` Build type (default dockerfile) · `--no-deploy` Skip the final rebuild/deploy step · `--dry-run` Print the plan without sending any mutations
```bash
its dokploy apps bootstrap storefront --repo acme/storefront --branch main --domain shop.example.com --port 3000 --project web --confirm
its dokploy apps bootstrap storefront --repo acme/storefront --domain shop.example.com --dry-run
```

### `its dokploy apps cert-status <app>`
Read Traefik acme.json for the app's domains — surfaces certificate state, expiry, last LE error. SSH-backed (reads from the dokploy-traefik container).
```bash
its dokploy apps cert-status storefront
```

### `its dokploy apps deploy-url <app>`
Print the deploy webhook URL (<DOKPLOY_URL>/api/deploy/<refreshToken>) for an app, for CI. It is a secret: piped stdout or --to-file only, never a terminal.
Flags: `--to-file` Write the URL to this path (created 0600 / owner-only)
```bash
its dokploy apps deploy-url my-app | gh secret set DOKPLOY_DEPLOY_URL -R org/repo
its dokploy apps deploy-url my-app --to-file /dev/shm/deploy-url
```

## databases

### `its dokploy databases`
List all databases across projects. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy databases
its dokploy databases --watch
```

### `its dokploy databases url <id>`
Compose a connection URL for a database — uses the docker-network appName by default (sibling apps in the same project), or external host:port with --external. URL is printed plain to stdout for `eval` / `export DATABASE_URL=$(its dokploy databases url ...)`.
Flags: `--type` Database type: postgres, mysql, mariadb, mongo, redis · `--external` Compose using the externally-mapped port instead of the docker-network appName (requires the DB to have an external port configured) · `--host` Override hostname (default: appName for internal, dok host for external)
```bash
its dokploy databases url dB8kW2nQ --type postgres
its dokploy databases url dB8kW2nQ --type postgres --external
its dokploy databases url <db-id>
```

### `its dokploy databases get`
Get full details for a database (appName, credentials, port).
Flags: `--type` Database type: postgres, mysql, mariadb, mongo, redis
```bash
its dokploy databases get <db-id>
```

### `its dokploy databases sql <database> [query]`
Run SQL against a Dokploy-managed database — resolves the live container and execs its own client (psql/mysql/mongosh). Omit [query] for an interactive session. Reads only unless --confirm is passed; credentials are taken from the container's env and never printed. Replaces the `apps shell` + `docker exec` detour.
Flags: `--confirm` Required for anything that writes (INSERT/UPDATE/DDL) · `--timeout` One-shot query timeout in seconds (default 30) · `--query` The one-shot query, as a flag instead of positionally
```bash
its dokploy databases sql ccd-prod-postgres "select count(*) from crm.tasks"
its dokploy databases sql ccd-prod-postgres
its dokploy databases sql ccd-prod-postgres "update crm.tasks set done = true where id = 42" --confirm
```

### `its dokploy databases create`
Create a database (postgres, mysql, mariadb, mongo, or redis).
Flags: `--project` Project ID · `--type` Database type: postgres, mysql, mariadb, mongo, redis · `--name` Database display name · `--dbName` Internal database name · `--dbUser` Database user (default varies by type) · `--dbPassword` Database password · `--image` Docker image (default varies by type) · `--description` Description
```bash
its dokploy databases create --project xK9mPqR2 --type postgres --name shop-db --dbName shop --dbUser shop --confirm
its dokploy databases create --type postgres --name "app-db" --project <project-id> --confirm
its dokploy databases create --type postgres --name "app-db" --project <project-id> --json --confirm
```

### `its dokploy databases deploy <databaseId>`
Deploy a database instance. Trigger a fresh deploy from the wired source.
Flags: `--type` Database type: postgres, mysql, mariadb, mongo, redis
```bash
its dokploy databases deploy dB8kW2nQ --type postgres --confirm
its dokploy databases deploy <db-id> --confirm
its dokploy databases deploy <db-id> --json --confirm
```

### `its dokploy databases stop <databaseId>`
Stop a database instance. Stop the resource. Use --confirm if the action is destructive.
Flags: `--type` Database type: postgres, mysql, mariadb, mongo, redis
```bash
its dokploy databases stop dB8kW2nQ --type postgres --confirm
its dokploy databases stop <db-id> --confirm
```

### `its dokploy databases update <database>`
Change a database's container start command, args and stop grace period (postgres, mysql, mariadb, mongo, redis; type is inferred). Shows a before/after diff and changes nothing unless --confirm is passed. Dokploy splits --command on spaces, so put anything quoted in --args-json; reference secrets as env vars ($REDIS_PASSWORD) — a real secret value is refused and never printed. Saves the record only: run `databases deploy` to apply it to the running service.
Flags: `--command` Start command, split on spaces by Dokploy ("" = image default) · `--args-json` Command args as a JSON array of strings ('[]' = image default) · `--stop-grace` Seconds Swarm waits after SIGTERM before SIGKILL, or "default" · `--confirm` Save the change (without it, only the diff is shown)
```bash
its dokploy databases update ccd-redis-p9ie2b --command /bin/sh --args-json '["-c","exec redis-server --requirepass \"$REDIS_PASSWORD\" --appendonly yes --appendfsync everysec"]' --stop-grace 30
its dokploy databases update ccd-redis-p9ie2b --stop-grace 30 --confirm
its dokploy databases update ccd-redis-p9ie2b --command "" --args-json '[]' --stop-grace default --confirm
```

### `its dokploy databases delete <databaseId>`
Delete a database instance. Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record.
Flags: `--type` Database type: postgres, mysql, mariadb, mongo, redis · `--confirm` Confirm deletion
```bash
its dokploy databases delete dB8kW2nQ --type postgres --confirm
its dokploy databases list
its dokploy databases delete <db-id> --confirm
```

## deployments

### `its dokploy deployments <applicationId>`
List deployments for an application. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy deployments <app-id>
its dokploy deployments <app-id> --watch
```

### `its dokploy deployments logs <deploymentId>`
Show a deployment build log via the API, with SSH fallback. Default last 100 lines.
Flags: `--tail` Lines from the end of the log (1–10000, default 100) · `--ssh` Read the build log over SSH · `--follow` Follow the build log over SSH
```bash
its dokploy deployments logs dep_8f1c2d3e --tail 200
```

### `its dokploy deployments queue`
Show pending/active deployments across the whole Dokploy server (not scoped to one app). Useful when a deploy seems stuck — empty queue means the worker is idle.
```bash
its dokploy deployments queue
```

### `its dokploy deployments kill <deploymentId>`
Kill an in-flight deployment by ID (sends SIGTERM to the build process).
```bash
its dokploy deployments kill dep_8f1c2d3e --confirm
its dokploy deployments kill <deployment-id> --confirm
```

## domains

### `its dokploy domains <applicationId>`
List domains for an application. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy domains <app-id>
its dokploy domains <app-id> --watch
```

### `its dokploy domains create <applicationId>`
Add a domain to an application. Idempotent on duplicate names — use update/edit to mutate an existing record.
Flags: `--host` Domain hostname (e.g. app.example.com) · `--port` Container port (default: 3000) · `--https` Enable HTTPS (default: true) · `--cert` Certificate type (default: letsencrypt)
```bash
its dokploy domains create aB3xY7pL --host shop.example.com --port 3000 --https --confirm
its dokploy domains create <app-id> --host "app.example.com" --port 3000 --confirm
its dokploy domains create <app-id> --host "app.example.com" --port 3000 --json --confirm
```

### `its dokploy domains check [host]`
Inspect the live TLS certificate for a domain — issuer, validity window, days-to-expiry, SAN list. Hits the host directly, no Dokploy API. Use without args to check ALL domains across all apps.
Flags: `--warn-days` Days remaining below which to flag warn (default 30)
```bash
its dokploy domains check shop.example.com
its dokploy domains check shop.example.com --warn-days 21
its dokploy domains check "app.example.com"
```

### `its dokploy domains delete <domainId>`
Remove a domain. Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record.
Flags: `--confirm` Confirm deletion
```bash
its dokploy domains delete dM4tV9sC --confirm
its dokploy domains list aB3xY7pL
its dokploy domains delete <domain-id> --confirm
```

## env

### `its dokploy env <applicationId>`
Show environment variables for an application. Keys are visible by default; values are redacted unless --show-values is set.
Flags: `--show-values` Show actual values (otherwise redacted as ***)
```bash
its dokploy env <app-id>
its dokploy env <app-id> --watch
```

### `its dokploy env push <applicationId>`
Push an env file to an application. Upload local state to the upstream. Pass --dry-run to preview which keys would be written (no values, nothing saved).
Flags: `--file` Path to env file · `--force` Allow pushing an empty file (wipes ALL env on the app). Required because Dokploy keeps no env history — an accidental empty push is unrecoverable. · `--force-mask` Override the redaction-mask guard and write values like `***REDACTED***` verbatim. Almost never what you want — the guard exists to stop a masked round-trip clobbering real secrets
```bash
its dokploy env push aB3xY7pL --file ./.env.production --confirm
its dokploy env push <app-id> --file .env.production --confirm
its dokploy env push <app-id> --file .env.production --json --confirm
```

### `its dokploy env set <applicationId> <pairs>`
Set one or more env vars (KEY=value) without affecting others. For a secret, pass the bare KEY plus --from-file/--from-stdin instead of KEY=value: `KEY=$SECRET` on the command line is world-readable in /proc/<pid>/cmdline and lands in shell history. NB: a plain set updates the record only — on Docker Swarm the running container will NOT pick the change up until the service is recreated. Pass --deploy to recreate + verify (brief outage), or run `dokploy apps apply-env <app>` later. Pass --dry-run to preview which keys would change (no values, nothing saved).
Flags: `--from-file` Read the value for the single named KEY from this file (one trailing newline stripped) instead of argv. Use for secrets. · `--from-stdin` Read the value for the single named KEY from stdin instead of argv. Use for secrets. · `--deploy` After saving, recreate the swarm service (stop + deploy) and verify the new vars reached the container. Causes a brief outage. Without this, the change only lands in the record. · `--force-mask` Override the redaction-mask guard and write values like `***REDACTED***` verbatim. Almost never what you want — the guard exists to stop a masked round-trip clobbering real secrets
```bash
its dokploy env set aB3xY7pL LOG_LEVEL=debug --confirm
its dokploy env set aB3xY7pL LOG_LEVEL=debug NODE_ENV=production --deploy --confirm
its dokploy env set aB3xY7pL CLIENT_SECRET --from-file /dev/shm/sec --deploy --confirm
its dokploy env set <app-id> DEBUG=true --confirm
its dokploy env set <app-id> DEBUG=true --json --confirm
```

### `its dokploy env unset <applicationId> <keys>`
Remove one or more env vars by key, preserving all others. The inverse of `env set`. Record-only unless --deploy is passed. Pass --dry-run to preview which keys would be removed (nothing saved).
Flags: `--deploy` After saving, recreate the swarm service (stop + deploy) so the removal takes effect. Causes a brief outage.
```bash
its dokploy env unset aB3xY7pL LOG_LEVEL --deploy --confirm
```

### `its dokploy env pull <applicationId>`
Pull env vars from an application to a local file. Download upstream state to local.
Flags: `--file` Output file path
```bash
its dokploy env pull <app-id> --file .env.local
```

### `its dokploy env copy <srcApp> <dstApp>`
Securely copy env vars from one app to another. Reads the REAL values from <srcApp> and writes them to <dstApp> — the values NEVER touch stdout, JSON, or the transcript. The safe way to move secrets like GITHUB_APP_* between staging and prod. Pick keys with --keys K1,K2 or take everything with --all. Honours the redaction-mask guard (won't copy a masked value). Pass --dry-run to preview the set/unchanged/skipped classification without writing.
Flags: `--keys` Comma-separated list of keys to copy (e.g. K1,K2,K3) · `--all` Copy every key from the source app · `--deploy` After writing, recreate the destination's swarm service so the new vars go live. Causes a brief outage on the destination. · `--force-mask` Override the redaction-mask guard and write values like `***REDACTED***` verbatim. Almost never what you want — the guard exists to stop a masked round-trip clobbering real secrets
```bash
its dokploy env copy storefront storefront-staging --keys DATABASE_URL,REDIS_URL --confirm
its dokploy env copy storefront storefront-staging --all --confirm
```

### `its dokploy env reveal <applicationId> <key>`
Read ONE secret value to a 0600 file or the OS clipboard — never to stdout. For when a human genuinely needs a single value (e.g. paste into a GUI) without it landing in shell history or the transcript. stdout shows only `wrote <KEY> (<n> bytes) to <sink>`. Exactly one sink required. PEM values arrive single-line `\n`-escaped — unescape with `.replace(/\n/g,"\n")`.
Flags: `--to-file` Write the value to this path (created 0600 / owner-only) · `--to-clipboard` Copy the value to the OS clipboard instead of a file · `--clear-after` Seconds before the clipboard is wiped (0 disables). Only meaningful with --to-clipboard.
```bash
its dokploy env reveal aB3xY7pL DATABASE_URL --to-file ./secret.txt
its dokploy env reveal aB3xY7pL DATABASE_URL --to-clipboard --clear-after 30
```

## environments

### `its dokploy environments <projectId>`
List a project's environments with their environmentId, name and shared-variable count. Pass the projectId.

### `its dokploy environments env <environmentId>`
Show an environment's SHARED env vars. Keys are visible by default; values are redacted unless --show-values. Pass the environmentId (from `its dokploy environments <projectId>`).
Flags: `--show-values` Show actual values (otherwise redacted as ***)

### `its dokploy environments push <environmentId>`
Push an env file as an environment's SHARED env vars (replaces all). Upload local state to the upstream.
Flags: `--file` Path to env file · `--force` Allow pushing an empty file (wipes ALL shared env on the environment). Required because Dokploy keeps no env history — an accidental empty push is unrecoverable.
```bash
its dokploy environments push env_7hK2nQ --file ./shared.env --confirm
```

### `its dokploy environments pull <environmentId>`
Pull an environment's SHARED env vars to a local file. Download upstream state to local.
Flags: `--file` Output file path

### `its dokploy environments set <environmentId> <pairs>`
Set one or more SHARED env vars (KEY=value) on an environment without affecting the others.
```bash
its dokploy environments set env_7hK2nQ SENTRY_DSN=https://key@sentry.io/1 --confirm
```

## registries

### `its dokploy registries`
List configured container registries. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy registries
its dokploy registries --watch
```

## destinations

### `its dokploy destinations`
List configured backup destinations (S3/Wasabi). Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy destinations
its dokploy destinations --watch
```

## notifications

### `its dokploy notifications`
List configured notification channels. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy notifications
its dokploy notifications --watch
```

## dashboard

### `its dokploy dashboard`
Overview of all projects, applications, and databases. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy dashboard
its dokploy dashboard --watch
```

## mounts

### `its dokploy mounts <app>`
List mounts (bind/volume/file) for an application. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy mounts <app-id>
its dokploy mounts <app-id> --watch
```

### `its dokploy mounts add <app>`
Add a mount to an application (--type bind|volume|file). Use --ensure-host-path with bind to create the host directory.
Flags: `--type <bind|volume|file>` Mount type · `--src` Source: host path (bind), volume name (volume), or initial content path (file) · `--dst` Mount path inside the container · `--content` Inline file content (--type file) · `--content-file` Read --content from a local UTF-8 file (use for content > ~15KB — Windows command-line cap) · `--ensure-host-path` For --type bind: create the host directory on the swarm node and chown to uid 1000 (avoids 'bind source path does not exist' deploy failures). Requires SSH.
```bash
its dokploy mounts add storefront --type bind --src /srv/uploads --dst /app/uploads --ensure-host-path --confirm
its dokploy mounts add storefront --type file --dst /app/config.json --content-file ./config.json --confirm
its dokploy mounts add <app-id> --type bind --src /data --dst /app/data --confirm
its dokploy mounts add <app-id> --type bind --src /data --dst /app/data --json --confirm
```

### `its dokploy mounts update <mountId>`
Update an existing mount. PATCH semantics — only the supplied fields change.
Flags: `--src` New source (host path / volume name / file path) · `--dst` New mount path inside the container · `--content` New inline file content (file mounts) · `--content-file` Read --content from a local UTF-8 file (use for content > ~15KB — Windows command-line cap)
```bash
its dokploy mounts update mnt_4tV9sC --dst /app/data --confirm
its dokploy mounts update <mount-id> --src "/data" --dst "/app/data" --confirm
its dokploy mounts update <mount-id> --src "/data" --dst "/app/data" --json --confirm
```

### `its dokploy mounts remove <mountId>`
Remove a mount. Permanent — use --confirm.
Flags: `--confirm` Confirm removal
```bash
its dokploy mounts remove mnt_4tV9sC --confirm
its dokploy mounts remove <mount-id> --confirm
```

## webhook

### `its dokploy webhook check <app>`
Diff the Dokploy expected webhook against the GitHub repo's actual hooks. Catches the autoDeploy:true-but-no-webhook drift. Detects GitHub App installations (no per-repo hook needed).
```bash
its dokploy webhook check storefront
its dokploy webhook check <app-id>
```

### `its dokploy webhook setup <app>`
Create the GitHub webhook on the repo wired to the Dokploy auto-deploy endpoint. Idempotent — if a hook with the same URL already exists, it's left alone.
Flags: `--secret` Webhook secret (defaults to a stable string per applicationId)
```bash
its dokploy webhook setup storefront --confirm
its dokploy webhook setup <app-id> --confirm
its dokploy webhook setup <app-id> --json --confirm
```

### `its dokploy webhook <app>`
List GitHub webhooks on the repo backing this application. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy webhook list <app-id>
its dokploy webhook list <app-id> --watch
```

## nodes

### `its dokploy nodes`
List Docker Swarm nodes (host, availability, role, engine version).
```bash
its dokploy nodes
its dokploy nodes --watch
```

### `its dokploy nodes info <nodeId>`
Detailed info for a single swarm node (CPU, memory, labels, status).
```bash
its dokploy nodes info <node-id>
```

### `its dokploy nodes apps`
List swarm services (replicated apps) running across nodes.
```bash
its dokploy nodes apps
```

### `its dokploy nodes stats`
Live container resource stats across all swarm containers (CPU%, MemUsage, BlockIO, NetIO).
```bash
its dokploy nodes stats
```

## cluster

### `its dokploy cluster join-token`
Get the `docker swarm join` command for adding a manager or worker node. Pass --role manager|worker (default worker).
Flags: `--role <manager|worker>` Node role: manager or worker
```bash
its dokploy cluster join-token --role worker
its dokploy cluster join-token --role manager
```

## containers

### `its dokploy containers`
List ALL containers on the Dokploy host (not scoped to app). Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy containers
its dokploy containers --watch
```

### `its dokploy containers config <containerId>`
Get full Docker config for a container (env, mounts, network, labels).
```bash
its dokploy containers config <container-id>
```

### `its dokploy containers start <containerId>`
Start a container by ID (not app name). Lower-level than `apps start` — operates on a single container without re-deploying.
```bash
its dokploy containers start 3f2b1c94a8d1 --confirm
its dokploy containers list --confirm
its dokploy containers start <container-id> --confirm
its dokploy containers start <container-id> --json --confirm
```

### `its dokploy containers stop <containerId>`
Stop a container by ID (not app name). Lower-level than `apps stop` — operates on a single container without re-deploying.
```bash
its dokploy containers stop 3f2b1c94a8d1 --confirm
its dokploy containers list --confirm
its dokploy containers stop <container-id> --confirm
```

### `its dokploy containers restart <containerId>`
Restart a container by ID (not app name). Lower-level than `apps restart` — operates on a single container without re-deploying.
```bash
its dokploy containers restart 3f2b1c94a8d1 --confirm
its dokploy containers list --confirm
its dokploy containers restart <container-id> --confirm
its dokploy containers restart <container-id> --json --confirm
```

### `its dokploy containers kill <containerId>`
Kill a container by ID (not app name). Lower-level than `apps kill` — operates on a single container without re-deploying. Destructive — needs --confirm.
Flags: `--confirm` Confirm this destructive action
```bash
its dokploy containers kill 3f2b1c94a8d1 --confirm
its dokploy containers list --confirm
its dokploy containers kill <container-id> --confirm
```

### `its dokploy containers remove <containerId>`
Remove a container by ID (not app name). Lower-level than `apps stop` — operates on a single container without re-deploying. Destructive — needs --confirm.
Flags: `--confirm` Confirm this destructive action
```bash
its dokploy containers remove 3f2b1c94a8d1 --confirm
its dokploy containers list --confirm
its dokploy containers remove <container-id> --confirm
```

## maintenance

### `its dokploy maintenance disk`
Docker disk usage on the Dokploy host (Images / Containers / Volumes / Build Cache) including reclaimable space.
```bash
its dokploy maintenance disk
```

### `its dokploy maintenance web`
Dokploy web-server settings (server IP, HTTPS, certificate type, host).
```bash
its dokploy maintenance web
```

### `its dokploy maintenance traefik`
Global Traefik dynamic config (Dokploy-wide, not per-app). Use `apps traefik` for a single app's routing.
```bash
its dokploy maintenance traefik
```

### `its dokploy maintenance clean`
Reclaim disk on the Dokploy host. --target images|volumes|containers|builder|monitoring|all (destructive — requires --confirm). Default target is `images` (safest).
Flags: `--target <images|volumes|containers|builder|monitoring|all>` What to clean · `--confirm` Confirm the cleanup
```bash
its dokploy maintenance clean --target images --confirm
its dokploy maintenance clean --target all --confirm
its dokploy maintenance clean --target builder --confirm
```

### `its dokploy maintenance time`
Server time + timezone (sanity check for cron drift / TLS errors).
```bash
its dokploy maintenance time
```

## traefik

### `its dokploy traefik logs`
Tail the dokploy-traefik container logs over SSH. Useful for debugging 502/cert issues at the proxy layer.
Flags: `--tail` Lines to tail (default 200)
```bash
its dokploy traefik logs --tail 200
```

### `its dokploy traefik acme`
Read the Traefik acme.json from the dokploy-traefik container — surfaces every Let's Encrypt certificate the host knows about. Read-only over SSH.
```bash
its dokploy traefik acme
```

## github

### `its dokploy github providers`
List GitHub App installations configured in Dokploy.
```bash
its dokploy github providers
```

### `its dokploy github repos <githubId>`
Repos visible to a GitHub App installation. Pass the `githubId` from `github providers` (NOT the inner `gitProviderId` — different IDs). Accepts either and auto-resolves.
```bash
its dokploy github repos <github-id>
```

### `its dokploy github branches <owner> <repo>`
Branches in a GitHub repo (uses the GitHub App, no PAT needed).
Flags: `--githubId` Specific Dokploy GitHub provider ID (optional; default first match)
```bash
its dokploy github branches owner repo
```

## users

### `its dokploy users`
List users + roles in the active Dokploy organization. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy users
its dokploy users --watch
```

### `its dokploy users me`
Current user (the API token's owner) + org context + role.
```bash
its dokploy users me
```

### `its dokploy users invite`
Invite a user to the active Dokploy organisation by email (organization.inviteMember).
Flags: `--email` Invitee email address (required) · `--role <admin|member|user>` Initial role (user is an alias for member)
```bash
its dokploy users invite --email jane.smith@example.com --role member --confirm
its dokploy users invite --email jane.smith@example.com --confirm
its dokploy users invite --email jane.smith@example.com --json --confirm
```

### `its dokploy users remove <userId>`
Delete a Dokploy user account (requires --confirm; target must belong to the active organisation).
Flags: `--confirm` Confirm the removal
```bash
its dokploy users remove usr_9wD3kF --confirm
its dokploy users remove <user-id> --confirm
```

## orgs

### `its dokploy orgs`
Organizations the API key has access to. Surfaces the most common fields; pass --json for raw shape.
```bash
its dokploy orgs
its dokploy orgs --watch
```

### `its dokploy orgs active`
The currently active organization for the API key. Returns whichever record the API key currently targets.
```bash
its dokploy orgs active
```

## compose

### `its dokploy compose get <composeId>`
Get a docker-compose stack by composeId. Pass the id (or any natural identifier) as the positional arg.
```bash
its dokploy compose get <compose-id>
```

### `its dokploy compose services <composeId>`
List services declared inside a compose stack (compose.loadServices).
```bash
its dokploy compose services <compose-id>
```

### `its dokploy compose config <composeId>`
Show the resolved docker-compose YAML Dokploy will deploy (after env substitution).
```bash
its dokploy compose config <compose-id>
```

### `its dokploy compose deploy <composeId>`
Trigger a deploy on a compose stack. Trigger a fresh deploy from the wired source.
```bash
its dokploy compose deploy cP6rZ1hN --confirm
its dokploy compose deploy <compose-id> --confirm
its dokploy compose deploy <compose-id> --json --confirm
```

### `its dokploy compose stop <composeId>`
Stop a compose stack. Stop the resource. Use --confirm if the action is destructive.
```bash
its dokploy compose stop cP6rZ1hN --confirm
its dokploy compose stop <compose-id> --confirm
```

### `its dokploy compose redeploy <composeId>`
Redeploy a compose stack (rebuild + deploy). Redeploys the existing container; doesn't rebuild from source.
```bash
its dokploy compose redeploy cP6rZ1hN --confirm
its dokploy compose redeploy <compose-id> --confirm
its dokploy compose redeploy <compose-id> --json --confirm
```

### `its dokploy compose delete <composeId>`
Delete a compose stack permanently (requires --confirm). Stops the stack first, then removes the record from Dokploy.
Flags: `--confirm` Confirm the delete
```bash
its dokploy compose delete cP6rZ1hN --confirm
its dokploy compose list
its dokploy compose delete <compose-id> --confirm
```

### `its dokploy compose create <name> <projectId>`
Create a compose stack in a project. Creates the record only — set the source and compose file in the UI (or with `compose config`), then `compose deploy`.
Flags: `--app-name` Internal app name (lowercase, no spaces — defaults to a slug of the display name) · `--description` Optional description · `--type <docker-compose|stack>` Compose runtime
```bash
its dokploy compose create "Metrics" aB3xY7pL --confirm
its dokploy compose create "Metrics" aB3xY7pL --app-name metrics --type stack --confirm
```

## backup

### `its dokploy backup create`
Create a scheduled backup config. Postgres example: its dokploy backup create --db-type postgres --db-id <postgresId> --schedule '0 2,14 * * *' --prefix prod-postgres/ --destination <destinationId> --database ccd --keep 60.
Flags: `--db-type <postgres|mariadb|mysql|mongo|libsql|web-server>` Database engine (default: postgres) · `--db-id` Parent resource id (postgresId/mysqlId/...). Omit for web-server. · `--schedule` Cron expression, e.g. '0 2,14 * * *' · `--prefix` Destination path prefix, e.g. prod-postgres/ · `--destination` Destination id (its dokploy destinations list) · `--database` Database name to dump (default: web-server uses dokploy) · `--keep` keepLatestCount — how many backups to retain · `--disabled` Create the config disabled (default: enabled)
```bash
its dokploy backup create --db-type postgres --db-id dB8kW2nQ --schedule "0 3 * * *" --database shop --destination dst_2mN8vC --keep 14 --confirm
```

### `its dokploy backup get <backupId>`
Get a backup config by id (schedule, destination, prefix). Pass the id (or any natural identifier) as the positional arg.
```bash
its dokploy backup get <backup-id>
```

### `its dokploy backup update <backupId>`
Update a backup config (schedule, prefix, keep count, enabled). Only provided flags change. e.g. its dokploy backup update <id> --schedule '0 1 * * *' --keep 7.
Flags: `--schedule` Cron expression · `--prefix` Destination path prefix · `--keep` keepLatestCount · `--enabled <true|false>` Set enabled
```bash
its dokploy backup update bK5jF3wD --schedule "0 4 * * *" --keep 30 --confirm
its dokploy backup update bK5jF3wD --enabled false --confirm
```

### `its dokploy backup files <destinationId>`
List backup files present in a remote destination (S3/MinIO bucket etc.).
Flags: `--search` Path/prefix to list under (e.g. ccd-prod-postgres-tydlay). Empty lists the root.
```bash
its dokploy backup files <destination-id>
```

### `its dokploy backup restore`
Restore a backup file OVER a live database, streaming Dokploy's progress log. Destructive and irreversible — the target's current contents are replaced. Needs --confirm; use --dry-run first to see the exact payload without starting anything. Find the file with `its dokploy backup files <destinationId>`.
Flags: `--db-id` Target database ID · `--db-type <postgres|mysql|mariadb|mongo|libsql|web-server>` Database type · `--destination` Destination ID holding the backup file · `--file` Backup file key within the destination · `--database` Database name to restore into · `--backup-type <database|compose>` database (default) or compose · `--service` Service name — compose backups only · `--dry-run` Resolve and print the payload without restoring · `--confirm` Required — this overwrites the target database
```bash
its dokploy backup restore --db-id pg_2mN8vC --db-type postgres --destination dst_2mN8vC --file ccd-prod/2026-08-13.sql.gz --database ccd --dry-run
its dokploy backup restore --db-id pg_2mN8vC --db-type postgres --destination dst_2mN8vC --file ccd-prod/2026-08-13.sql.gz --database ccd --confirm
```

### `its dokploy backup run <backupId>`
Trigger a manual backup run for a given backup config (backup.manualBackup).
```bash
its dokploy backup run bK5jF3wD --confirm
its dokploy backup run <backup-id> --confirm
its dokploy backup run <backup-id> --json --confirm
```

### `its dokploy backup delete <backupId>`
Delete a backup configuration (requires --confirm). Does NOT delete stored backup files on the remote destination.
Flags: `--confirm` Confirm the delete
```bash
its dokploy backup delete bK5jF3wD --confirm
its dokploy backup list
its dokploy backup delete <backup-id> --confirm
```

## schedule

### `its dokploy schedule <id>`
List cron schedules attached to an application, compose stack, or the server.
Flags: `--type <application|compose|server>` Schedule type
```bash
its dokploy schedule <id>
its dokploy schedule <id> --watch
```

### `its dokploy schedule get <scheduleId>`
Get a schedule by id. Pass the id (or any natural identifier) as the positional arg.
```bash
its dokploy schedule get <schedule-id>
```

### `its dokploy schedule run <scheduleId>`
Trigger a schedule manually (schedule.runManually). Execute the named job/script.
```bash
its dokploy schedule run sQ2gH8mT --confirm
its dokploy schedule run <schedule-id> --confirm
its dokploy schedule run <schedule-id> --json --confirm
```

### `its dokploy schedule delete <scheduleId>`
Delete a schedule (requires --confirm). Permanent — use --confirm. Audit trail (if the upstream supports it) keeps the deletion record.
Flags: `--confirm` Confirm the delete
```bash
its dokploy schedule delete sQ2gH8mT --confirm
its dokploy schedule list
its dokploy schedule delete <schedule-id> --confirm
```

### `its dokploy schedule create <id> <name> <cron> <command>`
Create a cron schedule against an application, compose stack, or the server. The parent id field is derived from --type — passing the wrong one is accepted upstream and yields a schedule that never fires.
Flags: `--type <application|compose|server>` Schedule type · `--service` Compose service to run inside (compose schedules only) · `--shell <sh|bash>` Shell used to run the command · `--disabled` Create it switched off
```bash
its dokploy schedule create aB3xY7pL "nightly prune" "0 3 * * *" "bun run prune" --confirm
its dokploy schedule create cM9kQ2wT "db vacuum" "30 2 * * 0" "vacuumdb -az" --type compose --service postgres --confirm
```

## git

### `its dokploy git`
List all configured git providers across GitHub Apps, GitLab OAuth apps, and Bitbucket workspaces.
```bash
its dokploy git
its dokploy git --watch
```

### `its dokploy git setup`
Set up a new git provider. GitHub is UI-only (prints dashboard URL); GitLab/Bitbucket use credentials passed via flags.
Flags: `--type <github|gitlab|bitbucket>` Git provider type · `--name` Display name (any string — shows in Dokploy UI) · `--url` GitLab instance URL (default https://gitlab.com) · `--application-id` GitLab OAuth Application ID · `--secret` GitLab OAuth Application Secret · `--redirect-uri` GitLab OAuth redirect URI (must match the app config). Defaults to <DOKPLOY_URL>/api/providers/gitlab/callback. · `--group` GitLab group name (optional, scopes to a group) · `--username` Bitbucket username (for type=bitbucket) · `--app-password` Bitbucket app password — generate at https://bitbucket.org/account/settings/app-passwords/ · `--workspace` Bitbucket workspace slug (optional, scopes repo discovery) · `--dry-run` Print the planned request without sending
```bash
its dokploy git setup --type gitlab --name acme-gitlab --application-id 4f2b --secret <secret> --redirect-uri https://dok.example.com/api/providers/gitlab/callback --confirm
its dokploy git setup --type github --confirm
its dokploy git setup --type gitlab --confirm
its dokploy git setup --type bitbucket --confirm
```

### `its dokploy git delete <id>`
Remove a git provider through gitProvider.remove. --type identifies the supplied ID.
Flags: `--type <gitlab|bitbucket|git>` Git provider type · `--confirm` Confirm the delete
```bash
its dokploy git delete gL7bN4vX --type gitlab --confirm
its dokploy git list
its dokploy git delete <id> --type gitlab --confirm
```
