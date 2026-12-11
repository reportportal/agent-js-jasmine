# AGENTS.md

`@reportportal/agent-js-jasmine`: a **Jasmine reporter** plus a façade (`ReportportalAgent`) that owns the launch, reporting to ReportPortal via `@reportportal/client-javascript`. Plain CommonJS JS (no build); Node >= 16; Jest for its own tests.

See `DEV_GUIDE.md` for event flow, item tree, and code patterns.

## Commands

| Task       | Command                                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------- |
| Install    | `npm install`                                                                                           |
| Lint       | `npm run lint` (ESLint over the repo); fix with `npm run format`                                        |
| Test       | `npm test`; one file `npx jest __tests__/jasmine-reportportal-reporter.spec.js`; one test `-t "<name>"` |
| Coverage   | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements)                  |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                                      |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → lint → test:coverage.

## Rules & gotchas

**Event handlers**

- Never `await` a client call in a reporter callback; attach `promiseErrorHandler(response.promise)` and let the client order requests by `tempId`.
- Never throw from a callback; log the error instead.
- Every `startTestItem` pushes onto `parentsInfo`; every finish pops it (`finishParent`). Keep them paired or every later item gets the wrong parent.

**State & lifecycle**

- The launch starts **eagerly in the `ReportportalAgent` constructor**. The reporter has no `jasmineStarted` / `jasmineDone` callbacks.
- Nothing in the reporter finishes the launch. Users must `await agent.getExitPromise()` (it calls `finishLaunch` with the status from `setLaunchStatus`); otherwise the process exits first.
- In multi-process runs, only the parent process calls `getExitPromise()`; children join through `getLaunchStartPromise()` / `getPromiseFinishAllItems()`.
- Top-level `describe` → SUITE, nested `describe` → TEST, `it` → STEP (`getTopLevelType`).
- Suite-level API data (`suiteAttributes`, `suiteDescription`, `suiteTestCaseIds`, `suiteStatuses`, `suiteLogs`) is keyed by the suite **description** (its title), not an id.
- Spec-level API data lives in `additionalCustomParams` and is reset after each item.

**Known traps**

- `reportHooks: true` replaces the globals `beforeAll` / `afterAll` / `beforeEach` / `afterEach` with wrappers (`installHooks`, `makeHooksWrapper`).
- `attachPicturesToLogs` defaults to `true` in code (`reporterConf`) while the README table says `false`; screenshots only work when `global.browser` exists (Protractor).
- Jasmine statuses `pending` / `excluded` / `disabled` are reported as SKIPPED.
- HTTP, retries, auth, proxy and config validation belong to `@reportportal/client-javascript`, not here.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` in the same change.

- `require('@reportportal/agent-js-jasmine')` returns the `ReportportalAgent` class: `getJasmineReporter()`, `getExitPromise()`, `getLaunchStartPromise()`, `getPromiseFinishAllItems(tempId)`.
- Options come only from the constructor config (no `RP_*` env vars here), including `reportHooks`, `attachPicturesToLogs`, `skippedIssue`.
- Public API: `require('@reportportal/agent-js-jasmine/lib/publicReportingAPI')`: log methods, `addAttributes`, `setDescription`, `setTestCaseId`, `setStatus*`, `setLaunchStatus*`, each with an optional `suite` argument.
- `package.json`: `main: ./lib/reportportal-agent`, `files: ["/lib"]`, `engines.node >=16.x`, scripts.

## Tests

- Jest; specs match `__tests__/*.spec.js`. Every `lib/` change comes with a test.
- The client is replaced by the manual mock `__mocks__/@reportportal/client-javascript.js`; extend it instead of adding new mocks.
- Never hit a real ReportPortal.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint` and `npm test` before calling a change done.
- Update `README.md` when a user-facing option or default changes.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency (runtime deps must pass `npm audit`).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `coverage/`, `*.tgz`, or `.codegraph/` data.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
