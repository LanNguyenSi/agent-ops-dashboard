# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

> The version headings below are deploy-provenance tags for the hosted app. The private root `package.json` version is not bumped for every tag and may lag the latest entry here; the published npm packages (`@opentriologue/client`, `@opentriologue/mcp`) are versioned independently.

## [Unreleased]

### Security

- **cross-spawn 7.1.2 in every lockfile.** Lockfile-only update from 7.0.6 for GHSA-ghv9-86vm-4v8m (critical; command injection on Windows when spawning batch files). No direct dependency or code changed.
- **minimatch 11.0.10.** Lockfile-only update of the four dev-only `minimatch` 11.0.8/11.0.9 records (dashboard and gateway ESLint, `@eslint/config-array`, `@typescript-eslint/typescript-estree`) for GHSA-3924-r96c-gp9w (low; a `__proto__` key bypasses the cache-key weighting of the shared matcher cache). No direct dependency or code changed.
- **minimatch 11.0.12, again.** The npm non-major update (#139) put the four dev-only `minimatch` records back on 11.0.9 one day after the fix above; lockfile-only update to 11.0.12 for GHSA-3924-r96c-gp9w. No direct dependency or code changed.
- **No new advisory per pull request.** A new `audit-diff.yml` workflow calls the agent-dx reusable `audit-diff` workflow at a pinned commit on pull requests that touch a `package.json` or lockfile. It fails when the head adds an npm advisory the base branch does not have, at any severity; the existing `Audit` gate still fails only on high and critical. It would have stopped #139, which put `minimatch` back on 11.0.9 (low).
- **semver 7.8.6 and 6.3.2 in the lockfile.** Lockfile-only update of 4 vulnerable records for GHSA-rfgr-cjwv-66j6 (moderate; quadratic CPU use when parsing a crafted version range). No source or dependency-range changes.
- **vite 8.3.8 in the lockfile.** Lockfile-only update for GHSA-p4f5-76q4-ffq7 (critical; code execution through a Vite dev server that is exposed to the network), together with the packages the new release needs. No source or dependency-range changes.

### Documentation

- README names who needs the dashboard; the architecture doc now says the activity page's reconnect replays missed events through the proxy's `cursor` parameter.

## [0.4.1] - 2026-11-17

Fixes, Node 24 and dependency security updates. The npm packages are released alongside: `@opentriologue/client` 0.2.2 and `@opentriologue/mcp` 0.3.2.

### Changed

- Dependency updates (#132), shipped in the npm packages: `@opentriologue/client` 0.2.2 raises its runtime ranges to `commander` ^12.1.0, `axios` ^1.21.0 and `chalk` ^5.6.2; `@opentriologue/mcp` 0.3.2 moves to `@modelcontextprotocol/sdk` ~1.32.2 and `zod` ^4.6.7. No source change in either package.
- Dependency updates: `renovate.json` extends the shared `github>LanNguyenSi/renovate-config` preset (weekly grouped patch/minor pull requests, 7-day minimum release age, no automerge, majors only through the Dependency Dashboard).
- Runtime and CI move from Node 20 (EOL) to Node 24 LTS; `@types/node` ^24 for the gateway (dashboard stays on its Node 22 image with `@types/node` ^22; the published `@opentriologue/client` and `@opentriologue/mcp` keep `^20.0.0` because their `engines` still allow older Node). The gateway image and `Dockerfile.dev` build on `node:24`; CI runs lint, build and test on Node 22 and 24, and the audit and publish workflows use Node 24. No code changes were needed.
- Removed the `GHSA-vfj7-8cjw-p6xm` (braces) entry from `.github/audit-allowlist.json`: GitHub withdrew the advisory on 2026-10-23, and `npm audit` no longer reports it in this repo's lockfile tree(s), so the gate stays CLEAN with an empty `entries` list. `scripts/audit-gate.mjs` is unchanged.
- The gateway image installs no npm of its own: both `packages/gateway/Dockerfile` stages dropped `npm install -g npm@11`. That line worked around an npm 10 arborist crash on the `@vitest/coverage-v8` peer pin and was added while the base image was Node 20; `node:24-alpine` already ships npm 11, so the line only added a registry round trip to every stage.

### Fixed

- The activity page resets its reconnect backoff when the event stream opens, not only when the first event frame arrives. A stream that connected and then stayed idle used to carry the delay built up by the failed attempts into its next disconnect; reconnect attempts that never open still grow the delay as before.
- `GET /api/events/stream` no longer drops the headers hooks put on the reply. The success path writes its headers with `reply.raw.writeHead`, which bypasses Fastify's header flush, so `@fastify/cors`'s `Access-Control-Allow-Origin` (allowlist via `GATEWAY_ALLOWED_ORIGINS`) never reached the browser. The stream's own four headers are now applied on top of `reply.getHeaders()`, so hook headers survive and a name collision resolves to the stream's value exactly once.

### Security

- **`hono` 4.13.18** (GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v, GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6): the lockfile resolves 4.13.18 (was 4.13.13), which fixes `csrf()` ignoring `text/ping` requests, `validator('form')` skipping multipart bodies with extra parameters, `mount()` forwarding paths that bypass scoped middleware, RegExpRouter skipping wildcard middleware, and the `css` helper HTML injection (affected: `< 4.13.16`). Lockfile only, pulled in through `@modelcontextprotocol/sdk`; the declared ranges are unchanged.
- **`@hono/node-server` 2.1.5** (GHSA-rmxm-3fg6-px4f): the lockfile resolves 2.1.5 (was 2.0.12), which fixes `serveStatic` decoding the request path a second time and so letting a request bypass middleware on static paths (affected: `>= 1.19.10, < 2.1.3`). Lockfile only, pulled in through `@modelcontextprotocol/sdk`, whose range is unchanged.
- **`follow-redirects` 1.16.2** (GHSA-mrwp-f3q8-3g9p): the lockfile resolves 1.16.2 (was 1.16.1), so cross-realm `sensitiveHeaders` arrays are no longer discarded and custom credentials no longer follow redirects (affected: `>= 1.16.0, <= 1.16.1`). Lockfile only, pulled in through `axios`.
- **`@hono/node-server` 2.1.8** (GHSA-jpvv-r467-5p4w): the lockfile resolves 2.1.8 (was 2.1.5), which answers a request path containing a raw backslash with 400 instead of treating the backslash as `/`.

## [0.4.0] - 2026-10-25

Activity-stream replay, live paths without mock data, and a set of dependency security fixes. `/api/agents` now needs `TRIOLOGUE_HEALTH_URL` (see Changed). The npm packages are released alongside: `@opentriologue/client` 0.2.1 and `@opentriologue/mcp` 0.3.1.

### Fixed

- The activity page now replays the events it missed while disconnected: the stream proxy maps the hook's `?cursor=` to the gateway's `Last-Event-ID`, and answers `502` with a JSON error instead of throwing when the gateway is unreachable.
- When the replay query behind `/api/events/stream` fails, the gateway now answers `503` with a JSON error before any event-stream header is written, instead of opening an empty stream. The browser sees a failed connection, so the activity page retries with a growing backoff (the hook resets its backoff only after a frame arrives) and the same cursor.
- An agent that goes offline and is then deleted records a single `agent.disconnected` event.
- The gateway subscribes to live events before the replay query on `/api/events/stream` and de-duplicates by id, so an event emitted during the replay is no longer lost.
- A failed database migration no longer removes the `/api/events*` routes; only the state routes depend on a migrated database.
- `ops_heartbeat` (MCP) reports a failure instead of `success: true` when the gateway answers `404` or another non-2xx status for the heartbeat.
- The pending CI status of repo health is reachable: the latest workflow run is requested whatever its status.
- `make health` exits non-zero and prints `Health check failed` when the endpoint does not answer; its help text no longer claims to check production. New `make health-gateway`. The `docker-up` and `dev-docker` help text now says they start no gateway.
- The default `GITHUB_REPOS` in `docker-compose.yml` uses `owner/repo` pairs.
- `@opentriologue/client` no longer compiles its test files into `dist/` (the `tsconfig.json` build now excludes them), and `src/cli.ts` runs the CLI only when it is the main module, so importing it (as the new tests do) no longer parses `process.argv`. The `agent-ops` binary behaves as before. The package gained a vitest suite with a coverage gate.

### Changed

- The gateway records `agent.disconnected` in the durable event log when an agent goes offline or is deleted (payload `{ agentId, name, reason }`).
- `/api/agents` reads the Triologue health URL from the new `TRIOLOGUE_HEALTH_URL` variable instead of a hard-coded host. Unset, it answers `503` (`NOT_CONFIGURED`); on failure it answers `502` (`UPSTREAM_FAILED`) instead of returning mock agents. `/api/alerts` never returns sample alerts: it is empty when `GITHUB_REPOS` is unset and answers `500` when rule evaluation fails. Operators who relied on the old host must set `TRIOLOGUE_HEALTH_URL`.

### Security

- **next 16.3.8** (GHSA-3w37-wq28-93x7, GHSA-4jqv-mc3x-m676, GHSA-39w2-rjm5-chcv, GHSA-f87g-xv8r-7p7x, GHSA-mcj8-r9mp-w47p, GHSA-cjq9-62q9-8jv4): the lockfile resolves 16.3.8 with its matching `@next/env` and `@next/swc-*` packages and the `next` dependency floor is now `^16.3.8`.
- **`@modelcontextprotocol/sdk` 1.32.1** (GHSA-6qxp-vccf-f47h, task aff72e2b): the lockfile resolves 1.32.1 and the `@opentriologue/mcp` dependency range is now `~1.32.1`, so consumers cannot resolve an affected version. Since 1.30.1 the SDK's HTTP server transports apply a 4 MiB default request-body limit and a 100-message batch cap.
- **follow-redirects 1.16.1, hono 4.13.13, vite 8.3.5** (GHSA-8r9p-f939-6h3c, GHSA-q3jh-wrc6-jgq8, GHSA-5r4p-p66f-jhc7, GHSA-587h-7wmj-h5pm, GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw): in-range lockfile updates with their dependency closure (`launch-editor`, `rolldown`, `lightningcss`). vite is a development dependency.
- **sharp 0.35.5** (GHSA-wq5f-xc86-pv6w, task aff72e2b), installed through `next`: the lockfile resolves 0.35.5 with matching `@img/*` binaries and the `sharp` override floor is now `^0.35.5`.
- **next 16.4.3** (GHSA-673q-mjm6-r5xr, GHSA-2464-fhr4-w9xw, GHSA-p3m5-59mp-jv5r): the lockfile resolves 16.4.3 with its matching `@next/env` and `@next/swc-*` packages, which fixes two unauthenticated remote code execution paths (`use cache` functions returning typed arrays, the Image Optimization API with SVG files) and a Server Actions denial of service.
- **body-parser 2.4.0** (GHSA-27r3-jxmh-p828): the lockfile resolves 2.4.0 (with content-type 2.1.0, iconv-lite 0.7.3 and qs 6.16.1, which it requires), so trailing bytes after a compressed request body no longer cause a denial of service.
- **fast-uri 3.1.9 and 4.2.3** (GHSA-w74x-v6f9-j3xg, GHSA-wjr9-j795-jxcr, GHSA-xhq7-xmqj-769h, GHSA-333x-w4r6-6crp): the lockfile resolves 3.1.9 and 4.2.3, which fixes scheme spoofing, host confusion, path equivalence and scheme injection in URI parsing. It is installed through `ajv` and `fast-json-stringify`.
- **fastify 5.12.7** (GHSA-389g-gv7q-r4x8): the lockfile resolves 5.12.7, which fixes a header validation bypass via case-sensitive `propertyNames`.
- **ip-address 10.7.4** (GHSA-rxp7-6hxx-x8q5): the lockfile resolves 10.7.4, which fixes quadratic-time matching of a zone identifier in `Address6`, so a long input string can no longer stall a process.
- **undici 7.30.1** (GHSA-xjj6-f33q-929c, GHSA-4qv8-2p9j-2685, GHSA-f72v-6w45-q472): the lockfile resolves 7.30.1, which fixes a denial of service via excessive content-encodings, unbounded memory in the EventSource parser and a Subresource Integrity bypass. It is a development dependency (installed through `jsdom`).
- **zod 4.6.7** (GHSA-mrhx-c7xc-m3w5): the lockfile resolves 4.6.7, so validating an oversized constrained collection no longer exhausts memory.

### Added

- `npm audit` gate: an ID-scoped, dated allowlist (`.github/audit-allowlist.json`) with one entry for GHSA-vfj7-8cjw-p6xm (braces 3.0.3, dev dependency only, no upstream fix; reviewBy 2027-01-08). The gate step now captures `npm audit --audit-level=high --json` and classifies it with the dependency-free `scripts/audit-gate.mjs`, vendored from depsight commit be8c7ea, so any other HIGH or CRITICAL advisory still fails the job. A dependency-free self-test (`node --test scripts/audit-gate.test.mjs`) runs before the gate.

- The `Audit` gate is re-vendored from depsight #172: `scripts/audit-gate.mjs` now treats a report whose `metadata.vulnerabilities` HIGH plus CRITICAL tally disagrees with, or is missing against, its `vulnerabilities` map as UNCLASSIFIED (exit 3), prints npm's stderr itself through a sanitiser (each line behind an `npm stderr| ` prefix, reduced to a safe character set, length and count bounded) instead of the workflow step copying it raw, and the gate step fails (exit 3) when the classifier exits 0 without the `npm audit gate: CLEAN` line. The non-blocking report step prints npm's output between `::stop-commands::` and a per-run random resume token. The allowlist entries are unchanged. Tracker task dbbc4994.

## [0.3.3] - 2026-10-04

Security and deploy-hardening patch: advisory fixes across the dependency tree, Docker images built from the root lockfile, and CI/publish workflow hardening. No breaking changes.

### Security

- Lockfile advisory fixes since 0.3.2 (CVE sweeps 2026-08-04 through 2026-09-30): ip-address 10.4.0 to 10.7.2 (GHSA-2vr4-cq9g-pvrc, GHSA-rpw4-54j3-4h4q; the `ip-address` override floor is now `^10.7.2`), undici 7.29.0 to 7.30.0 (GHSA-3wwx-pv8p-q78v, dev-only), qs 6.16.0 (GHSA-x5fp-wj9c-mxmx, GHSA-4mjr-xmp4-gh2g), fast-uri 3.1.8 and 4.1.5 (GHSA-5jgf-p345-68v8, GHSA-f65p-4m7j-42xc, GHSA-fph4-wmhf-6fwf, GHSA-jqff-g426-hqxp, GHSA-hrr3-gc8f-f4qj), brace-expansion 1.1.21 and 5.0.12 (GHSA-q2hr-2g5m-vwhr, GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p), plus fastify 5.12.1 in `packages/gateway` (GHSA-3m5p-2c4r-xxw2, GHSA-w2qp-rph6-63g4) and in-range fixes for the browserslist chain, postcss-selector-parser and deepmerge-ts.
- A new `audit.yml` workflow runs an `npm audit` regression gate on pull requests and distinguishes an audit-endpoint outage from real findings.
- Bumped axios 1.18.1 to 1.20.0 (the `@opentriologue/client` floor is now `^1.20.0`) for the advisories published 2026-09-30 against axios < 1.20.0 (for example GHSA-r4gj-5m52-g5wh).
- Bumped next 16.3.4 to 16.3.6 (GHSA-vcvr-r3jv-pc5j, critical RCE in `next/og`; the `next` floor in the root `devDependencies` and `apps/dashboard` is now `^16.3.6`) and fastify 5.12.1 to 5.12.5 (GHSA-4mh8-r7rc-xpvc, plus the high advisories GHSA-667r-xxjv-c9mm, GHSA-p68q-wchp-6fh7, GHSA-hwr6-493r-vm6h and GHSA-9q9j-q6p8-xq58 fixed in 5.12.2; the `packages/gateway` floor is now `^5.12.5`), published 2026-09-30. Lockfile records hand-applied (version, resolved, integrity from the registry) for `next`, its pinned `@next/env` and `@next/swc-*` siblings, and `fastify`; no package moved or was added.

### Fixed

- The gateway's SSE event union now lists all six events it broadcasts on `/events` (the previously missing `agent:deleted` and `agent:command` included), and the registry's `emit` and the broadcast frames are typed against it, so an unlisted event name fails `tsc`.
- The gateway build no longer ships compiled tests in `dist/` (`tsconfig.build.json` excludes `__tests__`), which also keeps them out of the Docker image.
- The dashboard `PipelineChart` tooltip label formatter is narrowed so `next build` compiles against recharts 3.10 and later.
- Deploy: the `.relay.yml` `pre_update` hook no longer rebuilds the old checkout with `--no-cache` before the pull, and both the gateway and dashboard image stages install npm 11 first (the bundled npm 10 crashes resolving the `@vitest/coverage-v8` peer pin); the dashboard image also drops `--legacy-peer-deps`, which dropped the `@testing-library/dom` peer.
- Any lockfile resolution that places `next` under
  `apps/dashboard/node_modules/next` instead of the hoisted root
  `node_modules/next` breaks `npm run lint -w apps/dashboard` with
  `Cannot find module 'next/dist/compiled/babel/eslint-parser'`, because
  `eslint-config-next`'s parser hard-requires that path via a bare
  `require()`, which only resolves when `next` sits in an ancestor
  `node_modules` of wherever `eslint-config-next` itself resolves. A
  from-scratch npm lockfile regeneration (`rm package-lock.json && npm
  install --package-lock-only`) is one way to produce that placement.
  `next` is now declared as
  a root `devDependency` (the same range as `apps/dashboard`'s own
  declaration) purely to anchor its hoist target so that placement cannot be
  produced; the root package never imports it. The same regeneration
  also surfaced one more hoist-placement artifact, fixed the same way:
  `@eslint/js` is now a root `devDependency` (`^9.0.0`) so the phantom
  peer-only `eslint@9.x` node that satisfies `eslint-config-next`'s
  bundled plugins keeps its own matching `@eslint/js`, instead of
  colliding with the unrelated gateway's real `eslint@10.x` and its
  `@eslint/js@10.x` (`npm ls --all` reported the 9.x node `invalid`
  otherwise). These two root `devDependency` anchors are also documented
  in [README.md](README.md#dependency-notes).

  The `overrides["@octokit/request"]` entry is narrowed to the nested
  `content-type` dependency only (`{ "content-type": "^2" }`), not the
  whole package: `@octokit/request` past 10.0.9 pulls `content-type@3.x`,
  which requires Node >=22 and warns `EBADENGINE` under this repo's Node
  20 CI job; pinning just the nested dependency lets `@octokit/request`
  itself resolve freely within its manifest range. The prior
  `overrides.fastify` pin (`5.12.1`) is removed; the committed lockfile
  already resolves `fastify` at 5.12.1 and `npm ci` reproduces that
  exactly, so the override added no constraint the lockfile does not
  already impose. A deliberate from-scratch resolve moves `fastify` to
  a newer 5.12.x, inside the range that `packages/gateway` declares, which
  is the intended behaviour.

  Neither change widens an advisory-relevant range past what CI already
  runs, and the lockfile edit for the two anchors is limited to the root
  package entry (`packages[""].devDependencies`); no other package
  record moves, is added, or is removed relative to the lockfile before
  this change. Verified on clean extracts, under npm 10.8.2 (node
  20.20.2) and npm 10.9.8 (node 22.23.2): `npm ci --dry-run`, `npm ci`,
  `npm ls --all`, a no-op `npm install --package-lock-only`, and
  `npm audit --audit-level=high` all exit 0 (0 invalid/missing, 0
  vulnerabilities), `npm run lint -w apps/dashboard` exits 0, and a
  from-scratch `rm package-lock.json && npm install --package-lock-only
  && npm ci && npm run lint -w apps/dashboard` also exits 0 with 0
  `EBADENGINE` warnings.
- CVE sweep 2026-09-11: bumped next 16.2.11 -> 16.3.4 (GHSA-2xp9-vwfh-vxw4,
  GHSA-p293-qw3h-jr36, critical RCE), sharp 0.35.3 -> 0.35.4
  (GHSA-rgj7-g3m4-5g8c), hono 4.13.0 -> 4.13.7 (GHSA-gqvv-2mrq-wpjv,
  GHSA-g6gw-c38x-mqfc, GHSA-crvj-82cr-hjcx), vitest and @vitest/mocker
  4.1.9 -> 4.1.11 (GHSA-82fw-gwwq-j7x9, dev-only), and js-yaml 4.3.1 ->
  4.3.2 (GHSA-2883-xcg3-v3hh, dev-only). Lockfile plus range-floor bumps,
  within-major.
- The gateway and dashboard Docker images now build from the root context
  and install with `npm ci`, so the deployed dependency tree is the tree
  CI just tested against the root lockfile, instead of `npm install`
  re-resolving a fresh tree from the workspace's own `package.json` (the
  gateway's `fastify` drifted to 5.12.3 in the image while the lockfile
  pinned 5.12.1). A new CI job (`docker-smoke`) builds both images via
  `docker-compose.prod.yml` and runs `scripts/check-image-versions.sh`
  to fail the build on any future drift.
- `docker-compose.yml` (the default file `docker compose up -d` in the
  README quickstart uses) is migrated to the same root-context shape as
  `docker-compose.prod.yml`; it was left on `context: ./packages/gateway`
  and `context: ./apps/dashboard` after the change above, so the quickstart
  no longer built at all (`"/package-lock.json": not found`). A separate,
  pre-existing `network traefik declared as external, but could not be
  found` failure on a fresh machine is unrelated to this build error; the
  README quickstart now documents the `docker network create traefik`
  prerequisite instead.
- The root `.dockerignore` patterns (`node_modules`, `.next`, `dist`, ...)
  only matched the repo root, not nested workspace directories; with a
  root build context they let a host-side `apps/dashboard/node_modules`,
  `.next`, and `packages/*/node_modules`/`dist` (77 MB measured) into the
  build context, where `COPY apps/dashboard apps/dashboard` copied them
  over the tree `npm ci` / `npm run build` had just produced inside the
  image. Recursive `**/node_modules`, `**/.next`, `**/dist`, `**/coverage`,
  `**/*.tsbuildinfo` and `**/.env*` (with the two committed `.env.example`
  files negated back in) bring the context down to 2.1 MB.
- `scripts/check-gateway-image-versions.sh` is renamed to
  `scripts/check-image-versions.sh` (it always checked both images, not
  only the gateway's) and hardened: a package absent from
  `package-lock.json` now fails the check with a distinct message instead
  of silently passing (`null == null`), a package missing from the image
  while the lockfile pins it fails with its own message, its default
  `workdir` is read from the image itself
  (`docker image inspect --format '{{.Config.WorkingDir}}'`) instead of
  hardcoding the gateway's, and the lockfile lookup mirrors node's
  resolution order (the workspace's own `node_modules` first, then the
  hoisted root `node_modules`) instead of picking whichever matching path
  happens to be shortest.
- `packages/gateway/Dockerfile` and `apps/dashboard/Dockerfile` no longer
  `COPY` the sibling workspace manifests (`packages/client`,
  `packages/mcp`, and each other's `package.json`). The prior comment
  claiming `npm ci` refuses to run without them was not reproduced: built
  with npm 11.19.1 and only the root manifests plus the target workspace's
  own `package.json`, both images still resolve the pinned versions from
  the lockfile (gateway's `fastify` 5.12.1, dashboard's `next` 16.2.11);
  neither workspace imports `@opentriologue/client` or
  `@opentriologue/mcp`. Removing the unused `COPY` lines also stops the
  `npm ci` layer from invalidating on unrelated sibling-manifest edits.
- `docker-compose.prod.yml` (and, to match, `docker-compose.yml`) now name
  the built images explicitly (`image: agent-ops-dashboard-gateway` /
  `agent-ops-dashboard-app`) instead of letting compose derive them from
  the checkout directory's basename; `container_name` is unchanged. The
  `docker-smoke` CI job also resolves each image's id right after building
  it and checks that id rather than the mutable tag: the id pins the
  checked artifact to the image this step built, so a later re-tag of the
  same name can't shift what the check inspected.
  The names are now explicit instead of derived from the checkout
  directory's basename, even though the derived names were already
  identical.
- The `docker-smoke` CI job gained a 30-minute timeout, an explicit
  `actions/setup-node@v5` (Node 22) step for the check script's `node`
  dependency, a build of `docker-compose.yml` (catches the regression
  above), a boot check per image (`docker run -d`, then `curl` `/health`
  for the gateway and `/api/health` for the dashboard, expecting 200), and
  a negative-control step asserting `scripts/check-image-versions.sh`
  rejects a package absent from the lockfile, so the null-vs-null bug
  above cannot regress silently.

### Changed

- Publish workflows now install npm with `npm install -g npm@^11.5.1` (the documented trusted-publishing floor) instead of the floating `npm@11`. CI only; no package code change.

- `@opentriologue/mcp` is bumped to 0.3.0 for its next publish (minor, not
  patch): the zod `^3` to `^4` migration (PR #75) changes the advertised
  tool schemas in the published artifact. SDK 1.29+ (currently pinned
  ~1.30.0) converts zod-4 schemas via `zod/v4-mini` `toJSONSchema` instead
  of `zod-to-json-schema`, so `tools/list` `inputSchema` no longer emits
  `additionalProperties: false` and `z.record` schemas gain
  `propertyNames: {type: "string"}`. Runtime validation is unchanged,
  unknown keys are still stripped. Decision recorded: the old advertised
  strictness is not restored via `.strict()` for now; if that changes, it
  ships together with the McpServer runtime-test follow-up (task e64595ed)
  so a real server exercises the schemas.
- `packages/mcp` builds with plain `tsc` again. The
  `--max-old-space-size=8192` workaround (introduced in 394980e for a
  TS2589/OOM condition that the zod-4 alignment resolved) was dead weight:
  a cold build peaks at roughly 287 MB against the ~4.2 GB default heap.
  The now-unused `cross-env` devDependency is removed. The formerly
  vestigial nested `@modelcontextprotocol/sdk` lockfile entry under
  `packages/mcp` is already gone; the remaining nested entries there are
  uniform (every workspace pins vitest 4.1.9 and npm gives each its own
  nested copy), functional, not a version conflict.
- CI: `release.yml` now passes step values into `run:` scripts through `env:` and shell variables instead of interpolating `${{ }}` expressions into the script text. No behavior change for normal tags and versions.

## [0.3.2] - 2026-06-16

Security patch (tsx/esbuild advisories) plus a gateway 404 fix and CI hardening. The published npm packages (`@opentriologue/mcp`, `@opentriologue/client`) are unchanged and not re-released.

### Security

- **Bumped tsx to ^4.22.4** to clear two esbuild advisories: GHSA-gv7w-rqvm-qjhr and GHSA-g7r4-m6w7-qqqr (PR #60). tsx is a dev/build dependency; no runtime change to the deployed gateway or dashboard.

### Fixed

- **`DELETE /agents/:id` now returns 404 when the agent does not exist** (PR #58). Previously the gateway returned 200 on a delete of an unknown agent ID, masking missing-agent bugs in callers.

### Changed

- **CI: fail loudly on dashboard test failures** (PR #59). Removed the `|| echo` mask that was swallowing non-zero exit codes from the dashboard test step, so a real test failure now fails the workflow run instead of silently passing.

## [0.3.1] - 2026-06-09

Security patch for the gateway's local-run path, plus dependency hygiene. Deployed from `master` (Docker); this tag is deploy provenance. The published npm packages (`@opentriologue/mcp`, `@opentriologue/client`) are unchanged and not re-released.

### Security

- **Stopped tracking the stale committed gateway `dist` bundle** (PR #56, finding #40). The checked-in `packages/gateway/dist` predated the auth/CORS hardening in `src`: it registered wildcard CORS, had no `requireAuth` on any route, and emitted `Access-Control-Allow-Origin: *` on the SSE stream, and a non-Docker `npm start` ran that stale artifact directly via `node dist/index.js`. The bundle is now untracked (`git rm --cached`), `dist/` is gitignored, and a `prestart` `tsc` step rebuilds the hardened source before a non-Docker start. Docker production was unaffected (the Dockerfile already rebuilds from source).

### Changed

- **Dependency hygiene** (dev / lockfile, no change to the deployed runtime): hono advanced to `4.12.23` via lockfile resolution for 4 MEDIUM CVEs (PR #55, transitive, not a direct dependency), vitest bumped to `^4.1.8` in the `mcp` package devDependencies (CVE-2026-47429, PR #54), and stale planforge / scaffoldkit bootstrap artifacts removed (PR #53).

## [0.3.0] - 2026-05-25

**Headline: Closed the public-DELETE hole on the prod gateway. `https://ops.opentriologue.ai/gateway/*` now requires `Authorization: Bearer <GATEWAY_TOKEN>` on every mutating route, and the CORS allowlist replaces `origin: '*'`. Plus three months of accumulated dependency hardening and the open-source surface.**

### Added

#### Gateway auth (`packages/gateway`, @agent-ops/gateway 0.2.0)

- **Bearer-token authentication** (#48). New `packages/gateway/src/auth/` module:
  - `auth.ts`: Fastify `preHandler` reads `GATEWAY_TOKEN` env. Constant-time comparison via `timingSafeEqual` (length-prechecked). Missing token loud-fails the route with **HTTP 503** so deployments without secrets fail noisily instead of silently allowing everything. Wrong or missing `Authorization: Bearer <token>` returns 401.
  - `cors.ts`: comma-separated `GATEWAY_ALLOWED_ORIGINS` allowlist replaces `origin: '*'`. Defaults: `http://localhost:3000` (dev), `https://ops.opentriologue.ai` (prod).
  - 47 unit tests across the gateway suite, including malformed-header, blank-env, and case-insensitive `Bearer` parsing.
- **Auth applied to every mutating route**: `POST /agents/register`, `POST /agents/:id/heartbeat`, `DELETE /agents/:id`, `POST /agents/:id/command`, all `/api/state/*` writes, the top-level `/events` SSE, and `/api/events*`. `/health` deliberately stays public for Traefik/Docker liveness probes.

#### Client SDK + CLI (`packages/client`, @opentriologue/client 0.2.0)

- `AgentOpsClient` constructor accepts an optional `{ token }` option that attaches `Authorization: Bearer` to every request. Backwards-compatible (additive).
- `loadConfig()` reads `AGENT_OPS_GATEWAY_TOKEN` from env into the new `gatewayToken` field.
- `agent-ops register/heartbeat/status` thread the token through every `new AgentOpsClient(...)` automatically.
- `agent-ops config` now prints whether the gateway token is set (without revealing the value).
- Error formatter `describeError()` surfaces upstream `error.response.data.error` so a 401 actually says `UNAUTHORIZED` instead of `Request failed with status code 401`.

#### MCP server (`packages/mcp`, @opentriologue/mcp 0.2.0)

- Reads `GATEWAY_TOKEN` from env into `Config.gatewayToken`; the gateway client attaches `Authorization: Bearer` only when set (no `Bearer undefined` headers).

#### Dashboard (`apps/dashboard`)

- New server-side `lib/gateway/client.ts` (`gatewayFetch` helper). Every `app/api/gateway/**/route.ts` Next proxy now forwards the token automatically.
- SSE proxy at `/api/gateway/events/stream` forwards upstream `Content-Type` on error responses so the browser sees the actual 401/503 body instead of an empty event stream.

### Changed

- **CORS**: `@fastify/cors` plugin is now configured with the `GATEWAY_ALLOWED_ORIGINS` allowlist (no more `origin: '*'`). The `/api/events/stream` route stopped echoing the duplicate `Access-Control-Allow-Origin: *` header.
- `docker-compose.yml` and `docker-compose.prod.yml` plumb `GATEWAY_TOKEN` + `GATEWAY_ALLOWED_ORIGINS` into the gateway service, and `GATEWAY_TOKEN` into the dashboard service. Prod compose now uses long-form `env_file: .env` with `required: false` so fresh-clone CI runs do not fail.
- `.env.example` + `.env.production.example` document the new variables with safe defaults.
- Root `npm test` now uses `--workspaces --if-present` so workspaces without a `test` script no longer fail the suite.

### Security

- **axios `^1.15.2`** (#41) + **`ip-address` override `^10.1.1`**: clears 15 Dependabot alerts (4 HIGH, 10 MEDIUM, 1 LOW).
- **`apps/dashboard` next `^16.2.6`** (#43) + scoped postcss override (#44): closes 13 CVEs.
- **postcss `^8.5.14`** (#40) + root postcss override (#42): clears MEDIUM Dependabot alert #35 and its regression.
- **qs `6.15.2`** (#45): CVE-2026-8723.
- Gateway no longer accepts unauthenticated `DELETE /agents/:id` from the public internet (the original motivation for this release).

### Fixed

- `@modelcontextprotocol/sdk` pinned to `~1.29.0` (#47): resolves TS2589 `Type instantiation is excessively deep` blocking the MCP build.
- `apps/dashboard` integration + contract tests short-circuit when `localhost:3000` is unreachable, so `npm test` is now green from a fresh clone (was failing on master with `ECONNREFUSED`).
- Deleted dead `apps/dashboard/lib/agents/gateway-sse.ts` (zero callers, would have broken under the new auth gate because browser `EventSource` cannot set headers).
- `docker-compose.yml` default `GITHUB_REPOS` list replaced dead `git-batch-cli` reference with `agent-dx` (#38).

### Build / CI

- `@opentriologue/client` is now publishable; the MCP publish workflow runs in the right build order so `@opentriologue/client` builds before `@opentriologue/mcp` consumes it (#37).
- `packages/mcp` build runs with `NODE_OPTIONS=--max-old-space-size=8192` and an incremental tsc cache (#46).

### Documentation

- Open-source surface added (#39): LICENSE, CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, plus GitHub issue + PR templates.

### Verification

- `npm test`: gateway 47 + mcp 35 + dashboard 28 = 110 tests green.
- Preflight: `ready: true`, confidence 0.74.
- Live dogfood against `https://ops.opentriologue.ai/gateway/*` proved every probe:
  - `GET /health` without token: **200** (public, as designed).
  - `GET /agents` / `POST /agents/register` / `DELETE /agents/:id` / `GET /api/events` without token: **401 UNAUTHORIZED**.
  - Same routes with token: **200**.
  - Wrong token: **401**. Lowercase `bearer`: **200** (case-insensitive header).
  - Dashboard proxy at `https://ops.opentriologue.ai/api/gateway/agents`: **200** with 3 agents (token threaded server-side).
  - CORS allowlist probed with `Origin: https://ops.opentriologue.ai` (allowed): response carries `access-control-allow-origin: https://ops.opentriologue.ai`. With `Origin: https://evil.example` (disallowed): the response carries no `access-control-allow-origin` header, so the browser blocks the read.

### Upgrade notes

- **Set `GATEWAY_TOKEN`** in your gateway's `.env` before deploying this release. Without it every authenticated route returns 503 by design (per the no-silent-errors policy). Generate a value with `openssl rand -hex 32`.
- External agents using `@opentriologue/client` should pass `{ token: process.env.AGENT_OPS_GATEWAY_TOKEN }` to `new AgentOpsClient(...)`, or set `AGENT_OPS_GATEWAY_TOKEN` so the bundled CLI picks it up automatically.
- The same token value is read on the gateway side (`GATEWAY_TOKEN`) and on the client side (`AGENT_OPS_GATEWAY_TOKEN` / `GATEWAY_TOKEN` for MCP). Pick one secret, set it everywhere it's consumed.

## [0.2.0] - 2026-05-01

**Headline: Absorbed the former `LanNguyenSi/ops-mcp` standalone repo as `packages/mcp`, established the npm publish flow for `@opentriologue/mcp`, and killed type drift between the MCP wrapper and the gateway client.**

### Added

#### MCP server (`packages/mcp`, `@opentriologue/mcp`)

- **Imported as workspace** (#33). Source byte-identical to `LanNguyenSi/ops-mcp@master`. Mirrors the existing `packages/gateway` and `packages/client` layout: own `package.json`, `tsconfig.json`, `vitest.config.ts`. Package name unchanged (`@opentriologue/mcp`), `publishConfig.access: public` preserved. The standalone GitHub repo can now be archived.
- **Manual publish workflow** (#34). `.github/workflows/publish-mcp.yml`, `workflow_dispatch` only, with a `dry-run` boolean input that runs `npm publish --dry-run` against npm without uploading. The real publish step uses `NODE_AUTH_TOKEN: secrets.NPM_TOKEN`. Permissions: `contents: read`.

#### Client (`packages/client`, `@opentriologue/client`)

- **State-store types** mirror `packages/gateway/src/state/state.schema.ts`: `StateEntry`, `StateKeyInfo`, `StateListResult`, `CasConflictError`. The client SDK now describes the full agent-ops surface (registry + state) at the type level.

### Changed

- **Type drift killed** (#35). `packages/mcp/src/types.ts` becomes a re-export shim: `Agent`, `AgentStatus`, `RegisterPayload`, `HeartbeatPayload`, plus the new state-store types are pulled from `@opentriologue/client`. `RegisterAgentInput` is an alias for `RegisterPayload`. `RegisterAgentResult` becomes `Pick<Agent, "id" | "name" | "status" | "registeredAt">`. `Agent.lastSeen` tightened from `string | null` to `string` (verified against `packages/gateway/src/registry.ts`, which never returns null), `tags` from optional to required, `status` to the strict `AgentStatus` union.
- `packages/mcp` adds `@opentriologue/client` as a workspace dependency. Build order: client builds before mcp.
- `@modelcontextprotocol/sdk` pinned to `~1.28.0` in `packages/mcp` (1.29.0 triggers `TS2589 Type instantiation is excessively deep` when resolved through the workspace).
- `packages/mcp/tsconfig.json` excludes `*.test.ts` / `*.spec.ts` from compilation so `dist/` ships only runtime files.
- `packages/mcp/package.json` `repository.url` points at the new monorepo path with `directory: "packages/mcp"`.

### Removed

- `LanNguyenSi/ops-mcp` standalone repo removed from the README's external companion list, since it now lives as `packages/mcp/` inside this monorepo. The README's "Companion projects" section is renamed to "Other ways in" to reflect the change.

### Repository structure

```
agent-ops-dashboard/
├── apps/
│   └── dashboard/            # Next.js frontend (ops.opentriologue.ai)
└── packages/
    ├── gateway/              # Fastify REST API + SSE + State Store
    ├── client/               # @opentriologue/client CLI + SDK
    └── mcp/                  # @opentriologue/mcp, MCP server for AI agents (new)
```

### Verification

- `npm run build` (all four workspaces): green; client builds before mcp via the new dependency.
- `npm test`: 67 tests pass (gateway 32, mcp 35).
- `npm publish --workspace=@opentriologue/mcp --dry-run`: 10.0 kB tarball, 30 files.

## [0.1.0] - 2026-04-15

**Headline: First tagged release of the agent-ops dashboard — a unified
ops view for repo health, agent activity, and live agent registry with
persistent state, deployed to production via agent-relay.**

This is the baseline release. Everything below describes the feature set
the dashboard ships with today, carved out of the monorepo's full
history (`apps/dashboard`, `packages/gateway`, `packages/client`).

### Added

#### Dashboard

- **Repo health dashboard** — multi-repo overview backed by the GitHub
  API, with a Sync button that clears the GitHub cache and forces a
  fresh fetch.
- **Activity feed tab** — live agent events via Server-Sent Events,
  with sessionStorage persistence so events survive page navigation,
  Last-Event-ID replay, named-event listeners, and agent-ID → name
  resolution through `/api/gateway/agents`. Styling aligned with the
  dashboard design system.
- **Dashboard API for agent consumption** — documented HTTP surface
  for external agents to read repo and activity state.

#### Gateway (`packages/gateway`)

- **PostgreSQL state store** — `agent_state` table with full CRUD +
  compare-and-swap semantics (12 tests).
- **Agent registry** — `agent-registry.json` persisted on a named
  Docker volume so agents survive rebuilds; agents restart in
  `offline` state and heartbeat re-activates them.
- **Activity events** — `agent_events` table + SSE
  `/api/events/stream` with Last-Event-ID replay (21 tests).
- **Register / heartbeat proxy routes** —
  `/api/gateway/agents/register` and `/heartbeat`.
- **SSE proxy through Next.js** — dashboard can reach the gateway
  even when the browser can't touch the internal Docker URL.
- **32 gateway tests** covering SSE leak and validation paths.
- **SQL migrations** copied into the Docker build output.

#### Deployment & ops

- **Traefik + agent-relay deployment** — `.relay.yml` descriptor
  consumed by `agent-relay` for VPS rollouts; `env_file` upstreamed
  to the VPS-local compose override; gateway bound to localhost on
  the host.
- **GitHub token via env vars**, never checked into compose.
- **Cross-references** — README links to `depsight`, `ops-mcp`,
  `lava-ice-logs/ENGINEERING.md`, and the repo-dashboard CLI, so
  operators can navigate the wider ops-stack.

### Fixed

- **Security** — axios ≥ 1.15.0, next ≥ 16.2.3, eslint 10, picomatch
  high-severity bumps; additional sweep of HIGH vulnerabilities.
- **Repo scoping** — `listAllReposForUser` now scopes by owner and
  returns `full_name` so multi-account setups don't leak across
  projects.

### Release infrastructure

- This release introduces `.github/workflows/release.yml`, triggered
  on `v*` tags. It reuses the existing `ci.yml` via `workflow_call`,
  extracts this CHANGELOG section for the tagged version, and
  publishes the GitHub Release via `softprops/action-gh-release@v2`.
- Root `package.json` version aligned at `0.1.0` to match the tag.
  Workspace packages (`apps/dashboard`, `packages/gateway`,
  `packages/client`) keep their own versions and can be tagged
  independently in the future.
