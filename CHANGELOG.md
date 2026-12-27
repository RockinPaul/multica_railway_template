# Changelog

## 2026-12-27 — Multica v0.17.4

- `backend` and `frontend` run `ghcr.io/multica-ai/multica-backend:v0.17.4` and `multica-web:v0.17.4` (were v0.14.0), across twelve releases (v0.14.1 to v0.17.4).
- **270 forward-only migrations**, `763_workspace_object_purge` to `1054_project_member_chat_workspace_idx`, run on the backend's first start. None drops a table or column.
- **Security fixes since v0.14.0:** a workspace-bound personal access token stays inside its workspace on routes that resolve the workspace themselves (v0.15.0); plugin bridge paths that the URL parser would normalise are refused (v0.14.1); MCP OAuth redirect URIs with userinfo, an empty fragment or a non-public IP address are rejected (v0.17.1); a remote sign-in link stops working once its login has succeeded (v0.16.0); agent output and comment scanning mask Hugging Face, npm, xAI, DigitalOcean and Shopify tokens. The backend image moves from Alpine 3.21, which is end of life, to 3.24.
- **Two-step verification and passkeys (v0.17.3)** stay off until `FF_TWO_FACTOR_AUTH=true` is set on `backend`. Authenticator apps also need `MULTICA_TWO_FACTOR_SECRET_KEY`, a base64-encoded 32-byte key (`openssl rand -base64 32`) that must stay the same for the life of the deployment. Passkeys are bound to the frontend host; set `MULTICA_PASSKEY_RP_ID` before anyone adds one if they should cover a parent domain, because changing it later makes every existing passkey unusable.
- **One backend replica.** From v0.17.2 the backend refuses to start when `MULTICA_BACKEND_REPLICAS` is above 1 and `REDIS_URL` is missing or unusable. The template sets neither and runs one replica, so nothing changes. If you scale `backend` out, give every replica the same `REDIS_URL`: without a shared Redis, live updates only reach the people connected to the replica that made the change.
- **API:** `GET /api/issues?open_only=true` now answers 400 (v0.17.3). Use `status_categories=unstarted,started` and page with `limit` and `offset`.
- **MCP (v0.15.0):** the backend serves an MCP gateway with OAuth 2.1 sign-in and scoped personal access tokens. `frontend` proxies `/mcp`, `/oauth/*` and the OAuth discovery documents under `/.well-known/`, which advertise the frontend domain, so an MCP client connects to `https://YOUR-FRONTEND-DOMAIN/mcp`.
- New optional variables, none set by the template and none needed: `FF_TWO_FACTOR_AUTH`, `MULTICA_TWO_FACTOR_SECRET_KEY`, `MULTICA_PASSKEY_RP_ID`, `MULTICA_AUTOPILOT_SCHEDULE_JITTER`, `MULTICA_TASK_MESSAGE_SLOW_FLUSH_INTERVAL`, and the hourly API limits `RATE_LIMIT_API_PAT_PER_HOUR`, `RATE_LIMIT_API_SESSION_PER_HOUR`, `RATE_LIMIT_API_TASK_PER_HOUR` and `RATE_LIMIT_API_UNAUTHENTICATED_PER_HOUR` (only used with `REDIS_URL`).
- **Sign-in limit, unchanged but worth knowing:** the backend allows 5 sign-in code requests and 20 code checks per minute for each address that connects to it, and every browser reaches it through `frontend`, so all users share those limits. Raise them with `RATE_LIMIT_AUTH` and `RATE_LIMIT_AUTH_VERIFY` on `backend` if a team signs in at the same time.
- `DO_NOT_TRACK=true` stays baked into `Dockerfile`.

### Upgrading an existing deployment

1. **Back up `pgvector`.** The migrations are forward-only; a rollback means restoring the backup, not redeploying the old image.
2. Apply the update from Railway's banner. Both services redeploy; nothing compiles. `/readyz` passes once the migrations have run, and until then the previous deployment keeps serving.
3. Existing sessions and personal access tokens stay valid (`JWT_SECRET` does not change).
4. Upgrade the Multica CLI on machines running the daemon.

Rehearsed on Railway on 2026-12-27 on two one-click deploys of the v0.14.0 template.

