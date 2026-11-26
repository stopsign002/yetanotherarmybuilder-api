# CLAUDE.md (api)

Fastify 5 backend for yaab (container `yaab-api`, network `web`, Postgres host `postgres`). Read what you need before you change anything:

- **[README.md](README.md)** is how it works: layout, every route with limits and status codes, auth and sessions, schema, last-write-wins, operations, env key names, consumers.
- **[docs/DECISIONS.md](docs/DECISIONS.md)** lists the choices that were reversed and why. Check it before "fixing" something that looks odd.
- Client sides of these contracts are in the app repo's `docs/` (AUTH, AUTH-GATE, SYNC, ADMIN_API, CARDS_IMAGES_API, TTS-EXPORT). Host infra: `~/sites/CLAUDE.md`.

## Must know before touching

- **Deploy is a container rebuild.** `cd ~/sites/sites/yetanotherarmybuilder && docker compose up -d --build`. The compose file and `.env` sit in the project root, outside both repos. Never commit `.env` and never print its values.
- **Caddy strips `/api`.** Register routes as `/auth/login`, never `/api/auth/login`.
- **Other things depend on the auth routes.** Caddy's login gate calls `GET /auth/me` on every request to yaab (401 or 403 means signed out); `cards.thewheeliebois.com` proxies `/auth/*`, `GET /armies*`, `/images*` and `GET /state`; blacklibrary calls `POST /auth/login` and `/auth/logout` container to container. Changing a status code, a response key or an error string on those routes breaks other sites. `PUT /state` must stay unreachable from cards. Details: README "Consumers".
- **Per-user rate limits need `hook: 'preHandler'`** (set by `limits.js` `perUserLimit`). The plugin's default `onRequest` hook runs before `server.js` loads the session, so `req.user` would be null and every key would silently become the IP.
- **5xx answers `{ error: "internal" }`.** The error handler in `server.js` must be set before the route plugins register, or child contexts keep Fastify's default and leak driver messages.
- **`SCHEMA` in `db.js` runs on every boot as one `pool.query`** (one implicit transaction). Every statement must be safe to re-run (`IF NOT EXISTS`, guarded `DO` blocks). Keep it one call. There is no migration tool.
- **A fresh database has no admin.** The `stopsign002` bootstrap in the approval `DO` block only ever worked on the existing production DB. After registering, promote yourself with the `psql` UPDATE in README "Schema". There is deliberately no promote route.
- **`pg` returns BIGINT as a string.** Compare with `asNumber` (`validate.js`). The cross-user 403 in `armies.js` depends on it.
- **The CSRF defence is the host-only `SameSite=Lax` `yaab_sid` cookie**, not the JSON content type. `/bugs` is multipart, `/export/tts` is octet-stream, and bodyless POSTs are unchecked. README "Auth and sessions" has the details; do not add a feature that assumes the JSON gate.
- **Bug-fixer owns columns.** `~/sites/base/bug-fixer.py` writes `fix_mode`, `fix_report`, `escalated_at`, `attempts`, `notified_at` (and `fixed*` when it auto-fixes) straight in SQL. The API writes only `email`.
- **The mailer is a shared relay** (about 500 mails a day, also used by backup and login-watch). Do not add per-request mail.

## Don't break

- **Cookie name `yaab_sid`.** The client's `auth.js` and the Caddy gate depend on it; renaming signs everyone out.
- **Response shapes the clients read by key:**
  - `PUT /armies/:id` returns `{ id, updated_at, applied }`; `PUT /state` returns `{ updated_at, applied }`.
  - `GET /armies` returns `[{ id, name, updated_at }]` (no payload); `GET /armies/:id` returns the full record.
  - `GET /state` returns `{ payload, updated_at }` or a literal `null`.
  - `GET /images` returns `[{ id, name, dataUrl, addedAt }]`; `POST /images` returns one record, `409 { error: "limit", limit, count }` over the cap, `413` for one oversize image; `DELETE /images/:id` returns `204` or `404` (also for another user's row).
  - `POST /auth/register` includes `pending: true`; `POST /auth/login` and `GET /auth/me` include `is_admin`.
  - `GET /admin/users`, `/admin/images`, `/admin/bugs` keep their exact field names; `fix` and `unfix` return the updated record; `/admin/users/pending-count` and `/admin/bugs/open-count` return `{ count }` and are polled every 60 s, so keep them cheap.
  - `POST /bugs` returns `{ id }` (a number). `POST /export/tts` returns `{ code }`.
  - Add fields freely; do not drop or rename any of these.
- **Lost writes must be visible.** The client's `runOp` pulls the cloud copy when `applied` is false. Keep `applied`, and keep echoing the stored `updated_at` on a lost write.
- **The login timing equaliser** (argon2 verify against a dummy hash for a missing user) and the 403 states coming after credential verification.
- **`ID_RE`** stays loose (`validate.js`); the client emits short base36 ids, not UUIDs. Coordinate with the client id generator before tightening.
- **`pool.on('error')` in `server.js`.** Without it an idle-client error kills the process.
- **Attachment handling** in `attachments.js`: server-generated names, the `attachmentPath` regex gate, a MIME allowlist without SVG, `wx`/`0640` streaming, and unlink on every failure path.
- **The advisory locks** around the image cap (`pg_advisory_xact_lock(user_id)`) and the bug limits (`pg_advisory_xact_lock(7301, hashtext(username))`).
