# yaab-api

Fastify 5 backend for yaab (https://yaab.thewheeliebois.com). It provides username/password accounts with admin approval, per-user army sync, one opaque per-user state bag, a per-user card-back image library, bug-report intake with attachments, and a Tabletop Simulator export proxy. Node 22 ESM, Postgres 17 (`yaab_db`), argon2id.

This file is the server contract and how the server works. What to know before touching it is in [CLAUDE.md](CLAUDE.md); reversed decisions are in [docs/DECISIONS.md](docs/DECISIONS.md). Client-side behaviour lives in the app repo: [AUTH](../app/docs/AUTH.md), [AUTH-GATE](../app/docs/AUTH-GATE.md), [SYNC](../app/docs/SYNC.md), [ADMIN_API](../app/docs/ADMIN_API.md), [CARDS_IMAGES_API](../app/docs/CARDS_IMAGES_API.md), [TTS-EXPORT](../app/docs/TTS-EXPORT.md).

The container is `yaab-api` on the external Docker network `web`, port 3000, no published ports. The host Caddy reaches it as `yaab-api:3000` and **strips the `/api` prefix** (`handle_path /api/*`), so routes register as `/auth/login`, not `/api/auth/login`. It reaches Postgres at host `postgres`.

## Layout

| File | Purpose |
|---|---|
| `server.js` | Entry. Registers `@fastify/cookie`, `@fastify/rate-limit` (`global: false`) and `@fastify/multipart` (used only by `POST /bugs`); `trustProxy: true`, global `bodyLimit` 2 MB. Attaches the pg pool `'error'` listener, sets the app error handler, decorates `req.user`, runs the session-loading `preHandler` (with sliding renewal), mounts every route module, exposes `/healthz`. On start: `waitForDb()`, `migrate()`, one `pruneSessions()` and one signup sweep, then a 24 h prune timer and a 5 min signup-sweep timer, then `listen`. SIGINT/SIGTERM close the server and the pool. |
| `db.js` | `pg.Pool` (max 10), `query()`, `waitForDb()` (30 tries, 1 s apart), `migrate()`, and the `SCHEMA` DDL string. |
| `sessions.js` | `COOKIE_NAME`, `SESSION_TTL_MS`, `SESSION_RENEW_AFTER_MS`; `createSession`, `loadSession`, `touchSession`, `pruneSessions`, `deleteSession`, `deleteAllUserSessions`, `cookieOpts`, `clearCookieOpts`. |
| `auth.js` | All `/auth/*` routes; argon2id hashing, recovery codes, the pending-account cap. |
| `limits.js` | `perUserLimit(max, window, message?)` route options (per-user key, IP fallback, `hook: 'preHandler'`), `userOrIpKey`, `publicError(status, error)`. |
| `http.js` | `reject(reply, status, error)`, `requireUser(req, reply, error?)` (401), `requireAdmin` (401/403). `NOT_SIGNED_IN` (`Not signed in.`) is the wording armies, state and auth pass; everything else answers `unauthorized`. |
| `validate.js` | `ID_RE`, `USERNAME_RE`, `isNumericId` (at most 18 digits), `parseTs`, `clampedTs`, `asNumber` (pg BIGINT string to number). |
| `lww.js` | `lwwUpsertSql(...)`: the one last-write-wins upsert template used by `PUT /armies/:id` and `PUT /state`. |
| `armies.js`, `state.js` | `/armies*` and `/state`. |
| `images.js` | `/images*`: per-user card-back library. |
| `admin.js` | `/admin/*`: approve/revoke users, list/delete images, manage bug reports, the two banner counters, attachment streaming. |
| `bugs.js` | `POST /bugs` only (any signed-in user). |
| `attachments.js` | Bug-report attachment storage under `BUG_ATTACH_DIR`: MIME allowlist (raster images and video, never SVG), streaming write (`wx`, mode `0640`), path gate, free-space probe, removal. |
| `export.js` | `POST /export/tts`: signed-in proxy to Yellowscribe. No DB. |
| `mail.js` | `notify(subject, text)`: fire-and-forget POST to the shared `mailer` service. Silently skipped when `MAILER_URL` or `MAILER_TOKEN` is unset; never throws. |
| `signup-notify.js` | `notifyPendingSignups()` / `kickSignupNotice()`: the operator's "new pending account" mail, coalesced to at most one an hour through the `notify_state` table. |
| `Dockerfile` | Two-stage `node:22-bookworm-slim`: the build stage installs native build deps and runs `npm ci --omit=dev`; the runtime stage runs as user `node`, `EXPOSE 3000`, `CMD ["node","server.js"]`. |
| `package.json`, `package-lock.json` | ESM, Node 22 or later. Deps: fastify 5, @fastify/cookie 11, @fastify/rate-limit 10, @fastify/multipart 9, pg 8, argon2 0.41. The lock is committed and the build uses `npm ci`. |

## Endpoints

JSON in and out unless noted. The session cookie is `yaab_sid`.

### Rate limits

`@fastify/rate-limit` is registered with `global: false`, so only these routes are limited. Counters live in process memory and reset on restart.

| Route | Limit | Key | Over the limit |
|---|---|---|---|
| `POST /auth/register`, `/auth/login`, `/auth/recover` | 5 / min | client IP | plugin default `429 { statusCode, error: "Too Many Requests", message }` |
| `POST /auth/change-password` | 5 / min | user id (IP if anonymous) | same default shape |
| `POST /bugs` | 5 / hour | user id (IP if anonymous) | `429 { error: "Too many reports sent. Try again in …" }` |
| `POST /export/tts` | 6 / min | user id (IP if anonymous) | plugin default shape |
| `POST /images` | 30 / hour | user id (IP if anonymous) | `429 { error: "Too many image uploads. Try again in …" }` |

Per-user limits go through `perUserLimit()`, which sets `hook: 'preHandler'`. IPs come from `X-Forwarded-For` (`trustProxy: true`). Caddy overwrites that header, so WAN clients cannot choose their key. A container on `web` that calls `yaab-api:3000` directly can; one that sends no header (blacklibrary) is keyed on its own container address, so all its sign-ins share one bucket.

### Errors

The app error handler answers every status 500 or above (or an error with no status, such as a Postgres error) with `{ error: "internal" }` and logs the stack, so no driver message, SQLSTATE or constraint name reaches a client. A thrown 4xx carrying `publicBody` (`limits.js` `publicError`) sends that body. Every other 4xx (invalid JSON, body too large, the auth routes' 429) goes to Fastify's default handler and keeps `{ statusCode, code?, error, message }`. Handlers that send their own `{ error }` are unaffected.

### Health

`GET /healthz` returns `200 { ok: true }`. It does not touch the database; it proves the process is up and nothing more.

### Auth

| Method | Path | Auth | Body | Success | Errors |
|---|---|---|---|---|---|
| POST | `/auth/register` | none | `{ username, password }` | `200 { username, recoveryCode, pending: true }`; sets **no** cookie | `400` bad input, `409` name taken (also when a concurrent registration wins), `503` sign-ups paused (25 accounts already pending) |
| POST | `/auth/login` | none | `{ username, password }` | `200 { username, is_admin }` + cookie | `400` missing fields or a username failing the format, `401` invalid credentials, `403 { error: "pending_approval" }`, `403 { error: "revoked" }` |
| POST | `/auth/logout` | none | none (clients send `{}`) | `204`, clears the cookie, deletes the session row | none |
| GET | `/auth/me` | session | none | `200 { username, is_admin }` | `401` not signed in; a revoked user's session also reads as `401` |
| POST | `/auth/recover` | none | `{ username, recoveryCode, newPassword }` | `200 { username, recoveryCode }` (a NEW code) + cookie; deletes all the user's other sessions | `400`, `401` invalid code, `403 pending_approval`, `403 revoked` |
| POST | `/auth/change-password` | session | `{ oldPassword, newPassword }` | `200 { ok: true }`; deletes every session except the current one | `400`, `401` (not signed in, or wrong old password), `429` |

- `username` matches `/^[A-Za-z0-9_.-]{3,32}$/`, checked on register and also on login and recover before the value reaches Postgres (a NUL byte used to produce a raw 500). Usernames are unique case-sensitively. `password` and `newPassword` are 8 to 256 characters with no complexity rules.
- Login and recover run an argon2 verify against a dummy hash when the user does not exist, so timing does not reveal which usernames exist. The 403 states come after credential verification for the same reason. Register's `409` does reveal that a name exists; only login is existence-blind.
- **Registration brakes.** Register is refused with `503` once 25 accounts are pending (`approved = FALSE AND revoked = FALSE`), checked before the argon2 work; nothing prunes pending rows, so approving or revoking reopens sign-ups. The operator mail is coalesced to at most one an hour in `signup-notify.js`: the first registration in a quiet hour mails at once (`[yaab] Access request: <name>`); later ones are batched and the 5-minute sweep sends `[yaab] N new accounts awaiting approval` once the hour is up. State is the `notify_state` row, so restarts neither re-send nor forget. The reason is the mailer's shared Gmail relay (about 500 a day), which backup and login-watch alerts also use. Known gaps: a mail the mailer fails to deliver still uses the slot, and an INSERT that commits after a concurrent claim can be skipped by the watermark. The admin pending banner always shows the true count.

### Armies

All need a session. The global `bodyLimit` is 2,000,000 bytes.

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| GET | `/armies` | none | `200 [{ id, name, updated_at }]`, newest `updated_at` first | `401` |
| GET | `/armies/:id` | none | `200 { id, name, payload, updated_at }` | `400` bad id, `401`, `404` |
| PUT | `/armies/:id` | `{ name, payload, updated_at }` | `200 { id, updated_at, applied }` | `400` bad id, name or payload; `401`; `403` the id belongs to another user |
| DELETE | `/armies/:id` | none | `204` | `400` bad id, `401` |

Caps: `name` at most 200 characters, `payload` at most 1,000,000 characters, `id` matches `/^[A-Za-z0-9_-]{1,128}$/`.

### State (one opaque bag per user)

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| GET | `/state` | none | `200 { payload, updated_at }`, or `200 null` when no row exists | `401` |
| PUT | `/state` | `{ payload, updated_at }` | `200 { updated_at, applied }` | `400` bad payload, `401` |

`payload` is at most 1,000,000 characters. Timestamp handling is identical to armies (see Last-write-wins).

### Images (card-back library)

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| GET | `/images` | none | `200 [{ id, name, dataUrl, addedAt }]`, newest first | `401` |
| POST | `/images` | `{ name, dataUrl }` | `200 { id, name, dataUrl, addedAt }` | `400` bad input, `401`, `409 { error: "limit", limit, count }` over the cap, `413` image too large, `429` |
| DELETE | `/images/:id` | none | `204` | `401`, `404` (also when the row belongs to another user, so existence is never leaked) |

`name` is 1 to 200 characters (trimmed). `dataUrl` is at most 7,000,000 characters (about 5 MB of binary) and must start `data:image/(png|jpeg|jpg|webp|gif|svg+xml);base64,`; nothing after the prefix is decoded. The library cap is 30 images per user; the count and insert run in one transaction under `pg_advisory_xact_lock(user_id)`. `POST` has a route-level `bodyLimit` of 10,000,000. `id` is a JS number (BIGSERIAL through `asNumber`), `addedAt` is ms-epoch. Numeric `:id` params here and under `/admin/*` match `/^[0-9]{1,18}$/`; a longer id is a `404`, not a Postgres out-of-range 500.

### Bugs

| Method | Path | Auth | Body | Success | Errors |
|---|---|---|---|---|---|
| POST | `/bugs` | session | JSON `{ kind?, title, description, diagnostics?, email? }`, or `multipart/form-data` with the same text fields and one optional `attachment` file part (image or video, at most 50 MB) | `200 { id }` | `400` empty, oversized or malformed field (or a bad upload), `401`, `413` file too large or the user's attachment quota full, `415` not an image or video (SVG is refused on purpose), `429` rate limit or open-report cap, `507` disk low |

`kind` is `bug` or `feature` (anything else becomes `bug`). Caps: `title` 200, `description` 4000, `email` 254. `diagnostics` over 16,000 characters is **truncated** to 16,000 (ending `…(truncated by server)…`), not refused. The multipart `fieldSize` is 64 KiB in bytes, so both paths truncate the same way. `email` is optional and used only to tell the reporter the report was resolved; a malformed address is rejected with `400`. The route sends no mail on submission.

Abuse limits (each report can write a 50 MB file to the host's root filesystem and queues work for the hourly fixer):

| Limit | Value | Answer |
|---|---|---|
| Reports per user | 5 / hour (route rate limit) | `429 { error }` |
| Open (`fixed = FALSE`) reports per user | 10 | `429 { error }` |
| Attachment bytes per user | 200 MB, summed over every row that still has a file | `413 { error }` |
| Free space on `BUG_ATTACH_DIR` (`fs.statfs`, multipart requests only) | refuse below 2 GB | `507 { error }`; JSON reports still go through |

The open-count, quota and disk checks run once before any upload is read, and the count and quota run again inside the INSERT's transaction under `pg_advisory_xact_lock(7301, hashtext(username))` (a different key space from the images cap's one-bigint lock). An attachment that would cross the quota is unlinked before the `413`. If `statfs` fails the floor is skipped with a `warn` log. Limits key on the `username` snapshot, because `bug_reports` has no user FK (reports survive revoke or deletion).

### Admin

Every route needs `req.user.is_admin`: `401` when anonymous, `403 { error: "forbidden" }` when signed in but not an admin. Timestamps are ms-epoch.

| Method | Path | Success | Errors |
|---|---|---|---|
| GET | `/admin/users` | `200 [{ username, approved, revoked, is_admin, created_at, approved_at, approved_by, image_count }]`, newest first | `401`, `403` |
| POST | `/admin/users/:username/approve` | `200 { ok: true }`; sets `approved=TRUE, revoked=FALSE, revoked_at=NULL, approved_at=now(), approved_by=<admin>`. Also reinstates a revoked user | `404` |
| POST | `/admin/users/:username/revoke` | `200 { ok: true }`; sets `revoked=TRUE, revoked_at=now()`, then deletes every session row for that user | `404`, `403 cannot revoke admin` |
| GET | `/admin/users/pending-count` | `200 { count }` of `approved=FALSE AND revoked=FALSE` | |
| GET | `/admin/images` | `200 [{ id, owner, name, dataUrl, addedAt }]` across all users, newest first, no pagination | |
| DELETE | `/admin/images/:id` | `204` | `404` |
| GET | `/admin/bugs` | `200 [{ id, username, kind, title, description, diagnostics, fixed, fixed_at, fixed_by, fixed_note, created_at, attachment_url, attachment_mime, attachment_size }]`, newest first, no pagination. `attachment_url` is derived (`/api/admin/bugs/<id>/attachment`) or null | |
| GET | `/admin/bugs/open-count` | `200 { count }` of `fixed = FALSE` (escalated ones included) | |
| GET | `/admin/bugs/:id/attachment` | the file, streamed with its MIME, `nosniff`, `Content-Disposition: inline` and a sandbox CSP (Caddy sets an equivalent CSP for this path, because its site-wide `header` would replace the API's) | `404` |
| POST | `/admin/bugs/:id/fix` | optional `{ note }` (trimmed, empty stored as NULL, at most 4000 characters); `200 <updated record>`; sets `fixed=TRUE, fixed_at=now(), fixed_by=<admin>, fixed_note` | `400 note too long`, `404` |
| POST | `/admin/bugs/:id/unfix` | `200 <updated record>`; clears the four `fixed_*` columns | `404` |
| DELETE | `/admin/bugs/:id` | `204`; also removes the attachment file | `404` |

Revoke refuses `is_admin` targets, and there is no promote route: admins are made in SQL, so a compromised admin account cannot hand the keys out.

### Export

| Method | Path | Auth | Body | Success | Errors |
|---|---|---|---|---|---|
| POST | `/export/tts` | session | raw `application/octet-stream`, at most 1 MB (the parser is scoped to this plugin); optional header `X-Roster-Name` | `200 { code }` | `400 { error: "empty_body" }`, `401`, `413` over 1 MB, `429`, `502 { error: "yellowscribe_unavailable" }` for an upstream error, a reply with no code, or a 15 s timeout |

The bytes are forwarded unchanged to `${YELLOWSCRIBE_URL}/makeArmyAndReturnCode?filename=<name>`; `YELLOWSCRIBE_URL` defaults to `https://yellowscribe.link`. The name is `X-Roster-Name` stripped to `[A-Za-z0-9._-]`, at most 64 characters, always ending `.regiztry` (default `yaab.regiztry`). The upstream status is logged; the body never is, because it can echo the roster.

## Auth and sessions

- Passwords and recovery codes are hashed with argon2id (default parameters). The recovery code is `randomBytes(18)` base64url, returned **once** by register, stored only as a hash, and rotated (a fresh one returned) by recover.
- A session is 32 random bytes, base64url, in the `sessions` table. The cookie `yaab_sid` carries the bare id: `{ path: '/', httpOnly: true, secure: true, sameSite: 'lax', maxAge }`, host-only (no `Domain`). `@fastify/cookie` is given `SESSION_SECRET` but no `setCookie` passes `signed: true`, so the secret does nothing; the random id looked up server-side is the credential.
- **TTL is 365 days, sliding.** In the `preHandler`, when a session loads for a non-revoked user and its expiry is more than 24 hours short of a full TTL, `touchSession` pushes `expires_at` out to a full year and the cookie is re-sent so the browser's `Max-Age` moves too. Skipped for `/auth/logout`; a touch failure is logged at `warn` and never fails the request. `loadSession` filters `expires_at > now()`.
- **Prune:** `pruneSessions()` deletes expired rows once after `migrate()` and every 24 hours; the count is logged at `info`.
- `req.user` is `{ user_id (a JS number), username, is_admin, session_id }`, set by the `preHandler`. It stays null when the session belongs to a `revoked = TRUE` user, so a revoked user's cookie behaves as signed out: `GET /auth/me` answers `401`. Revoke also deletes the user's sessions.
- **Approval gating.** Register issues no session. Login and recover answer `403 revoked` or `403 pending_approval` for those users, so a pending user can never hold a session; the only way to a session is login or recover after approval. New admins are made by setting `is_admin = TRUE` in the database.
- **CSRF.** There are no anti-CSRF tokens. The defence is the `yaab_sid` cookie: host-only and `SameSite=Lax`, which keeps it off cross-site POSTs. Not every state-changing route is JSON: `POST /bugs` also takes `multipart/form-data`, `POST /export/tts` takes `application/octet-stream`, and bodyless POSTs (`/auth/logout`, the admin approve/revoke/unfix routes) carry no content-type check at all. The JSON content type is therefore a client habit, not a server gate. `SameSite` separates sites, not origins, so it does not stop a request from another `*.thewheeliebois.com` host (they are same-site as yaab). CORS sends no `Access-Control-*` headers.
- Fastify rejects a request that declares `Content-Type: application/json` with an empty body (`400`) before the route runs, so clients send `{}` with POSTs such as logout.

## Schema

Seven tables in the default schema, created by `migrate()` on every start with `CREATE TABLE IF NOT EXISTS`. All BIGINT columns come back from `pg` as strings; compare through `asNumber`.

| Table | Columns | Notes |
|---|---|---|
| `users` | `id` BIGSERIAL PK; `username` TEXT UNIQUE; `password`, `recovery_code_hash` TEXT (argon2id); `created_at`; `approved`, `revoked`, `is_admin` BOOLEAN default FALSE; `approved_at`, `revoked_at` TIMESTAMPTZ; `approved_by` TEXT | The approval columns come from a guarded one-shot `DO` block. |
| `sessions` | `session_id` TEXT PK; `user_id` FK `ON DELETE CASCADE`; `expires_at`; `created_at` | Indexes on `user_id` and `expires_at`. |
| `armies` | `id` TEXT PK (client-generated); `user_id` FK cascade; `name`, `payload` TEXT; `updated_at`; `created_at` | Index on `user_id`. |
| `state_bags` | `user_id` BIGINT PK FK cascade; `payload` TEXT; `updated_at`; `created_at` | |
| `card_back_images` | `id` BIGSERIAL PK; `user_id` FK cascade; `name`, `data_url` TEXT; `added_at` | Index `(user_id, added_at DESC)`. |
| `bug_reports` | `id` BIGSERIAL PK; `username` TEXT (snapshot, deliberately no FK); `kind` TEXT default `'bug'`; `title`, `description`; `diagnostics`; `fixed` BOOLEAN, `fixed_at`, `fixed_by`, `fixed_note`; `created_at`; `email`; `fix_mode`, `fix_report`, `escalated_at`, `attempts` INTEGER, `notified_at`; `attachment_file`, `attachment_mime`, `attachment_size` BIGINT | Indexes: `created_at DESC`, partial `fixed = FALSE`, and `bug_reports_actionable` (`created_at` WHERE `fixed = FALSE AND escalated_at IS NULL`, the fixer's queue). `attachment_file` is a server-generated filename under `BUG_ATTACH_DIR`, never a URL. |
| `notify_state` | `kind` TEXT PK; `sent_at`; `notified_through` | Row `'signup'` is seeded by `migrate()` with `sent_at = '-infinity'`. |

**Migrations.** `SCHEMA` is one multi-statement string sent as a single `pool.query`, which Postgres runs as one implicit transaction, so a failed migration leaves nothing half-applied. In order: the `CREATE TABLE/INDEX IF NOT EXISTS` statements; a `DO` block converting `armies.id` from UUID to TEXT if an old deployment still has UUID; the approval-gating `DO` block (guarded on `users.approved`, which also backfills existing users to approved); the bug-fixer `DO` block (guarded on `bug_reports.email`); `ALTER TABLE bug_reports ADD COLUMN IF NOT EXISTS kind, attachment_*` (takes an ACCESS EXCLUSIVE lock even as a no-op, so a long transaction on `bug_reports` can delay boot); the `bug_reports_actionable` index; the `notify_state` table and seed. Everything must stay safe to re-run.

**Fresh database.** On the first boot `users` is empty, so the backfill and the `UPDATE users SET is_admin = TRUE WHERE username = 'stopsign002'` inside the guarded block match nothing, and the guard then never runs again. A fresh install has no admin and the operator's own registration sits pending. Register through the app, then:

```
docker exec -i postgres psql -U postgres -d yaab_db -c \
  "UPDATE users SET approved = TRUE, approved_at = now(), is_admin = TRUE WHERE username = '<you>';"
```

## Last-write-wins

`PUT /armies/:id` and `PUT /state` are one `INSERT … ON CONFLICT … DO UPDATE` statement built by `lww.js`. Each updatable column (and `updated_at`) is wrapped in `CASE WHEN <owner matches> AND EXCLUDED.updated_at >= existing.updated_at THEN EXCLUDED.x ELSE existing.x END`, so an older write leaves the row untouched and `RETURNING` echoes the **stored** timestamp.

- The client timestamp is parsed with `Date.parse` (missing or invalid becomes the server's now) and clamped in SQL with `LEAST($n::timestamptz, now())` before it is compared or stored: a client may be early, never in the future.
- The response carries `applied`: `(updated_at = LEAST($n, now()))`, true when this write landed and false when the row kept a newer one. The echoed timestamp alone cannot tell a lost write from a clamped clock.
- Ties (`>=`) prefer the incoming write.
- **Cross-user PUT.** `ON CONFLICT (id)` matches the primary key only, so a PUT to an id owned by another user fails the `armies.user_id = EXCLUDED.user_id` guard and changes nothing. The handler compares the returned `user_id` to the caller (`asNumber(row.user_id) !== u.user_id`) and answers `403 { error: "Army belongs to another user." }` without writing. The `asNumber` matters: `pg` returns BIGINT as a string, so a bare `!==` would always 403.

## Operations

**Deploy** (rebuilds the container; there is no hot reload):

```
cd ~/sites/sites/yetanotherarmybuilder && docker compose up -d --build
```

The compose file lives in the project root, outside both repos. It builds `./api`, reads `.env` from the project root, joins `web`, publishes no ports, and bind-mounts `./data/bug-attachments` to `/data/bug-attachments`. The mount sits under `data/` so `backup.sh` (which excludes `sites/sites/*/data`) keeps 50 MB videos out of the year-locked B2 bucket. The container runs as `node`, so the host directory must be writable by it.

**Dependencies.** The host has no node. To change a dependency, edit `package.json`, regenerate the lock in a scratch copy, commit both, then rebuild:

```
docker run --rm --user $(id -u):$(id -g) -e HOME=/tmp -v "$PWD":/w -w /w \
  node:22-bookworm-slim npm install --package-lock-only --ignore-scripts
```

**Logs.** `docker logs yaab-api` (add `-f` to tail). Pino JSON on stdout at `info` (`LOG_LEVEL` overrides), two lines per request. 5xx are logged at `error` with the stack. A dropped idle Postgres connection logs `idle pg client error` at `warn` and the process carries on. The signup notice logs `pending-signup notice sent`.

**Inspect data.**

```
docker exec -i postgres psql -U postgres -d yaab_db
```

The app connects as `yaab_user` using `DATABASE_URL`, to host `postgres` (not `localhost`).

**Health.** `curl https://yaab.thewheeliebois.com/api/healthz` returns `{"ok":true}`. There is no compose healthcheck.

### Environment (`.env` in the project root)

Never commit it or print its values. `.dockerignore` keeps `.env*` out of the build context.

| Key | Where | Notes |
|---|---|---|
| `DATABASE_URL` | `.env` | `postgres://yaab_user:…@postgres:5432/yaab_db` |
| `SESSION_SECRET` | `.env` | Handed to `@fastify/cookie` but unused (no signed cookies). Keep it set; rotating it does nothing. |
| `NODE_ENV` | `.env` | `production` |
| `PORT` | `.env` | `3000`. The listen host is hard-coded `0.0.0.0`. |
| `MAILER_URL`, `MAILER_TOKEN` | `.env` | Shared `mailer` service. If either is unset, operator mails are silently skipped. |
| `BUG_ATTACH_DIR` | optional | Default `/data/bug-attachments`; the disk floor is measured here. |
| `LOG_LEVEL` | optional | Pino level, default `info`. |
| `YELLOWSCRIBE_URL` | optional | Default `https://yellowscribe.link`. |

## Consumers

Other things depend on these routes, so changing an auth route is not a private change:

- **yaab's own Caddy login gate** (`~/sites/base/conf.d/yetanotherarmybuilder.caddy`) runs `forward_auth yaab-api:3000 { uri /auth/me }` on **every** request outside `/login*`, a few static assets and `/api/*`. A `401` or `403` answer means signed out and becomes a `302` to `/login?next=…`. `/auth/me` must therefore keep answering `200` only for a signed-in, approved, non-revoked account and `401` otherwise. It also loads the session on each gated request, so it must stay cheap. Contract and client side: [AUTH-GATE](../app/docs/AUTH-GATE.md).
- **`cards.thewheeliebois.com`** (`~/sites/base/conf.d/cards.caddy`) proxies same-origin, with the SSO cookie stripped: all of `/auth/*`, `GET /armies` and `GET /armies/*`, `GET|POST|DELETE /images*` (8 MB body cap), and `GET /state`. It sets its own host-only `yaab_sid`. **`PUT /state` and any army write must stay unreachable from cards**: the bag is one whole-payload last-write-wins blob, so a second writer would wipe yaab's settings. Everything else under `/api/yaab/*` answers 404 there. The response shapes of these routes are a second client's contract.
- **blacklibrary** (`~/sites/sites/blacklibrary/api/server.js`): when a sign-in is not the SSO owner, it calls `POST http://yaab-api:3000/auth/login` container to container (5 s timeout), then `POST /auth/logout` to leave no yaab session behind, and mints its own cookie. It reads `200 { username }`, `401`, `403 { error: "pending_approval" | "revoked" }`, `400` and `429` (the last three count as a bad login). It sends no `X-Forwarded-For`, so every blacklibrary sign-in shares one 5/min login bucket.
- **`~/sites/base/bug-fixer.py`** (hourly) talks to `bug_reports` through `docker exec postgres psql`, not the API. It owns `fix_mode` (`'auto'` verified and applied unattended, `'intervention'` a human finished it), `fix_report` (full JSON verdict), `escalated_at` (parked for a human; stops the hourly retry), `attempts` and `notified_at` (reporter told). It also sets `fixed`, `fixed_at`, `fixed_by = 'bug-fixer'` when it auto-fixes, and it is the **only** sender of reporter notifications, including for reports an admin fixes by hand. The API only ever writes `email`, never those columns. It reads attachments from the shared bind mount.
- The app's own client: `js/app/{auth,sync,admin,bug-report,tts-export}.js`, `js/ui/cards-mode.js`, `login/login.js`.
