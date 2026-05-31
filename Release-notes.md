# Release notes

## 1.1.0 — 2026-05-30

Browser-engine selection across all three Playwright engines and the worker control channel — the provider side of tape-six's early-termination protocol.

- **Browser-engine selection.** `--browser <chromium|firefox|webkit>` / `-b` (env `TAPE6_BROWSER`, precedence CLI > env > default `chromium`) chooses the engine. `supportedBrowsers`, exported from `src/TestWorker.js`, is the single source of truth the CLI validates against and the help text reads. `TestWorker.#init()` dynamic-picks the engine via `playwright[name].launch(...)`; `--no-sandbox` is applied to Chromium only (Firefox and WebKit launch without it). Because Playwright's three engines share one uniform API, Firefox and WebKit needed **zero** engine-specific code beyond that sandbox skip — the whole per-context runner (iframe injection, the `__tape6_reporter` data plane, the control channel) runs unchanged across all three. A browser that fails to launch now **reports a failing assertion** (with an `npx playwright install` / `install-deps` hint) so a missing engine exits non-zero instead of a false-pass exit 0. `postinstall` installs Chromium only; add the others on demand with `npm run browser:all`.
- **Worker control channel.** `TestWorker` now implements the provider side of tape-six's worker control channel. Each test runs in its own `BrowserContext` → `Page` (full origin/storage isolation) with the test in an iframe inside it. The runner stops a worker through `destroyTask(id, reason)`: `done` closes the context; `failOnce` / `timeout` (abort) first **cooperatively drain** the running test — posting `{type: 'tape6-terminate'}` into its iframe so `tape-six` arms `stopTest`, fires the abort signal, and the test unwinds at its next assertion while its cleanup hooks run — then, after `graceTimeout` (`TAPE6_GRACE_TIMEOUT`, default 5000 ms), **force-kill** it by closing the context, the Node-side kill an in-page iframe can't perform on itself. Completion is driven by the page `close` event, never by a reported event, so a force-killed page — which emits nothing — still completes `close(id)` exactly once. A per-worker wall-clock deadline is available via `TAPE6_WORKER_TIMEOUT` (default `0`, disabled).
- **Requires `tape-six` 1.10.0+.** The in-iframe `tape6-terminate` listener the cooperative drain targets ships in tape-six's hub control plane, so the dependency floor moves `^1.7.13` → `^1.10.0`. The force-kill backstop is driver-side and works against any version; the cooperative drain needs 1.10.0+ loaded inside the iframe.
- **Verification.** Chromium and Firefox suites green locally — `npm test` and `npm run test:firefox`, 10 tests / 24 asserts each. Manual control-channel fixtures under `tests/manual/` (not in the default test glob) exercise both halves against tape-six 1.10.0: `hang.mjs` (uncooperative) is force-killed at its configured grace (~1520 ms at a 1500 ms grace), while `cooperative.mjs` unwinds at the next assertion in ~27 ms — well before the kill would fire. WebKit is verified on the matching `mcr.microsoft.com/playwright:v1.60.0-noble` Docker image, since its runtime libs (ICU 74 et al.) are too new for the host. `prettier` clean. (Installing Playwright's browsers on this Ubuntu 26.04 dev host requires `PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64`.)
- **Dependency refresh.** `tape-six` `^1.7.13` → `^1.10.0`; `playwright` `^1.58.2` → `^1.60.0`; `prettier` (dev) `^3.8.1` → `^3.8.3`.

## Earlier releases

The current 1.x series:

- 1.0.3 _Replaced `process.exit()` with `process.exitCode` to prevent truncated output._
- 1.0.2 _Added `--help`/`-h` and `--version`/`-v` CLI options._
- 1.0.1 _Updated dependencies, added `npm run browser` script, improved workflows._
- 1.0.0 _The first official release._