- **In place:** a user signed in with a code from the backend log, and a workspace and an issue were created on v0.14.0; then both services moved to this release on the same volumes. Both healthchecks passed, the backend migrated to `1054` in under 20 seconds and `/readyz` reported `db` and `migrations` ok. The pre-upgrade session token still worked (a bad one got 401), the old issue was listed and a new one created, a fresh sign-in code verified, `open_only=true` answered 400, and the frontend served `/` and proxied `/api/me`, `/mcp` (401 without a token) and the OAuth discovery documents.
- **Fresh install:** both services were switched to this release before their first boot, so the backend applied every migration on an empty database. Sign-in, a new workspace and a new issue worked, and the issue arrived as an `issue:created` event on a WebSocket opened through the frontend domain.
- With seven sign-in code requests in a row for seven addresses through the frontend, the sixth and seventh got 429.

## 2026-12-02 — Multica v0.14.0

- `backend` and `frontend` run `ghcr.io/multica-ai/multica-backend:v0.14.0` and `multica-web:v0.14.0` (were v0.10.0), across four minor releases (v0.11.0 to v0.14.0).
- **102 forward-only migrations**, `661_chat_task_supplement` to `762_issue_blocker_stage_covers_manual`, run on the backend's first start. None drops a table or column.
- **Auth hardening (v0.14.0):** sign-in codes are stored as an HMAC digest bound to the email (keyed from `JWT_SECRET` unless `MULTICA_VERIFICATION_CODE_SECRET` is set), with 5 attempts per code and a 15-minute lockout after 10 failures in a row; CLI login callbacks are limited to loopback (`ALLOW_PRIVATE_CLI_CALLBACK` opts into private addresses); Google OAuth `state` is single use; an agent run acts with the lowest role among the people behind it, and runs a removed member started stop. `APP_ENV` other than `development`, `dev`, `local` or `test` now counts as production; the template sets `production`.
- **Guests:** a workspace role limited to shared projects. Upstream warns that once a workspace has a guest, rolling back is only safe to a release that understands guests, and never by running down migrations.
- New optional variables, none set by the template and none needed: `ACCESS_ALLOWED_EMAILS` (only these accounts may use the instance), `MULTICA_DATA_KEY_KMS_KEY_ID` (encrypts agent env, arguments and MCP configs at rest with AWS KMS; unset keeps them in plaintext and logs a warning), `AUTH_TOKEN_TTL`, `MULTICA_VERIFICATION_CODE_SECRET`, and `RATE_LIMIT_TRUSTED_PROXIES` (only used with `REDIS_URL`).
- Live co-editing of Docs and issue descriptions needs upstream's new optional `collab` service plus `COLLAB_SECRET`. This template does not deploy it; leave `COLLAB_SECRET` unset, and Docs save through the API as before. Setting the secret without the service makes every doc wait 8 seconds before it falls back.
- `DO_NOT_TRACK=true` stays baked into `Dockerfile`.

### Upgrading an existing deployment

1. **Back up `pgvector`.** The migrations are forward-only; a rollback means restoring the backup, not redeploying the old image.
2. Apply the update from Railway's banner. Both services redeploy; nothing compiles. `/readyz` passes once the migrations have run, and until then the previous deployment keeps serving.
3. Existing sessions and personal access tokens stay valid (`JWT_SECRET` does not change). Codes are now stored as digests, so a sign-in code requested just before the upgrade may not verify afterwards; request a new one.
4. Upgrade the Multica CLI on machines running the daemon. If a daemon signs in through a CLI callback on a private (non-loopback) address, set `ALLOW_PRIVATE_CLI_CALLBACK=true` on `backend`.

Rehearsed on Railway on 2026-12-02: a one-click deploy of the v0.10.0 template (migrations at `660_inbox_item_snoozed_at`), a user signed in with a code from the backend log, a workspace and an issue created; then both services moved to this release on the same volumes. Both healthchecks passed, the backend migrated to `762` and `/readyz` reported `db` and `migrations` ok. The pre-upgrade session token still worked (a bad one got 401), the old issue was listed and a new one created, a fresh sign-in code verified, and the frontend served `/` and proxied `/api/me`.

## 2026-11-16 — Multica v0.10.0

- `backend` and `frontend` run v0.10.0 (were v0.7.2); this entry was added on 2026-12-02, the update itself shipped without one.
- Forward-only migrations up to `660`. Legacy anonymous local-file entry points are disabled; attachments are served through authenticated routes. Optional GitHub App setup now also needs `GITHUB_APP_CLIENT_ID` and `GITHUB_APP_CLIENT_SECRET`, with the callback at `https://YOUR-BACKEND-DOMAIN/api/github/setup`.

