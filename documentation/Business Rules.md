# Business Rules

This document defines the core business rules. These rules MUST be respected in all implementations unless explicitly approved otherwise.

---

## Security & privacy

- **BR-1 — Loopback only.** The HTTP server binds to `127.0.0.1` exclusively. The bind address is a literal in the settings schema and resets to loopback if tampered with. It is never user-configurable to `0.0.0.0`.
- **BR-2 — Auth on everything but the public catalog.** Every endpoint requires `Authorization: Bearer <token>` except `GET /.well-known/ai-catalog.json` and `GET /health`. The catalog is public because ARD expects it to be crawlable and it contains no secrets.
- **BR-3 — Token entropy.** The bearer token is 32 random bytes (256-bit), generated once on first run (stored in SecretStorage, BR-6c), regenerable from settings.
- **BR-4 — Confined file serving.** Skill files are served only from configured skill roots, only for allowlisted extensions, and only via `safeJoin` (rejects `..`, URL-encoded traversal, and null bytes). The resolved path is additionally `realpath`-checked so a symlink inside a skill folder cannot escape the root. Artifact bodies (a skill's `SKILL.md`, a subagent definition) resolve **by URN through the artifact store, never by parsing a URL**, and are re-checked against their scan root at serve time; an entry whose `url` merely looks like a local route gets no body.
- **BR-5 — Sandbox isolation.** The MCP `execute` tool runs in a QuickJS WASM isolate with no network, no filesystem, no host globals (`fetch`/`require`/`process`), a wall-clock timeout, and a memory cap.
- **BR-6 — No secrets in the catalog.** The bearer token, API keys, and absolute filesystem paths never appear in `ai-catalog.json` or any response body.
- **BR-6a — Bounded requests.** Request bodies are capped (5 MB → `413`) and bearer-token comparison is constant-time (`timingSafeEqual`).
- **BR-6b — `.mcp.json` sync is opt-in and non-destructive.** The plugin writes `<vault>/.mcp.json` only when `syncProjectMcpConfig` is on (default off: the file holds the bearer token and the vault may be published). It changes only `mcpServers.<name>`, never overwrites a file it cannot parse, never writes an empty token, writes only on an actual change, and never deletes the entry when the setting is turned off.
- **BR-6c — Secrets live in SecretStorage, per device.** The bearer token and hosted API key values are kept only in Obsidian's SecretStorage and read at use time; data.json stores only their names and is never written a secret value. Legacy plaintext from older versions is a read-only bootstrap every device copies into its own SecretStorage on load (no device needs re-entry), dropped on rotate/select/clear, purged 60 days after the first migration or via **Remove plain-text copy now**. A configured secret missing on a device is reported (Notice + settings row), never regenerated; the token is generated only on a fresh install (no name, no legacy value).

## ARD conformance

- **BR-7 — Catalog shape.** `ai-catalog.json` is `{ specVersion: "1.0", host?, entries }`, served as `Content-Type: application/json` with `Access-Control-Allow-Origin: *`.
- **BR-8 — Exactly one of `url | data`** per catalog entry. Entries that can satisfy neither are skipped.
- **BR-9 — Score is relevance only.** The `0–100` search score is relevance, explicitly NOT a trust/safety/compliance signal.
- **BR-10 — `representativeQueries` is 2–5 or absent.** If fewer than two can be derived, the field is omitted rather than emitted invalid.
- **BR-10a — Honest paging and federation.** `pageToken` (on `/search` and `/agents`) is an opaque offset into one ranked/listed sequence; a page carries a token only when more results remain, and a token the registry did not issue is a `400 INVALID_ARGUMENT`, never a silent restart at page one. The registry has no upstreams (ARD §5.4): `none` and `auto` answer from the local index, `referrals` adds an empty `referrals` array. Never claim federated results.
- **BR-11 — URN format.** Identifiers match `urn:air:<publisher>(:<segment>)+`; the default publisher is `obsidian` (configurable to a real FQDN for external publishing). Scanned families use fixed namespaces: `skills`, `subagents`.

## Robustness

- **BR-12 — Non-blocking startup.** Skill scanning runs after `onLayoutReady` and yields between chunks; it must never freeze the Obsidian UI.
- **BR-13 — Tolerate bad input.** One malformed `SKILL.md`, a corrupt settings file, or a non-string YAML value must never abort a scan or crash load. Untrusted YAML values are coerced (`asString`); persisted settings are validated with per-field fallback.
- **BR-14 — Deterministic enrichment.** Catalog enrichment uses frontmatter + heuristics only — no network calls, no LLM — so scans are reproducible and offline.
- **BR-15 — Clean lifecycle.** The server stops on `onunload`; ports are released (`closeAllConnections`), and `start` retries `EADDRINUSE` to survive hot-reload.
- **BR-16 — Subagent family is additive and opt-in.** One definition file → one entry; only that file is servable (no bundled assets). `agentFolders` defaults to empty: a default would publish every definition's name, description and tool list through the public catalog on upgrade. Both families land in one scan snapshot and one rebuild; a failing scan of either leaves the previous catalog intact.

---

## Styles

- **The stylesheet styles only this plugin.** Obsidian loads `styles.css` into the whole app, so it must contain no global reset and no bare utility class. `scripts/styles.spec.ts` enforces this on the built file.

## Documentation Guidelines

When a new business rule is mentioned:

1. Add it to this document immediately
2. Use a concise format (single line or brief paragraph)
3. Maintain precision - do not lose important details for brevity
4. Include rationale where it adds clarity
