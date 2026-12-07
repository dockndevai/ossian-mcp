# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.2] - 2026-11-30

### Changed
- Routine dependency maintenance: `npm audit` (moderate+ runtime, high+ overall) reported 0 vulnerabilities — nothing to fix this pass. Took in-range patch bumps for `@types/node` (26.6.6 → 26.6.11) and `vitest` (5.1.1 → 5.1.2). No feature or behavior changes.

### Maintenance
- Weekly dependency/security maintenance: `npm audit fix` bumped the transitive `cross-spawn` 7.0.6 → 7.1.2, resolving GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f (critical, `npm audit` now reports 0 vulnerabilities for both runtime and dev). No direct dependency changed; `npm outdated` reported nothing else in range to bump.

## [0.3.1] - 2026-11-23

### Security
- Bumped transitive `hono`/`@hono/node-server` (via `@modelcontextprotocol/sdk`) past two moderate advisories (GHSA-qv5m-9pm6-hqp3, GHSA-jpvv-r467-5p4w, GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6, GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v) via `npm audit fix`. No direct dependency range changed.
- Updated `vitest` devDependency to the latest patch within its existing `^5.1.0` range.

## [0.3.0] - 2026-11-11

### Security
- Strict mode (`*_REQUIRE_HUMAN_APPROVAL`) now refuses an action whose target's version cannot be read (it used to proceed unpinned), and the approval prompt no longer calls reversible changes (moves, config changes) irreversible.
- **Approval prompts are fully reviewable.** Arguments are shown in full up to 16 000 characters (previously cut at 1500, so a padded prefix could hide the tail of a long statement); a longer action is refused instead of approved blind. Secret redaction in prompts matches whole words (`bypass`/`tokenizer` are no longer shown as `[redacted]`).
- **Approval no longer fails open on timeout.** The human-approval prompt used the MCP SDK's default
  60 s request timeout, and a timeout fell through to "approved" (the `OSSIAN_ALLOW_FORGET` gate had
  already passed). A prompt nobody answered therefore auto-approved an irreversible erase. A timeout
  is now a refusal, and the wait defaults to 5 minutes.

### Added
- **Approvals are bound to the exact action.** The prompt shows the tool, the full (secret-redacted)
  arguments and a fingerprint; every approval and refusal is written to the audit log as
  `"audit":"approval"` with the fingerprint, resource version and `approvedBy` (`human` / `flag-only`).
- **Approvals are bound to what will be erased.** `forget_session` lists the session's memories through
  Ossian before the prompt and again after the human answers, and refuses if the set changed. The token
  is the count plus a SHA-256 over each memory's id and content hash (not `lastUsedAt`/`useCount`, so
  `recall` does not invalidate an approval). Ossian returns at most 200 memories per list call, and its
  erase endpoint has no precondition, so the check is a pre-flight (see SECURITY.md).
- `OSSIAN_REQUIRE_HUMAN_APPROVAL=true` — refuse `forget_session` when the client cannot elicit.

Tracking issue: https://github.com/dockndevai/mcp-core/issues/1

## [0.2.7] - 2026-11-09

### Changed
- Routine dependency maintenance: `npm audit --audit-level=high` reported 0 advisories (no high/critical vulnerabilities to fix this pass). Took in-range patch bump for `vitest` (5.0.5 → 5.1.0). No feature or behavior changes; `npm audit` reports 0 vulnerabilities.

## [0.2.6] - 2026-11-02

### Changed
- Routine dependency maintenance: `npm audit --audit-level=high` reported 0 high/critical advisories. `npm audit fix` cleared a moderate `@hono/node-server` advisory (`serveStatic` double path-decoding, GHSA-rmxm-3fg6-px4f, 2.1.1 → 2.1.5, transitive via `@modelcontextprotocol/sdk`); `npm audit` now reports 0 vulnerabilities. Took an in-range patch bump for `@types/node` (26.6.5 → 26.6.6). No feature or behavior changes.

## [0.2.5] - 2026-10-26

### Security
- Bump transitive `body-parser` and `fast-uri` (via `npm audit fix`) to clear
  1 high (`body-parser` DoS via trailing bytes after a compressed request
  body) and 1 moderate (`fast-uri` URI scheme/host confusion, 4 advisories)
  vulnerability. `npm audit` reports 0 vulnerabilities.