## 2026-11-02 — Multica v0.7.2

- `backend` and `frontend` run `ghcr.io/multica-ai/multica-backend:v0.7.2` and `multica-web:v0.7.2` (were v0.6.3).
- **Security fixes since v0.6.3:** machine credentials can no longer mint long-lived tokens; daemon routes enforce runtime ownership; task tokens are rejected for another workspace; private chat content stays with the session owner over realtime and REST; the web image moves to patched Node 22.23.4.
- New optional variables, none required: `WORKSPACE_CREATION_ALLOWED_EMAILS` (only these addresses may create workspaces), `GOOGLE_ANALYTICS_ID` (off when empty), `MULTICA_WECOM_DEFAULT_LOCALE`. `DO_NOT_TRACK=true` still stops telemetry and stays baked in.
- v0.7.2 refuses legacy DSH runtime profiles on the daemon and shows the bridge migration steps in its refusal notice.

### Upgrading an existing deployment

Nothing to change. **Back up `pgvector` first**: `backend` applies forward-only migrations on its first start, so a rollback to v0.6.3 means restoring the backup.

## 2026-10-16 — Multica v0.6.3

- `backend` and `frontend` run `ghcr.io/multica-ai/multica-backend:v0.6.3` and `multica-web:v0.6.3` (were v0.6.2).
- **Security fix: removed members kept live updates.** On v0.6.2 a member removed from a workspace kept their open realtime connection and went on receiving that workspace's events. v0.6.3 closes their socket when they are removed and stops their notifications. Verified locally: on v0.6.2 a removed member's open socket received an issue created after the removal; on v0.6.3 the server closed the socket and the member's API requests to the workspace failed.
- Also in this release: per-run cost and token details in the run log, project workflows (columns and handoffs), tasks that were claimed but never delivered to a daemon go back to the queue, and cache cleanup no longer deletes tracked folders such as `.next`. No new variables.

### Upgrading an existing deployment

Nothing to change. **Back up `pgvector` first**: `backend` applies ten forward-only migrations on its first start (`573_issue_workflow` to `582_issue_workflow_default_index`, under a second on a small database), and the v0.6.2 backend does not work correctly against the migrated schema (inviting a member failed in testing), so a rollback means restoring the backup. Verified locally with the template's variables: a v0.6.2 database with a workspace and an issue upgraded in place, `/readyz` reported ok, the existing session token still worked, the old issue was listed and new ones could be created. A fresh database on v0.6.3 migrates and works the same. The `frontend` image was not run here (its Dockerfile is unchanged upstream); check the web app loads after the update.

## 2026-10 — Multica v0.6.2

- `backend` runs `ghcr.io/multica-ai/multica-backend:v0.6.2` and `frontend` runs `ghcr.io/multica-ai/multica-web:v0.6.2` (both were v0.4.41).
- Security fixes since v0.4.41 include Next.js advisories in the web image, upgraded Alpine OpenSSL packages, and a channel fix that refuses an inbound turn from a member who may not run the agent.
- **Telemetry stays off.** v0.4.44 added a daily anonymous deployment snapshot to `telemetry.multica.ai`, on by default, that `ANALYTICS_DISABLED` does not cover. `Dockerfile` now sets `DO_NOT_TRACK=true`, so it stays off on new and existing deployments. Set `DO_NOT_TRACK=false` on `backend` to opt in.
- New optional backend variables, all off when unset: `DISABLE_WORKSPACE_CREATION`, `REDIS_URL`, `MULTICA_LLM_DISABLE_THINKING`, and the DingTalk and Telegram integration keys. See upstream's `SELF_HOSTING_ADVANCED.md`.

### Upgrading an existing deployment

Your data stays. **Back up `pgvector` first**: the new `backend` applies 119 forward-only migrations on its first start (up to `572_channel_typing_abandoned_idx`; about a second on a small database). Rolling back the deployment does not undo them. The old v0.4.41 backend still starts against the migrated database and reports `/readyz` ok, so a rollback looks healthy while it runs against a schema it does not know; a real rollback means restoring the backup.

