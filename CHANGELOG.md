# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Require Node.js 22.12 or later, the minimum of the bundled Hono Node
  adapter, and test Node 22 and 24 in CI. Node 20 reached end of life in
  April 2026. The desktop bundle now declares the same minimum.
- Publish releases through npm trusted publishing instead of a stored token.
- Run CI weekly so a change to Wave's schema surfaces without a new commit.

## [2.0.1] - 2026-12-26

### Security

- Update cross-spawn, Hono, the Hono Node adapter, and Sentry to versions
  without known vulnerabilities.

## [2.0.0] - 2026-10-28

### Security

- Update the root and Worker Hono Node adapters to 2.1.5 for
  [GHSA-rmxm-3fg6-px4f](https://github.com/advisories/GHSA-rmxm-3fg6-px4f).

### Changed

- Require Node.js 20 or later and remove Node 18 from the CI matrix. The
  previous dependency already required Node 20; the package now declares
  that requirement explicitly.

### Added

- Optional Sentry error reporting for the local server, off unless
  `SENTRY_DSN` is set. Reports carry only the error type, a fixed message,
  stack frames, the tool name, and a Wave 5xx status; no financial data,
  tool arguments, or Wave responses are sent. See `docs/privacy.md`.

## [1.0.9] - 2026-10-17

### Security

- Patched vulnerable dependencies (b6243f6). The MCP SDK floor is now
  `^1.31.0`, which fixes the OAuth credential binding advisory
  ([GHSA-6qxp-vccf-f47h](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-6qxp-vccf-f47h)),
  and the lockfile resolves patched versions of the HTTP and parsing
  libraries the SDK pulls in. Full audits of the package and the hosted Worker
  report no vulnerabilities. ([#7])

### Added

- Source for the hosted connector's SDK v2 transport (modern `/mcp` requests,
  connection-scoped default business). The npm package and desktop bundle are
  unchanged by it. ([#3])

[#3]: https://github.com/oliverames/wave-mcp-server/issues/3
[#7]: https://github.com/oliverames/wave-mcp-server/issues/7

## [1.0.8] - 2026-09-22

### Fixed

- The hosted connector no longer forgets the default business. The Worker's
  Durable Object reruns the server factory whenever it restarts, including
  after an idle eviction, so a default set with `wave_set_default_business`
  was lost a few minutes later and the next call failed with "No business
  selected." The Worker now keeps the default in Durable Object storage. The
  factory takes a new `onDefaultBusinessChange` option for this. ([#4])
- A bare business UUID is now accepted anywhere a `business_id` is. Wave's
  API only recognizes the base64 GraphQL id and answered a UUID with "could
  not be found." The server now wraps a UUID into that form, and the
  `business_id` descriptions say which format is expected.

[#4]: https://github.com/oliverames/wave-mcp-server/issues/4

## [1.0.7] - 2026-09-02

### Fixed

- Account reads no longer fail with "Cannot return null for non-nullable field
  AccountSubtype.archivable". Wave began returning null for `archivable` on
  some account subtypes while the schema still declares it non-nullable, so
  GraphQL discarded the entire response and no account or balance could be
  read. The `AccountFields` fragment now selects only `subtype { name value }`,
  the two fields the account tools render. `wave_list_account_subtypes` still
  reads both `archivable` and `systemCreated` from its own query.

## [1.0.6] - 2026-08-27

### Fixed

- Trace-id generation no longer assumes `globalThis.crypto`. The package
  supports node >=18, where that global is not exposed by default, so
  `randomHex` threw "Cannot read properties of undefined (reading
  'getRandomValues')" and every traced request failed on Node 18. It now falls
  back to the `node:crypto` WebCrypto instance.

## [1.0.5] - 2026-08-27

### Fixed

- The npm `version` hook now stages `worker/src/brand-assets.js`, so the hosted
  `REMOTE_SERVER_INFO` version ships in the release commit. Without it the 1.0.4
  tag was pushed with a stale 1.0.3 worker version and the release job failed
  its consistency check before publishing.

## [1.0.4] - 2026-08-27

### Fixed

- Corrected the resource count stated in the README.

### Changed

- Tagged release restoring agreement between the git tag, `package.json`, and
  the published npm version. 1.0.3 reached npm without a matching tag, so no
  GitHub release existed for it.

## [1.0.3] - 2026-08-26

### Added

- **Structured logging**: JSON lines on stderr, with levels and child loggers.
  Set `WAVE_LOG_LEVEL` to `debug`, `info`, `warn`, `error`, or `silent`
  (default `info`). stderr is deliberate: stdout carries the MCP stdio JSON-RPC
  stream and must stay clean. No new dependency, so this runs unchanged under
  Cloudflare Workers.
- **Granular error types**, so callers can branch on failure mode rather than
  parse message text: `WaveValidationError`, `WaveRateLimitError` (carries
  retry-after), `WaveNotFoundError`, `WaveTimeoutError`, `WaveServerError`
  (carries status), and `WaveNetworkError` (carries cause). Exposed on the
  `internals` object returned by `createWaveServer`.
- **Health check resource** `wave://health`: version, live Wave API
  connectivity, uptime, write gating, credential presence, and default
  business. The API probe is a real request on every read, so a degraded API
  shows up immediately.
- **W3C Trace Context propagation**, off by default, enabled with
  `WAVE_TRACING_ENABLED`. Each Wave request carries a `traceparent` header
  whose trace-id and parent-id come from the CSPRNG, and the same trace ID
  appears in the logs for that request.

### Changed

- `waveFetch` emits structured logs and attaches trace context.
- Rate limits, 5xx responses, transport failures, budget exhaustion, and
  GraphQL `NOT_FOUND` now raise the specific error types listed above rather
  than a bare `WaveError`. All of them still extend `WaveError`, so existing
  `catch` blocks keep working.

### Notes

An in-memory response cache was prototyped during this cycle and removed before
release. It was keyed only on the GraphQL document and its variables, with no
tenant identity in the key, while the hosted connector calls `createWaveServer`
once per Wave user against a module-level cache. It also had no invalidation on
writes, so a freshly created invoice would not appear in a subsequent list.
Neither is acceptable for accounting data, and caching may return later scoped
to reference data only.

## [1.0.2] - 2026-07-27

### Added

- Initial release with complete Wave API coverage
- 74 tools (30 read, 44 write-gated)
- 42 mutations, 11 queries, 7 resources
- 1Password token lookup support
- Hosted OAuth connector (Cloudflare Worker)

## [1.0.1] - 2026-07-20

### Added

- Fork from vinnividivicci/wave_mcp
- Complete rewrite in single-file architecture
- Write gating via `WAVE_ALLOW_WRITES`
