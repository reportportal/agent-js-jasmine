# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Event flow

| Jasmine / process event | Handler                              | ReportPortal effect                                                                   |
| ----------------------- | ------------------------------------ | ------------------------------------------------------------------------------------- |
| `new ReportportalAgent` | constructor                          | create `RPClient`; `startLaunch` right away                                           |
| `getJasmineReporter()`  | `ReportportalReporter` constructor   | `registerListeners` for `rp:*` events; `installHooks` when `reportHooks`              |
| `suiteStarted`          | `suiteStarted`                       | `startTestItem` (SUITE at top level, TEST nested) with stored suite API data + logs   |
| `specStarted`           | `specStarted`                        | `startTestItem(STEP)` under the current parent                                        |
| wrapped hook start/end  | `hookStarted` / `hookDone`           | `startTestItem` / `finishTestItem` (`BEFORE_SUITE`, `BEFORE_METHOD`, …)               |
| `specDone`              | `specDone`                           | optional screenshot; failed-expectation logs; `finishTestItem` with status + API data |
| `suiteDone`             | `suiteDone`                          | `finishTestItem` with the stored suite status                                         |
| `rp:*` process events   | `addAttributes`, `setDescription`, … | stored on `additionalCustomParams` (spec) or the `suite*` maps (by suite title)       |
| user code               | `agent.getExitPromise()`             | `finishLaunch` with the status from `setLaunchStatus`                                 |

### Item tree

```text
Launch  "launch name"                       started in the ReportportalAgent constructor
└─ Suite "top-level describe"               SUITE
   ├─ "before all" hook                     BEFORE_SUITE (reportHooks only)
   └─ Test "nested describe"                TEST (any nested describe)
      ├─ "before each" hook                 BEFORE_METHOD (reportHooks only)
      └─ Step "it does a thing"             STEP; pending / excluded / disabled → SKIPPED
```

### Multi-process runs

```text
parent process                               child processes (e.g. protractor shards)
new ReportportalAgent → startLaunch
getLaunchStartPromise() → launch id  ──────▶  new ReportportalAgent({ id, … }) joins that launch
                                              getPromiseFinishAllItems(tempId) in afterAll
getExitPromise() → finishLaunch               (children never call getExitPromise)
```

The README's protractor-flake example passes the id as `--params.id`.

### Patterns in the code

- **Parent stack.** `parentsInfo` is a stack of `{ tempId, startTime }`; `getParentInfo` is the top, `getParentOfParentInfo` the one below (hooks attach there). Start pushes, finish pops.
- **Async code refs.** `SpecificUtils.getCodeRef` returns a promise (it resolves the spec file path), so `suiteStarted` / `specStarted` start items inside `.then`.
- **Process-event side channel.** `lib/publicReportingAPI.js` wraps the client's `PublicReportingAPI`; `registerListeners` routes `rp:*` events into the reporter.
- **Hook wrapping.** `installHooks` swaps the Jasmine globals for `SpecificUtils.makeHooksWrapper` versions that report start and finish.
- **Files.** `lib/reportportal-agent.js` (façade, launch lifecycle), `lib/jasmine-reportportal-reporter.js` (callbacks, parent stack), `lib/publicReportingAPI.js`, `lib/specificUtils.js` (agent info, launch object, code refs, screenshots, logs), `lib/constants/`.

### Where to look

| Symptom                                  | Look here first                                                           |
| ---------------------------------------- | ------------------------------------------------------------------------- |
| Process exits before the launch finishes | user didn't `await agent.getExitPromise()`                                |
| Screenshots not attached on failure      | `attachPicturesToLogs`, `SpecificUtils.takeScreenshot` (`global.browser`) |
| Hooks not reported                       | `reportHooks` option, `installHooks`, `hookStarted` / `hookDone`          |
| Wrong parent for nested `describe`       | `parentsInfo`, `getParentInfo` / `getParentOfParentInfo`                  |
| Suite description / attributes lost      | `suite*` maps keyed by suite title; two suites with the same title        |

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.
