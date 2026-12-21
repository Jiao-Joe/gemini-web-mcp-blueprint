---
name: remote-mcp-bridge-builder
description: "Build a transparent, self-hosted TypeScript Remote MCP Bridge (StreamableHTTP + Cloudflare Named Tunnel + OAuth 2.1 + 4 minimal core tool groups + runtime security gates + Vitest acceptance suite) to connect gemini.google.com web mode to a local workspace."
---

# Remote MCP Bridge — Agent Implementation Specification (`SKILL.md`)

When the user asks you to build the Gemini Web Remote MCP Bridge from this blueprint, implement the complete TypeScript project in `~/workspace/remote-mcp-bridge/` (or the user's chosen workspace directory) strictly following every contract, guard, and Vitest acceptance case below.

Do **not** ask the user to install third-party black-box plugins. Write clean, auditable TypeScript directly in their local project and run `npm test` + `npm run build` until 100% green.

---

## 0. Project Stack & `package.json` Dependencies

- Runtime: **Node.js `>=20`**, ESM (`"type": "module"`), TypeScript strict mode (`"module": "NodeNext"`).
- Recommended layout:
  ```text
  remote-mcp-bridge/
  ├── package.json
  ├── tsconfig.json
  ├── .env.example
  ├── cloudflared/config.example.yml
  ├── src/
  │   ├── index.ts                      # HTTP server entrypoint (127.0.0.1:8787)
  │   ├── app.ts                        # createBridge factory (HTTP + OAuth + StreamableHTTP session wiring)
  │   ├── mcpServer.ts                  # McpServer factory: 4 core tool groups + list_projects + workspace routing
  │   ├── auth/
  │   │   └── oauth21.ts                # RFC 9728 / 8414 / 7591 + PKCE + client_secret_post + 120s grace
  │   ├── security/
  │   │   ├── pathGuard.ts              # Lexical + fs.realpathSync.native + .env/.ssh/*.pem block
  │   │   └── credentialPrivacy.ts      # 4-stream line-buffered UTF-8 redaction + [已打码] write guard
  │   ├── tools/
  │   │   ├── fsTools.ts                # list_dir, read_file, search_text, edit_file, edit_files, create_file
  │   │   └── gitTools.ts               # git_read (RO) + git_write (workspace-confined via cwd)
  │   └── jobs/
  │       └── jobManager.ts             # Clean-room env isolation + wait_seconds + job_list + detached -pid kill
  └── tests/
      └── bridge.test.ts                # 8 mandatory Vitest acceptance test suites
  ```

- Required `package.json` dependencies:
  ```json
  {
    "name": "remote-mcp-bridge",
    "version": "0.1.0",
    "type": "module",
    "engines": { "node": ">=20" },
    "scripts": {
      "dev": "tsx src/index.ts",
      "build": "tsc -p tsconfig.json",
      "start": "node dist/index.js",
      "test": "vitest run"
    },
    "dependencies": {
      "@modelcontextprotocol/sdk": "^1.29.0",
      "dotenv": "^17.2.3",
      "zod": "^4.1.13"
    },
    "devDependencies": {
      "@types/node": "^24.10.1",
      "tsx": "^4.20.6",
      "typescript": "^5.9.3",
      "vitest": "^4.0.14"
    }
  }
  ```

---

## 1. Transport & Cloudflare Named Tunnel + Access Template

### 1.1 Local MCP HTTP Transport
- Bind Node `http.createServer` strictly to **`127.0.0.1:8787`** (never `0.0.0.0` unless explicitly configured behind reverse proxy).
- All routes below are served under a random **path prefix** `/<MCP_PATH_SECRET>/` (see §1.3); any unregistered path returns a bare `404` with an **empty body** (no HTML, no JSON error shape).
- Use `StreamableHTTPServerTransport` from `@modelcontextprotocol/sdk/server/streamableHttp.js` + `isInitializeRequest` from `@modelcontextprotocol/sdk/types.js`:
  - `POST /<MCP_PATH_SECRET>/mcp`: if `mcp-session-id` header matches an active session in `Map<string, SessionEntry>`, reuse its transport; if absent and body `isInitializeRequest(body)`, create a new `McpServer` + `StreamableHTTPServerTransport({ sessionIdGenerator: () => randomUUID() })`, connect, store by `sessionId`, and handle request. Return `400` JSON-RPC error if missing/unknown session on non-initialize requests.
  - `GET /<MCP_PATH_SECRET>/mcp`: SSE notification stream for an existing `mcp-session-id`.
  - `DELETE /<MCP_PATH_SECRET>/mcp`: close and remove the session entry.
  - Session idle TTL cleanup (e.g., 30 minutes).
  - Every `/<MCP_PATH_SECRET>/mcp` (`POST`/`GET`/`DELETE`) request **must** validate `Authorization: Bearer <access_token>` first; on failure return `401 Unauthorized` with header:
    `WWW-Authenticate: Bearer resource_metadata="https://bridge.example.com/.well-known/oauth-protected-resource/<MCP_PATH_SECRET>/mcp"`

### 1.2 Cloudflare Named Tunnel (`cloudflared/config.example.yml`)
Do **not** expose raw router ports. Route public HTTPS via `cloudflared`:
```yaml
tunnel: <YOUR_CLOUDFLARE_TUNNEL_UUID>
credentials-file: ~/.cloudflared/<YOUR_CLOUDFLARE_TUNNEL_UUID>.json

ingress:
  - hostname: bridge.example.com
    service: http://127.0.0.1:8787
    originRequest:
      noTLSVerify: false
      connectTimeout: 10s
  - service: http_status:404
```

### 1.3 Endpoint Obscurity — Random Path Prefix (replaces the old Access-pairing-window dance)
- **Mandatory**: every endpoint (OAuth + `/mcp`) lives under a random path prefix — `MCP_PATH_SECRET` in `.env`, `32+` chars of `[A-Za-z0-9_-]` (generate with `openssl rand -hex 16`), validated at startup. E.g. `https://bridge.example.com/<MCP_PATH_SECRET>/oauth/authorize`, `/<MCP_PATH_SECRET>/mcp`.
- Unregistered paths — including all bare forms (`/oauth/authorize`, `/mcp`, `/.well-known/*`) — return a bare `404` with an empty body, so public scanners can neither find the authorization page nor fingerprint the service as a JSON API.
- Because the authorization endpoint is not publicly reachable at all, the old "allow `/oauth/authorize` for ~60s while pairing, then re-lock" Cloudflare Access choreography is **no longer needed**; re-pairing a web connector in `gemini.google.com` just uses the prefixed URL.
- **Optional defense-in-depth**: a Cloudflare Access policy on `https://bridge.example.com/<MCP_PATH_SECRET>/oauth/authorize*` (`403` / Zero Trust email OTP) still adds value in case the secret leaks. If you add it, `/mcp`, the path-aware `/.well-known/*` documents, `/oauth/register`, and `/oauth/token` under the prefix must stay reachable by Google's OAuth/MCP client. A rule written against the bare `/oauth/authorize*` path matches nothing and is a no-op.

---

## 2. OAuth 2.1 — Exact 6-Endpoint JSON Contracts & Pitfall Guards

Persist OAuth state (`clients`, `authorizationRequests`, `authCodes`, `accessTokens`, `refreshTokens`) to disk (e.g. `./data/oauth_store.json` with atomic write `tmp` + `rename`) so server restarts do not drop paired sessions or active grace windows.

All endpoint paths below are prefixed with `/<MCP_PATH_SECRET>/` (§1.3). The two discovery documents are additionally served at their RFC **path-aware** forms — these are the URLs Google's OAuth/MCP client actually fetches and the ones advertised in `WWW-Authenticate`:
- `GET /.well-known/oauth-protected-resource/<MCP_PATH_SECRET>/mcp` (RFC 9728 path-aware)
- `GET /.well-known/oauth-authorization-server/<MCP_PATH_SECRET>` (RFC 8414 path-aware)
- Alias forms `GET /<MCP_PATH_SECRET>/.well-known/oauth-protected-resource` and `/<MCP_PATH_SECRET>/.well-known/oauth-authorization-server`

### Endpoint 1: `GET /.well-known/oauth-protected-resource/<MCP_PATH_SECRET>/mcp` (RFC 9728)
- **Response `200 application/json`**:
  ```json
  {
    "resource": "https://bridge.example.com/<MCP_PATH_SECRET>/mcp",
    "authorization_servers": ["https://bridge.example.com/<MCP_PATH_SECRET>"],
    "scopes_supported": ["bridge:mcp", "offline_access"],
    "resource_documentation": "https://bridge.example.com/"
  }
  ```

### Endpoint 2: `GET /.well-known/oauth-authorization-server/<MCP_PATH_SECRET>` (RFC 8414)
- **Response `200 application/json`**:
  ```json
  {
    "issuer": "https://bridge.example.com/<MCP_PATH_SECRET>",
    "authorization_endpoint": "https://bridge.example.com/<MCP_PATH_SECRET>/oauth/authorize",
    "token_endpoint": "https://bridge.example.com/<MCP_PATH_SECRET>/oauth/token",
    "registration_endpoint": "https://bridge.example.com/<MCP_PATH_SECRET>/oauth/register",
    "response_types_supported": ["code"],
    "grant_types_supported": ["authorization_code", "refresh_token"],
    "code_challenge_methods_supported": ["S256"],
    "scopes_supported": ["bridge:mcp", "offline_access"],
    "token_endpoint_auth_methods_supported": [
      "client_secret_post",
      "client_secret_basic",
      "none"
    ]
  }
  ```

### Endpoint 3: `POST /<MCP_PATH_SECRET>/oauth/register` (RFC 7591 Dynamic Client Registration)
- **Request `application/json`**:
  ```json
  {
    "redirect_uris": ["https://gemini.google.com/oauth/callback"],
    "grant_types": ["authorization_code", "refresh_token"],
    "response_types": ["code"],
    "token_endpoint_auth_method": "client_secret_post",
    "scope": "bridge:mcp offline_access"
  }
  ```
- **Response `201 application/json`**:
  ```json
  {
    "client_id": "<32-byte-base64url>",
    "client_id_issued_at": 1765600000,
    "redirect_uris": ["https://gemini.google.com/oauth/callback"],
    "grant_types": ["authorization_code", "refresh_token"],
    "response_types": ["code"],
    "token_endpoint_auth_method": "client_secret_post",
    "client_secret": "<issued-when-method-is-not-none>",
    "client_secret_expires_at": 0,
    "scope": "bridge:mcp offline_access"
  }
  ```

### Endpoint 4: `GET /<MCP_PATH_SECRET>/oauth/authorize` & `POST /<MCP_PATH_SECRET>/oauth/authorize`
- **Query params on `GET`**: `response_type=code`, `client_id`, `redirect_uri`, `scope`, `code_challenge`, `code_challenge_method=S256`, optional `state`, optional `resource` (defaults to `https://bridge.example.com/<MCP_PATH_SECRET>/mcp`, must match expected resource).
- Render HTML approval page with strict security headers (`Cache-Control: no-store`, `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'; base-uri 'none'`), `HttpOnly` browser token cookie + hidden CSRF token bound to the pending request (`300s` TTL).
- On `POST` approve: issue single-use `code` (`300s` TTL), redirect `302` to `${redirect_uri}?code=...&state=...`.

### Endpoint 5: `POST /<MCP_PATH_SECRET>/oauth/token` (Critical Compatibility & 120s Grace Window)
- Accepts `application/x-www-form-urlencoded` (or JSON).
- **Pitfall 1 — Dual Client Auth (`client_secret_post` + `client_secret_basic` + `none`)**:
  - Web connectors commonly send `client_id` + `client_secret` inside the **POST form body** (`client_secret_post`), NOT in the `Authorization: Basic ...` header.
  - Support **both** `client_secret_post` and `client_secret_basic` (as well as public `none`), and reject requests attempting to combine both methods (`400 invalid_request`).
  - Verify `grant_type=authorization_code` with **PKCE S256**: `sha256Base64Url(code_verifier) === code.codeChallenge`.
- **Pitfall 2 — `120s` Persistent `refresh_token` Replay Grace Window**:
  - Multiple open browser tabs frequently call `grant_type=refresh_token` concurrently with the same old `refresh_token`. Without a grace window, the second tab gets `400 invalid_grant` and drops offline.
  - When rotating a valid unused `refresh_token`:
    1. Mark old `refreshToken.used = true; refreshToken.revoked = true`.
    2. Issue new `access_token` + new `refresh_token`.
    3. Save `rotationGrace: { accessToken, refreshToken, accessTokenExpiresAt, rotatedAt }` on the old token record and persist to disk.
    4. If the same old `refresh_token` is replayed within **`120_000 ms`** (`Date.now() - Date.parse(rotatedAt) <= 120_000`) by the **exact same `clientId` and `resource`**, return `200` with the saved `{ access_token, token_type: "Bearer", expires_in: remainingSeconds, scope, refresh_token }` instead of failing!
    5. After `120_000 ms`, or if `clientId`/`resource` mismatches, strictly return `400 { "error": "invalid_grant" }`.
- **Response `200 application/json`**:
  ```json
  {
    "access_token": "<token>",
    "token_type": "Bearer",
    "expires_in": 1800,
    "scope": "bridge:mcp offline_access",
    "refresh_token": "<token>"
  }
  ```

### Endpoint 6: `POST / GET / DELETE /<MCP_PATH_SECRET>/mcp`
- Enforces `Authorization: Bearer <access_token>` (`expiresAt > now`, `resource === expectedResource`, scope includes `bridge:mcp`), then delegates to `StreamableHTTPServerTransport`.

---

## 3. Four Minimal Core Tool Groups (Exact Schemas & Guards)

Register these 4 tool groups plus `list_projects` on `McpServer` using `zod`:

### Multi-Workspace Routing (`WORKSPACE_ROOTS` + `project` param)
- Default workspace = `WORKSPACE_ROOT` (`.env`). Optional extra named workspaces: `WORKSPACE_ROOTS=name=/absolute/path,...` (comma-separated pairs; names must match `[A-Za-z0-9_-]+`, paths must be absolute, duplicates rejected; `fs.realpathSync.native` every root at startup so missing directories fail fast).
- Every path-taking tool (`list_dir`, `read_file`, `search_text`, `edit_file`, `edit_files`, `create_file`, `git_read`, `git_write`, `job_start`) **requires** `project: string` — no implicit default. `"default"` = `WORKSPACE_ROOT` (auto-registered alias); other names come from `list_projects`; unknown or empty string → hard `PROJECT_NOT_FOUND` error, **never** a silent fallback to another root.
- **`list_projects`** (no input) returns `{ projects: Array<{ name: string, is_default: boolean }> }` (with `"default"` first, no host absolute paths exposed) so the model can discover valid `project` names without being lured into passing absolute paths.
- Security invariants:
  - Each named root goes through the same `resolveSafe` confinement as the default root (lexical + realpath traversal check, symlink escape, secret-file deny-list, `.git` read-only).
  - `JobManager.start` receives the per-call root and still resolves `cwd` through `resolveSafe`.
  - Keep the roots lookup on a `Object.create(null)` map with a `typeof === "string"` guard so project names can never resolve through prototype-chain keys (`__proto__` etc.).
- **Tool annotations & compact JSON (mandatory — cuts host re-confirmation and token bloat)**:
  - Declare MCP `annotations` in every `tools/list` entry. Pure readers (`list_projects`, `list_dir`, `read_file`, `search_text`, `git_read`, `job_status`, `job_list`) → `{ readOnlyHint: true, destructiveHint: false }`. Reversible writes (`edit_file`/`edit_files` back up before overwrite, `create_file` is create-only and refuses existing paths) → `{ readOnlyHint: false, destructiveHint: false }`. **Leave `job_start`, `job_stop`, `git_write` unannotated**: they keep the spec default `destructiveHint: true`, which is the intended consent gate for arbitrary execution and git writes.
  - Every top-level tool parameter must include a clear `.describe(...)` stating defaults, bounds, and relative-path base; return compact `JSON.stringify(out)` (no pretty-print indentation).
  - Do **not** nest one project directory inside another: exposing the parent exposes the child.

### Group 1: `list_dir`, `read_file` & `search_text` (Context-Bomb & Secret-File Guards)
- **`list_dir`**
  - Input: `{ project: string, path?: string (default "."), max_depth?: number (1..5, default 2), max_entries?: number (1..500, default 500) }`
  - Output: `{ root: string, entries: Array<{ path: string, type: "file" | "dir", size?: number }>, truncated: boolean }`
  - Guards:
    - Always skip `node_modules`, `.git`, `dist`, `.next`, `.turbo`, `coverage` by default; never follow symlinks.
    - Hard cap `500` entries (`truncated: true` if stopped early) so directory scans never blow host context limits.
- **`read_file`**
  - Input: `{ project: string, path: string, start_line?: number (1-based inclusive, default 1), end_line?: number (default start_line + 499, max span 500 lines) }`
  - Output: `{ path: string, start_line: number, end_line: number, lines_returned: number, total_lines: number, content: string, truncated: boolean }`
  - Guards:
    - Lexical + `fs.realpathSync.native` containment check inside the selected workspace root; reject binary files (NUL byte in first 8KiB → `BINARY_FILE`) and files > 5MiB.
    - Explicitly refuse reading `.env`, `.env.*`, `.ssh/`, `*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`.
    - Run streaming credential redaction (`[已打码]`) over the full file **before** slicing lines and prefixing each line with `<line>|` (1-based line number) so multi-line secrets (PEM, YAML block scalars, multi-line JSON) cannot be bypassed via `start_line > 1`. Reject `end_line < start_line` with `INVALID_RANGE`.
- **`search_text`** (read-only, `RO` annotation — replaces `job_start` + `rg` for routine code search)
  - Input: `{ project: string, query: string, path?: string (default "."), is_regex?: boolean (default false), case_sensitive?: boolean (default true), file_ext?: string[], max_matches?: number (1..200, default 50) }`
  - Output: `{ root: string, matches: Array<{ path: string, line: number, text: string }>, truncated: boolean, files_scanned: number }`
  - Guards:
    - Pure Node traversal reusing `resolveSafe`, `isSecretPath`, `SKIP_DIRS`, symlink skip, 5MiB/binary skip, and `redactText` **before** matching so secrets can neither be leaked nor probed via search. Single lines truncated at 300 chars.

### Group 2: `edit_file`, `edit_files` & `create_file` (Reversible & Redaction-Safe Editing)
- **`edit_file`**
  - Input: `{ project: string, path: string, old_text: string, new_text: string, expected_replacements?: number (default 1) }`
  - Output: `{ path: string, replacements: number, backup_path: string }`
  - Guards:
    1. Lexical + `fs.realpathSync.native` check (reject `..` traversal and symlinks resolving outside workspace or into `.git` / secret targets) and 5MiB `new_text` limit.
    2. **Redaction write-back rejection**: if `new_text` (or `old_text`) contains `[已打码]`, immediately throw `REDACTION_MARKER_REJECTED` before touching disk.
    3. Require exact match count === `expected_replacements`.
    4. **Mandatory pre-overwrite backup**: copy original file to `~/.remote-mcp-bridge/backups/<timestamp>_<nonce>_<encoded_relpath>` before atomic write. Periodic housekeeping (on startup + every 30m) prunes backups older than 7 days and trims oldest files beyond 500 entries (skipping symlinks and non-timestamped files).
- **`edit_files` (atomic batch — multi-file and same-file multi-hunk)**:
  - Input: `{ project: string, edits: Array<{ path, old_text, new_text, expected_replacements? }> (1..20) }`
  - Output: `{ applied_edits: number, files_modified: number, results: Array<{ path, replacements, backup_path }> }`
  - Validate **every** edit in memory first (allowing multiple sequential edits to the same file; total `new_text` <= 5MiB; redaction & containment guards) — any validation failure writes nothing; then one backup per unique file; then apply all atomically — a write-phase failure restores already-written files from their fresh backups.
- **`create_file` (create-only)**:
  - Input: `{ project: string, path: string, content: string }`
  - Output: `{ path: string, bytes: number }`
  - Refuses existing paths and dangling symlinks (`lstat` + `flag: "wx"` → `FILE_EXISTS`), creates missing parent dirs, rejects `[已打码]` and content > 5MiB.

### Group 3: `job_start`, `job_status`, `job_list`, `job_stop` (Async Clean-Room Execution)
- **`job_start`**
  - Input: `{ project: string, command: string, args?: string[], cwd?: string (default "."), timeout_seconds?: number (1..5400, default 1800), wait_seconds?: number (0..25, default 0), tail_lines?: number (1..500, default 120) }`
  - Output: when `wait_seconds` is omitted/0 → `{ job_id, pid, status: "running", temp_dir }`; when `wait_seconds > 0` → blocks up to `wait_seconds` (resolves immediately on exit) and returns full status + `log_tail` + `pid` + `temp_dir` in one round-trip.
  - Guards:
    - Concurrency cap: max `3` concurrent jobs; max runtime `90m` (`5400s`); combined stdout/stderr log cap `32 MiB`. Periodic housekeeping (on startup + every 30m) prunes finished job records and orphan `/tmp/mcp-job-<uuid>` directories older than 24 hours (skipping active jobs and symlinks).
    - **Clean-room environment isolation**: build child `env` from scratch keeping ONLY `PATH`, `HOME`, `USER`, `LANG`, `LC_ALL`, `TZ` (strip bridge `.env` tokens/OAuth secrets!), then redirect `HOME` and `TMPDIR` to the job's own `/tmp/mcp-job-<uuid>` directory so jobs can never reach `~/.ssh`, `~/.config/gh/hosts.yml`, `~/.gitconfig` or any other real-home credential (without silently injecting project-specific vars like `DATABASE_URL`). The single exception is the sanctioned `git push origin <prefix>/<name>` shape, which keeps the real `HOME` for SSH key auth.
    - Spawn with `detached: true` (`nice -n 19` where available on POSIX) and **never** use `shell: true`. Hard-block, after lowercasing the basename (**APFS is case-insensitive: `/usr/bin/CURL` and `/usr/bin/GIT` really execute**): `ssh`/`sudo`/proxy mutations, shells (`sh`/`bash`/`zsh`/...), raw network binaries (`curl`, `wget`, `nc`, `ncat`, `netcat`, `socat`, `telnet`, `openssl`), and exec wrappers (`env`, `find`, `xargs`, `nice`, `nohup`, `setsid`, `stdbuf`, `timeout`, `script`, `screen`, `tmux`, `launchctl`, `open`, `osascript`, `expect`).
    - **`rg` / `grep` flag guard**: reject `--hidden`, `--no-ignore`, `--no-ignore-*`, `--unrestricted`, `-u`, `-.` (and combined short flags containing `u` or `.`) before `--`.
    - **Residual risk (documented, not closed)**: allowed interpreters (`node`, `python3`, `npm`/`make` scripts) can read any user-readable file by absolute path (bridge `.env`, `~/.config/gh/hosts.yml`, `data/oauth_store.json`) and send it out over the network. The binary denylist only raises the bar against the laziest injection; the real boundary is an OS-level sandbox (macOS `sandbox-exec` profile or a dedicated uid) — future hardening. Known tradeoffs of the `HOME` redirect: `npm` loses private-registry auth from `~/.npmrc` and rebuilds its cache per job.
    - **`gh` subcommand allowlist**: only `pr create/view/list/diff/checks`. Every other `gh` subcommand (`api`, `auth`, `release`, `repo`, `workflow`, `extension`, ...) → `COMMAND_BLOCKED`. On `pr create`, the file-reading flags `-F`, `-T`, `--template`, `--attach`, `--body-file`, `--recover` are rejected in every pflag form (including clustered short flags like `-dF`/`-fT` and `=value` forms); use inline `--body`/`-b`/`-t` strings. On view/list/checks the long `--template` stays allowed as an inline output formatter. Allowed calls run with `GH_TOKEN` injected from the bridge `.env`. Missing `GH_TOKEN` → `COMMAND_BLOCKED`.
    - **Sanctioned push shape & git global-flag block**: reject `command` starting with `-` (and pass `--` after `nice -n 19`) plus standalone `git-*` plumbing binaries (`git-config`, `git-remote`, `git-push`, ...). `git` rejects any global flags before the subcommand (`args[0]` must not start with `-`, e.g. `-C`, `--no-pager`, `--git-dir` — use `cwd` instead) so global options can never bypass the push check. `git push` is allowed only in the exact form `["push", "origin", "<branch>"]` where branch matches `^(?:wt|feat|fix|docs|chore|refactor|perf|test)/[A-Za-z0-9][A-Za-z0-9._-]*$` without `..` (env-configurable via `GIT_PUSH_PREFIXES`). All `job_start` git commands spawn with injected `-c core.hooksPath=/dev/null` and `GIT_TERMINAL_PROMPT=0`.
    - **Sanctioned PR flow** (the only remote-write path): `git_write worktree_add` → `add` → `commit` → `job_start` `git push origin <branch>` → `job_start` `gh pr create --repo <owner>/<repo> --head <branch> ...`.
- **`job_status`** (`RO` annotation)
  - Input: `{ job_id: string, wait_seconds?: number (0..25, default 0), tail_lines?: number (1..500, default 120) }`
  - Output: `{ job_id, status, command, project, cwd, exit_code, signal, duration_ms, log_tail, log_tail_truncated, log_cap_reached }`
  - `wait_seconds` (`0..25`s) performs a short-blocking wait that resolves **immediately** when the job finishes. `log_tail_truncated` reports whether earlier log lines were omitted; `log_cap_reached` reports whether the 32MiB capture cap was hit.
- **`job_list`** (`RO` annotation)
  - Input: `{}`
  - Output: `{ running: number, max_concurrent: 3, jobs: Array<{ job_id, status, command, args, project, cwd, exit_code, started_at, duration_ms }> }` (newest first).
- **`job_stop`**
  - Input: `{ job_id: string }`
  - Output: `{ job_id: string, status: JobStatus }` (returns the job's true final status — does not overwrite an already `completed`/`failed` status with `"stopped"`).
  - Kills the **entire process group** via `process.kill(-pid, "SIGTERM")`, waits up to `2000ms`, and sends `process.kill(-pid, "SIGKILL")` if any child/grandchild survives.

### Group 4: Split `git_read` (`RO`) & `git_write` (Workspace-Confined via `cwd`)
- **`git_read`** (`RO` annotation — no host confirmation prompt)
  - Input: `{ project: string, action: "status" | "diff" | "log" | "show" | "worktree_list", cwd?: string (default ".", e.g. ".worktrees/bot-memory"), paths?: string[], ref?: string, staged?: boolean, stat_only?: boolean, limit?: number (1..100, default 20) }`
  - Output: `{ stdout: string, stderr: string, truncated?: boolean }` (output capped at 200KiB, redacted; git errors throw `GIT_FAILED` → `isError: true`).
  - Runs in any existing directory or worktree inside the selected project (`resolveSafe`).
- **`git_write`** (unannotated — keeps destructive consent gate)
  - Input: `{ project: string, action: "worktree_add" | "worktree_remove" | "add" | "commit", cwd: string (required workspace-relative path; pass "." for main repo or e.g. ".worktrees/bot-memory"), branch?: string (optional branch name for worktree_add, default "wt/<basename>"), paths?: string[] (explicit relative paths for add; "." rejected), message?: string, ref?: string }`
  - Output: `{ stdout: string, stderr: string, truncated?: boolean }` (errors throw `GIT_FAILED` → `isError: true`).
  - Confined strictly to the selected project via `resolveSafe` (no hardcoded `_worktrees/` or `worktree_name` format restriction). `worktree_remove` refuses workspace root and verifies the target is a real linked git worktree.
  - Both `git_read` and `git_write` hard-block `push`, `remote`, `fetch`, `pull`, `config`, `-c`, `--no-index`, `--contents`, and `:` pathspec magic.

---

## 4. Four-Stream Streaming Redaction & Anti-Corruption Rules

1. **All 4 egress channels must redact**:
   - `read_file` content
   - Terminal / command stdout & stderr
   - Search tool output (also ban `--hidden` / `--no-ignore` / `-u` flags on `rg`/`grep`)
   - `job_status` `log_tail` (processed via line-buffered streaming `TextDecoder("utf-8")` across chunks!)
2. **Never blindly truncate `>=24`-char identifiers**:
   - Only redact actual credential shapes to literal **`[已打码]`**:
     - PEM private key blocks (`-----BEGIN ... PRIVATE KEY-----` ... `-----END ... PRIVATE KEY-----`, cross-line state)
     - Env/config key assignments matching `KEY|TOKEN|SECRET|PASSWORD|PASS|PASSWD|CREDENTIAL` (including dotted/hyphenated keys like `spring.datasource.password`)
     - YAML scalar/block scalar (`|` / `>`) values under sensitive keys (preserve indentation; stop when next YAML field starts)
     - JSON secret fields (`"token": "..."`, including multiline formatted values)
     - `Bearer <token>` (inline and multiline), JWTs (`eyJ...`), and known vendor prefixes (`sk-`, `AIza`, `ya29.`, `ghp_`, `github_pat_`, `AKIA`, etc.)
     - High-entropy opaque strings (`>=32` chars) excluding file paths (`/`)
3. **Hard write-back guard**:
   - Any file write or `edit_file` input containing `[已打码]` must fail immediately with error code `REDACTION_MARKER_REJECTED`.

---

## 5. Mandatory Vitest Acceptance Suite (`tests/bridge.test.ts` — 8 Cases)

Your implementation is **not done** until all 8 test suites below pass in `vitest run`:

1. **OAuth 2.1 `client_secret_post` + PKCE**:
   - Dynamic registration issues `client_secret` for `token_endpoint_auth_method: "client_secret_post"`.
   - `/oauth/token` exchanges auth code when `client_id` & `client_secret` are passed in form body with valid `code_verifier`, and rejects invalid `code_verifier` or mixed Basic+body credentials.
2. **OAuth 2.1 `120s` Persistent `refresh_token` Grace Window**:
   - Rotating a `refresh_token` succeeds and persists `rotationGrace`.
   - Replaying the old `refresh_token` within `120s` for the same `client_id` + `resource` returns the exact same rotated `access_token` + `refresh_token` (with decremented `expires_in`).
   - Replaying after `120s` (mocked clock) or with a different `client_id`/`resource` returns `400 invalid_grant`.
3. **Path Traversal & Symlink Escape Guard**:
   - Rejects `../outside.txt`, `.env`, `.ssh/id_rsa`, `*.pem`.
   - Creates a temporary symlink inside workspace pointing outside `WORKSPACE_ROOT` and verifies `read_file` and `edit_file` reject it via `fs.realpathSync.native`.
4. **4-Stream Redaction & `[已打码]` Write-Back Rejection**:
   - Verifies chunk-split UTF-8 Chinese keys + multiline YAML block scalars + JSON + PEM secrets redact cleanly to `[已打码]` while benign `>=24`-char identifiers (e.g. `job_20261213_sample_test_name`) remain uncorrupted.
   - Verifies `edit_file` rejects any `new_text` containing `[已打码]` with `REDACTION_MARKER_REJECTED` and preserves the original file.
5. **Clean-Room `job_start` + `wait_seconds` + `job_list` + `-pid` Process-Group Kill**:
   - Sets a fake secret env var (`BRIDGE_INTERNAL_SECRET=topsecret`) in parent process; verifies spawned child cannot see it, receives `HOME`/`TMPDIR` inside `/tmp/mcp-job-*`, and does not get unsolicited `DATABASE_URL`/`DB_PATH`/`DATA_DIR` injected.
   - Verifies `job_start({ wait_seconds: 20 })` returns early in a single round-trip when a short script finishes, reports `log_tail_truncated` / `log_cap_reached` accurately, `job_list` exposes active/recent jobs, and `job_stop` preserves an already-finished job's real status.
   - Spawns a parent + child subprocess tree (`node -e` spawning a sleeping grandchild) and verifies `job_stop` terminates **both** PIDs via `-pid` process group signaling.
   - Command policy matrix: `gh` allows only `pr create/view/list/diff/checks` (`GH_TOKEN` required and injected only for `gh`); `git` blocks global flags before the subcommand (`--no-pager`, `-C`, `--git-dir`); `rg`/`grep` block `--hidden`/`--no-ignore`/`-u`/`-.` before `--`; raw network binaries and exec wrappers → `COMMAND_BLOCKED`; `git push` passes only in the exact `push origin <prefix>/<name>` form without `..`, and only that shape keeps the real `HOME`.
   - E2E sanctioned push: a `wt/<name>` worktree branch committed via `git_write` reaches a local bare remote through `job_start git push origin wt/<name>`, while `push origin main` is refused before spawn.
6. **Split `git_read` & `git_write` Sandbox**:
   - Allows `git_read` and `git_write` (`worktree_add`/`add`/`commit`/`worktree_remove`) on any in-project directory or worktree via `cwd` (e.g. `.worktrees/bot-memory` or main repo `.`).
   - Refuses `worktree_remove` on workspace root or plain non-worktree directories, throws `GIT_FAILED` on git command errors, and hard-blocks `push`, `remote`, `config`, `-c`, `--no-index`, `--contents`, `:` pathspec magic, and escaping paths/symlinks.
7. **End-to-End `/mcp` over HTTP (smoke & annotations)**:
   - `401` without a token; bare paths (`/mcp`, `/oauth/register`, `/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`) return a bare `404`.
   - Path-aware discovery documents reachable (`/.well-known/oauth-authorization-server/<PREFIX>` returns prefixed `token_endpoint`; `/.well-known/oauth-protected-resource/<PREFIX>/mcp` returns prefixed `resource`).
   - Full round-trip: dynamic register → authorize (PKCE, approve via CSRF form) → token exchange → `initialize` → `tools/list` (verifies all 13 tools, `RO`/`REVERSIBLE_WRITE`/unannotated gates, and non-empty `.describe()` on every parameter) → `read_file` (compact JSON + `<line>|` prefix); `tools/list` without `mcp-session-id` → `400`.
8. **Multi-Workspace Routing & Confinement (E2E)**:
   - Boots a bridge with `workspaceRoots: { proj2: ws2 }`, completes the full OAuth dance, then verifies:
     - `list_projects` returns `[{ name: "default", is_default: true }, { name: "proj2", is_default: false }]`;
     - `read_file` with `project: "default"` hits the default root, with `project: "proj2"` hits `ws2`;
     - unknown `project` **and** empty-string `project` → `PROJECT_NOT_FOUND` (no silent fallback);
     - `create_file` with `path: "../escape.txt"` inside a named root → `PATH_OUTSIDE_WORKSPACE`, nothing written outside;
     - named-root confinement pinned e2e: `.env` → `PATH_FORBIDDEN`, symlink escaping the named root → `PATH_OUTSIDE_WORKSPACE`;
     - `list_dir` (omitted `path` defaults to `"."`), `search_text`, and `git_read { action: "status", project }` route to the named root; `job_start` with `wait_seconds` runs inside the named root and appears in `job_list`.
   - `createBridge` startup validation rejects invalid names (`bad/name`) and non-existent directories (realpath failure).