1. Apply the update from Railway's banner. Both services redeploy; nothing compiles.
2. Check `https://<backend-domain>/readyz` returns `{"status":"ok","checks":{"db":"ok","migrations":"ok"}}`. Existing sessions and personal access tokens stay valid because `JWT_SECRET` does not change.
3. **Runtimes**: upgrade the Multica CLI on machines running the daemon (`brew upgrade multica`). The v0.6 daemon refuses OpenCode older than 1.1.54, because older builds leave a native module in the shared temp directory on every run until the disk fills; upgrade OpenCode on runtimes that use it.
4. `ALLOW_SIGNUP=false` no longer stops a signed-in user from creating another workspace. Set `DISABLE_WORKSPACE_CREATION=true` on `backend` if you want that locked down too. Invited emails can now sign up while `ALLOW_SIGNUP=false`.

## 2026-09 — Multica v0.4.41 from upstream images

**Read "Upgrading an existing deployment" below before applying this update.**

- `backend` runs the upstream image `ghcr.io/multica-ai/multica-backend:v0.4.41` and `frontend` runs `ghcr.io/multica-ai/multica-web:v0.4.41`. Previously this repo vendored a Multica source snapshot from 2026-04-25 (v0.2.16) and Railway compiled both services on every deploy. Deploys now take about a minute instead of ten to fifteen per service.
- Removed: the vendored source tree, `railway/backend.railway.json` and `railway/frontend.railway.json` (Config-as-Code, deprecated by Railway and never wired into the template), and `railway/README.md` (now `TEMPLATE_OVERVIEW.md`).
- Removed template variable `NEXT_PUBLIC_APP_VERSION` on `frontend`. It was a build-time value; the image carries its own version.
- Fixed: `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `GOOGLE_CLIENT_ID`, and `GOOGLE_CLIENT_SECRET` defaulted to a single space. The backend does not trim `RESEND_API_KEY`, so every fresh deploy answered "failed to send verification code" (HTTP 500) at login until the deployer cleared the value, and `GOOGLE_CLIENT_ID` reached the web app as a space. They now default to empty.
- New on `backend`: `MULTICA_DAEMON_SERVER_URL=https://${{backend.RAILWAY_PUBLIC_DOMAIN}}`, so the runtime setup page in the web app shows a `multica setup self-host` command that points the daemon at the backend instead of the frontend.
- New optional variables, empty by default: `NEXT_PUBLIC_WS_URL` on `frontend` and `COOKIE_DOMAIN` on `backend`, for deployments where the browser reaches the backend host directly (custom subdomains of one domain). Not needed on Railway domains: realtime updates work through the frontend proxy, verified on v0.4.41.

### Upgrading an existing deployment

Your data stays. Railway's update redeploys `frontend` and `backend` by pulling the upstream images named in the new Dockerfiles; it never touches `pgvector`, its volume, or the uploads volume.

**Back up `pgvector` first** (Railway → pgvector service → Backups → Create backup, or `railway connect pgvector` and `pg_dump`). The update is one-way: Multica's migrations are forward-only. Rolling back the `backend` deployment in Railway does not undo them. In the rehearsal the old v0.2.16 server did start against the migrated database and even reported `/readyz` ok, but it logged errors such as `column "last_heartbeat_at" does not exist` and parts of the app stop working. A real rollback means restoring the backup, then rolling back both deployments.

1. **Migrations run themselves.** On its first start the new `backend` applies every migration added since April, 405 of them (74 to 479). In the rehearsal on a small database this took a few seconds. The `/readyz` healthcheck stays red until `db` and `migrations` both report `ok`, so Railway keeps the old deployment live if the migration fails; check the backend logs in that case.
2. **Apply the update** from the banner Railway shows on the project. Both services redeploy. Nothing compiles anymore, so in the rehearsal both were live 55 seconds after the update started.
3. **Check** `https://<backend-domain>/readyz` returns `{"status":"ok","checks":{"db":"ok","migrations":"ok"}}` and open the frontend. Existing sessions and personal access tokens stay valid, because `JWT_SECRET` does not change. Workspaces and issues created on v0.2.16 were all present after the rehearsal upgrade.
4. **Optional variable cleanup** on `backend`: if `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `GOOGLE_CLIENT_ID`, or `GOOGLE_CLIENT_SECRET` still hold a single space, clear them (or set real values). Add `MULTICA_DAEMON_SERVER_URL=https://${{backend.RAILWAY_PUBLIC_DOMAIN}}` so the web app shows the right daemon setup command. On `frontend`, `NEXT_PUBLIC_APP_VERSION` can be deleted.
5. **Runtimes**: upgrade the Multica CLI on machines running the daemon (`brew upgrade multica`) so it matches the server release.
