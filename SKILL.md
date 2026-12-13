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
  │   ├── mcpServer.ts                  # McpServer factory registering 4 core tool groups
  │   ├── auth/
  │   │   └── oauth21.ts                # RFC 9728 / 8414 / 7591 + PKCE + client_secret_post + 120s grace
  │   ├── security/
  │   │   ├── pathGuard.ts              # Lexical + fs.realpathSync.native + .env/.ssh/*.pem block
  │   │   └── credentialPrivacy.ts      # 4-stream line-buffered UTF-8 redaction + [已打码] write guard
  │   ├── tools/
  │   │   ├── fsTools.ts                # list_dir, read_file, edit_file (auto-backup)
  │   │   ├── jobTools.ts               # job_start, job_status(wait_seconds), job_stop (-pid kill)
  │   │   └── gitTools.ts               # Controlled read-only main + _worktrees/ write sandbox
  │   └── jobs/
  │       └── jobManager.ts             # Clean-room env isolation + detached process group + 32MiB cap
  └── tests/
      └── bridge.test.ts                # 6 mandatory Vitest acceptance test suites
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
- Use `StreamableHTTPServerTransport` from `@modelcontextprotocol/sdk/server/streamableHttp.js` + `isInitializeRequest` from `@modelcontextprotocol/sdk/types.js`:
  - `POST /mcp`: if `mcp-session-id` header matches an active session in `Map<string, SessionEntry>`, reuse its transport; if absent and body `isInitializeRequest(body)`, create a new `McpServer` + `StreamableHTTPServerTransport({ sessionIdGenerator: () => randomUUID() })`, connect, store by `sessionId`, and handle request. Return `400` JSON-RPC error if missing/unknown session on non-initialize requests.
  - `GET /mcp`: SSE notification stream for an existing `mcp-session-id`.
  - `DELETE /mcp`: close and remove the session entry.
  - Session idle TTL cleanup (e.g., 30 minutes).
  - Every `/mcp` (`POST`/`GET`/`DELETE`) request **must** validate `Authorization: Bearer <access_token>` first; on failure return `401 Unauthorized` with header:
    `WWW-Authenticate: Bearer resource_metadata="https://bridge.example.com/.well-known/oauth-protected-resource"`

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

### 1.3 Cloudflare Access Hardening on `/oauth/authorize`
- **Recommended default posture**: create a Cloudflare Access policy blocking `https://bridge.example.com/oauth/authorize*` (return `403` / require Zero Trust email OTP) during normal day-to-day usage so public scanners cannot probe your authorization page.
- Temporarily allow `/oauth/authorize` only for the ~60 seconds when pairing a new web connector in `gemini.google.com`, then re-enable the Access lock; `/mcp`, `/.well-known/*`, `/oauth/register`, and `/oauth/token` stay reachable by Google's OAuth/MCP client.

---

## 2. OAuth 2.1 — Exact 6-Endpoint JSON Contracts & Pitfall Guards

Persist OAuth state (`clients`, `authorizationRequests`, `authCodes`, `accessTokens`, `refreshTokens`) to disk (e.g. `./data/oauth_store.json` with atomic write `tmp` + `rename`) so server restarts do not drop paired sessions or active grace windows.

### Endpoint 1: `GET /.well-known/oauth-protected-resource` (RFC 9728)
- **Response `200 application/json`**:
  ```json
  {
    "resource": "https://bridge.example.com/mcp",
    "authorization_servers": ["https://bridge.example.com"],
    "scopes_supported": ["bridge:mcp", "offline_access"],
    "resource_documentation": "https://bridge.example.com/"
  }
  ```

### Endpoint 2: `GET /.well-known/oauth-authorization-server` (RFC 8414)
- **Response `200 application/json`**:
  ```json
  {
    "issuer": "https://bridge.example.com",
    "authorization_endpoint": "https://bridge.example.com/oauth/authorize",
    "token_endpoint": "https://bridge.example.com/oauth/token",
    "registration_endpoint": "https://bridge.example.com/oauth/register",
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

### Endpoint 3: `POST /oauth/register` (RFC 7591 Dynamic Client Registration)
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

### Endpoint 4: `GET /oauth/authorize` & `POST /oauth/authorize`
- **Query params on `GET`**: `response_type=code`, `client_id`, `redirect_uri`, `scope`, `code_challenge`, `code_challenge_method=S256`, optional `state`, optional `resource` (defaults to `https://bridge.example.com/mcp`, must match expected resource).
- Render HTML approval page with strict security headers (`Cache-Control: no-store`, `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'; base-uri 'none'`), `HttpOnly` browser token cookie + hidden CSRF token bound to the pending request (`300s` TTL).
- On `POST` approve: issue single-use `code` (`300s` TTL), redirect `302` to `${redirect_uri}?code=...&state=...`.

### Endpoint 5: `POST /oauth/token` (Critical Compatibility & 120s Grace Window)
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

### Endpoint 6: `POST / GET / DELETE /mcp`
- Enforces `Authorization: Bearer <access_token>` (`expiresAt > now`, `resource === expectedResource`, scope includes `bridge:mcp`), then delegates to `StreamableHTTPServerTransport`.

---

## 3. Four Minimal Core Tool Groups (Exact Schemas & Guards)

Register these 4 tool groups on `McpServer` using `zod`:

### Group 1: `list_dir` & `read_file` (Context-Bomb & Secret-File Guards)
- **`list_dir`**
  - Input: `{ path: string (relative to workspace root), max_depth?: number (1..5, default 2), max_entries?: number (1..500, default 500) }`
  - Output: `{ root: string, entries: Array<{ path: string, type: "file" | "dir", size?: number }>, truncated: boolean }`
  - Guards:
    - Always skip `node_modules`, `.git`, `dist`, `.next`, `.turbo`, `coverage` by default.
    - Hard cap `500` entries (`truncated: true` if stopped early) so directory scans never blow host context limits (e.g., 1M-token overflow).