### Changed
- Patch bump `@modelcontextprotocol/sdk` (1.32.1 → 1.32.2), in-range.

## [0.2.4] - 2026-10-19

### Changed
- Routine dependency maintenance: `npm audit --audit-level=high` reported 0 advisories (no high/critical vulnerabilities to fix this pass). Took in-range patch bumps for `vitest` (5.0.3 → 5.0.5) and `zod` (4.6.6 → 4.6.7). No feature or behavior changes.

## [0.2.3] - 2026-10-12

### Security
- Bump `@modelcontextprotocol/sdk` to 1.32.1 (fixes a high-severity OAuth
  client advisory: credentials could be sent to an authorization server
  chosen by the MCP server) and refresh transitive dependencies
  (`fast-uri`, `hono`, `ip-address`, `proxy-addr`, `source-map-js`) to clear
  5 further high/moderate/critical advisories. `npm audit` reports 0
  vulnerabilities.

### Changed
- Patch/minor bump `@types/node`, `tsx`, `vitest`, and `zod` to their latest
  in-range releases.

## [0.2.2] - 2026-09-12

### Changed
- Bring dependencies and CI to current majors: `zod` ^4, TypeScript ^7, `@types/node` ^26, `tsx` ^4.23, and GitHub Actions (checkout v7, setup-node v7, action-gh-release v3, gitleaks v3, codeql-action v4). Clears the open Dependabot updates; `npm audit` reports 0 vulnerabilities.

## [0.2.1] - 2026-09-10

### Documentation
- Document the interactive-confirmation (MCP elicitation) behaviour in the safe-by-default section.

## [0.2.0] - 2026-09-10

### Added
- **Human-in-the-loop confirmation for destructive actions**, via MCP [elicitation](https://modelcontextprotocol.io/specification/draft/client/elicitation). When the connected client supports elicitation, `forget_session` now pause and ask the **human** to approve the exact action before it runs — a model can echo a confirmation string, but it cannot approve a prompt shown to the user. Clients that don't advertise elicitation fall back to the existing `*_ALLOW_*` flag gate, so enabling this is never *more* permissive than before.

## [0.1.2] - 2026-09-09

### Changed
- Require **Node 22** (previously Node 20); the updated dependency tree needs Node ≥ 22.19. CI and release workflows, the Dockerfile base image, and `engines` were updated.
- Bump the test runner `vitest` to ^5.0.0.

### Security
- Refresh the dependency tree so `npm audit` reports **0 vulnerabilities**.

## [0.1.1] - 2026-08-31

### Added
- **Safe-by-default security model** (`src/security.ts`): access modes
  (`read-only` / `read-write` / `admin`), per-tool capability gating, namespace
  allowlist and protected namespaces, an opt-in gate for the irreversible
  `forget_session` (`OSSIAN_ALLOW_FORGET`), dry-run for writes, and a JSON audit
  log. The server now starts read-only, exposing only the four read tools until
  the mode is raised deliberately.
- **MCP tool annotations** on every tool (`readOnlyHint`, `destructiveHint`,
  `idempotentHint`, `openWorldHint`), derived from each tool's capability.
- **Tests** (vitest) for the policy engine and annotation consistency.
- **CI/CD**: build+test, CodeQL, dependency audit and secret scan workflows;
  tag-driven release to npm with provenance; optional Official MCP Registry
  publish over GitHub OIDC.
- Project docs: `SECURITY.md`, `docs/CLIENTS.md`, `PUBLISHING.md`, `.env.example`,
  issue/PR templates, code of conduct, Dockerfile.

### Changed
- Bump `@modelcontextprotocol/sdk` to ^1.30.0 to clear known dependency
  advisories flagged by supply-chain scanners.
- Refactored the single-file server into `config` / `security` / `server` /
  `ossian/client` / `tools/{read,write,admin}` modules. No change to tool
  behaviour or the Ossian API surface.

## [0.1.0]

### Added
- Initial release: a thin MCP adapter over an Ossian installation. Seven tools —
  `ask_documents`, `list_namespaces`, `list_documents`, `add_document_from_url`,
  `remember`, `recall`, `forget_session` — for grounded document Q&A with
  citations and durable agent memory.