- **`read_file`**
  - Input: `{ path: string, start_line?: number (min 1, default 1), end_line?: number (default start_line + 199, max span 500 lines) }`
  - Output: `{ path: string, start_line: number, end_line: number, total_lines: number, content: string, truncated: boolean }`
  - Guards:
    - Lexical + `fs.realpathSync.native` containment check inside `WORKSPACE_ROOT`.
    - Explicitly refuse reading `.env`, `.env.*`, `.ssh/`, `*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`.
    - Pass output through the streaming credential redactor (`[已打码]`).

### Group 2: `edit_file` (Reversible & Redaction-Safe Editing)
- Input: `{ path: string, old_text: string, new_text: string, expected_replacements?: number (default 1) }`
- Output: `{ path: string, replacements: number, backup_path: string }`
- Guards:
  1. Lexical + `fs.realpathSync.native` check (reject `..` traversal and symlinks resolving outside `WORKSPACE_ROOT` or into protected `.git` / `.env` targets).
  2. **Redaction write-back rejection**: if `new_text` (or `old_text`) contains `[已打码]`, immediately throw `REDACTION_MARKER_REJECTED` before touching disk.
  3. Require exact match count === `expected_replacements`.
  4. **Mandatory pre-overwrite backup**: copy original file to `~/.remote-mcp-bridge/backups/<timestamp>_<encoded_relpath>` before atomic write.

### Group 3: `job_start`, `job_status`, `job_stop` (Async Clean-Room Execution)
- **`job_start`**
  - Input: `{ command: string, args?: string[], cwd?: string, timeout_seconds?: number (1..5400, default 1800) }`
  - Output: `{ job_id: string, pid: number, status: "running", temp_dir: string }`
  - Guards:
    - Concurrency cap: max `3` concurrent jobs; max runtime `90m` (`5400s`); combined stdout/stderr log cap `32 MiB`.
    - **Clean-room environment isolation**: build child `env` from scratch keeping ONLY `PATH`, `HOME`, `USER`, `LANG`, `LC_ALL`, `TZ` (strip bridge `.env` tokens/OAuth secrets!). Redirect data/DB env vars (`DB_PATH`, `DATABASE_URL`, `DATA_DIR`, `TMPDIR`, etc.) into a fresh `/tmp/mcp-job-<uuid>` directory.
    - Spawn with `detached: true` (`nice -n 19` where available on POSIX) and **never** use `shell: true` with untrusted command strings (validate command allowlist / direct binary + args array; hard-block `ssh`, `sudo`, proxy mutations, and remote git pushes).
- **`job_status`**
  - Input: `{ job_id: string, wait_seconds?: number (0..25, default 0), tail_lines?: number (1..500, default 120) }`
  - Output: `{ job_id: string, status: "running" | "completed" | "failed" | "stopped" | "timed_out", exit_code: number | null, signal: string | null, duration_ms: number, log_tail: string, log_truncated: boolean }`
  - `wait_seconds` (`0..25`s) performs a short-blocking wait that resolves **immediately** when the job finishes, eliminating 60s tool timeouts and wasteful polling loops.
  - `log_tail` passes through the line-buffered streaming redactor.
- **`job_stop`**
  - Input: `{ job_id: string }`
  - Output: `{ job_id: string, status: "stopped" }`
  - Kill the **entire process group** via `process.kill(-pid, "SIGTERM")`, wait up to `2000ms`, and send `process.kill(-pid, "SIGKILL")` if any child/grandchild survives.

### Group 4: Controlled `git_op` (Read-Only Main + `_worktrees/` Sandbox)
- Input: `{ action: "status" | "diff" | "log" | "show" | "worktree_add" | "worktree_list" | "worktree_remove" | "add" | "commit", worktree_name?: string, paths?: string[], message?: string, ref?: string }`
- Output: `{ ok: boolean, stdout: string, stderr: string }`
- Guards:
  - Read-only actions (`status`, `diff`, `log`, `show`, `worktree_list`) run safely on main repo.
  - Write actions (`add`, `commit`, `worktree_add`, `worktree_remove`) are locked strictly inside `<WORKSPACE_ROOT>/_worktrees/<worktree_name>` verified by lexical + `fs.realpathSync.native`.
  - **Hard-block** `push`, `remote`, `fetch`, `pull`, `config`, `-c`, `--no-index`, `--contents`.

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

## 5. Mandatory Vitest Acceptance Suite (`tests/bridge.test.ts` — 6 Cases)

Your implementation is **not done** until all 6 test suites below pass in `vitest run`:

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
5. **Clean-Room `job_start` + `wait_seconds` + `-pid` Process-Group Kill**:
   - Sets a fake secret env var (`BRIDGE_INTERNAL_SECRET=topsecret`) in parent process; verifies spawned child cannot see it and receives `TMPDIR`/`DATA_DIR` inside `/tmp/mcp-job-*`.
   - Verifies `job_status({ wait_seconds: 5 })` returns early when a short script finishes in <1s.
   - Spawns a parent + child subprocess tree (`node -e` spawning a sleeping grandchild) and verifies `job_stop` terminates **both** PIDs via `-pid` process group signaling.
6. **Controlled `git_op` Sandbox**:
   - Allows `status` on main repo and `worktree_add` + `commit` inside `_worktrees/`.
   - Hard-blocks `push`, `remote`, `config`, `-c`, and any path resolving outside `_worktrees/`.
