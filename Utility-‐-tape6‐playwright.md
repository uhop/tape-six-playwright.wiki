<!-- markdownlint-disable-next-line first-line-heading -->

`tape6-playwright` runs test files in a headless browser via Playwright. Each test file gets its own browser context (a separate page and iframe, with isolated cookies and storage) in a headless engine — Chromium by default, or Firefox or WebKit via `--browser`.

# Usage

With tests properly configured (see [Set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests)),
it can be invoked without arguments:

```bash
tape6-playwright
```

`tape6-playwright` follows the same conventions as [tape6](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6)
and accepts the same arguments.

# Configuring `tape6-playwright`

`tape6-playwright` supports the same configuration as [tape6](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6).

Additionally, it supports the following options:

- `--start-server` &mdash; automatically starts `tape6-server` before running tests.
  - Without this flag, `tape6-server` must already be running.
  - The server URL defaults to `http://localhost:3000` and can be overridden with
    `--server-url URL` (`-u`), `TAPE6_SERVER_URL`, or `HOST` and `PORT` environment variables.
- `--browser <chromium|firefox|webkit>` (`-b`) &mdash; the browser engine to run tests in
  (default `chromium`; env `TAPE6_BROWSER`). See [Choosing a browser engine](#choosing-a-browser-engine).
- `--browsers <list|all>` &mdash; fan out over several engines in one invocation
  (env `TAPE6_BROWSERS`; overrides `--browser`). See [Choosing a browser engine](#choosing-a-browser-engine).
- `--h2` &mdash; HTTP/2 mode (env `TAPE6_PROTOCOL=h2`). See [HTTP/2](#http2).

# Choosing a browser engine

Tests run on Chromium by default. Pick another engine with `--browser` (`-b`) or the `TAPE6_BROWSER`
environment variable — `chromium`, `firefox`, or `webkit`. The CLI flag overrides the environment
variable, which overrides the default.

```bash
tape6-playwright --start-server --browser firefox --flags FO
TAPE6_BROWSER=webkit tape6-playwright --start-server --flags FO
```

Only Chromium is fetched on install. Add the other engines on demand (a run that requests a missing
or unrunnable engine fails with an installation hint rather than reporting a false pass):

```bash
npx playwright install firefox webkit   # or: npm run browser:all
# on Linux you may also need: npx playwright install-deps
```

On Linux, `install-deps` needs root. WebKit pulls in the most system libraries; on **Ubuntu 26.04**
they are `libevent-2.1-7t64`, `libavif16`, and `libmanette-0.2-0`:

```bash
sudo npx playwright install-deps webkit
# or install them directly:
sudo apt install libevent-2.1-7t64 libavif16 libmanette-0.2-0
```

Playwright 1.61+ ships native per-distro browser builds (including Ubuntu 26.04), so all three
engines — WebKit included — download and run natively; no Docker is required.

If you are on a distro so new that Playwright does not yet recognize it, the install may fail with
`Playwright does not support <engine> on <distro>` — and a failed install first deletes any existing
browser builds. Until Playwright adds native support, force a known-good platform string to get past
it (the browser binaries themselves are distro-agnostic):

```bash
PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64 npm ci   # or: npx playwright install firefox webkit
```

The per-context model, iframe injection, and the control channel are identical across all three
engines — only the launched browser differs. `--no-sandbox` is applied to Chromium only.

## Running several engines at once

`--browsers` (comma-separated engine names, or `all`; env `TAPE6_BROWSERS`; overrides `--browser`)
fans the suite out over several engines in one invocation. Each engine runs the full suite
sequentially and prints its own summary; a final line gives the per-engine verdict, and the run
exits non-zero if any engine fails. An engine that fails to launch records FAIL and the remaining
engines still run.

```bash
tape6-playwright --start-server --browsers all --flags FO
tape6-playwright --start-server --browsers chromium,webkit --flags FO
```

```
Browser: chromium
  ♥️   tests: 10, asserts: 24, passed: 24, ...
Browser: webkit
  ♥️   tests: 10, asserts: 24, passed: 24, ...

Browsers: chromium PASS, webkit PASS
```

This is the cheap way to catch cross-engine web-platform gaps — an engine missing a spec method
(a Web Streams member, say) passes everywhere else and fails only there, which single-engine
testing never surfaces.

# Server

`tape6-playwright` requires `tape6-server` (from `tape-six`) to serve test files to the browser.
If the server is not reachable, the runner prints instructions on how to start it.

# HTTP/2

`tape6-server` (tape-six 1.12+) can serve HTTPS with HTTP/2 (HTTP/1.1 is still accepted via ALPN).
Opt in with `--h2`, `TAPE6_PROTOCOL=h2`, or the sticky `tape6.server.protocol` configuration —
the runner mirrors the server's flag > env > config resolution:

```bash
tape6-playwright --h2 --start-server --flags FO
tape6-playwright -u https://localhost:3000 --flags FO   # external h2 server
```

`--h2` implies an `https:` server URL and is passed through to a self-launched server. Certificates
are handled automatically: browser contexts run with `ignoreHTTPSErrors`, and the runner's own
control requests trust `TAPE6_CERT` when set (e.g. an mkcert certificate), else the server's cached
auto-generated certificate (`node_modules/.cache/tape6/`), else fall back to relaxed verification
scoped to those requests only — never process-wide.

HTTP/1.1 remains the default: h2 means TLS, and a self-signed certificate blocks service-worker
registration even after an interstitial click-through. Opt in per suite for features that require
h2 — e.g. `fetch()` request-body streaming (`duplex: 'half'`), which Chromium supports over h2/h3
only. The h2 server mode is Node-only; under Bun or Deno the runner starts the server child with
`node` from `PATH`.

# Implementation details

`tape6-playwright` is the main entry point. It detects the runtime and delegates to `tape6-playwright-node` internally.
If needed, `tape6-playwright-node` can be invoked directly to run on Node without the dispatcher.

For Bun or Deno, use `--self` to get the script path:

```jsonc
{
  "scripts": {
    "test": "tape6-playwright --start-server --flags FO",
    "test:bun": "bun run `tape6-playwright --self` --start-server --flags FO",
    "test:deno": "deno run -A `tape6-playwright --self` --start-server --flags FO"
  }
}
```

Then test in different environments:

```bash
npm test
npm run test:bun
npm run test:deno
```

## Test environment

Tests run in a real browser (Chromium, Firefox, or WebKit) managed by [Playwright](https://www.npmjs.com/package/playwright).
Each test file gets its own browser context (page + iframe, with isolated cookies and storage) and full DOM
and Web API access. For `.js`/`.mjs` files, an importmap is injected from the server. For `.html` files, the
file is loaded directly as the iframe source.

## Stopping in-flight tests (control channel)

`tape6-playwright` implements the provider side of tape-six's worker control channel. When the runner stops a
worker — fail-once (`O` flag), bail-out, or a per-worker deadline — it first posts a `tape6-terminate` message
into the test's iframe so the running test unwinds at its next assertion and runs its cleanup hooks. If the test
doesn't exit within a grace period, the driver force-closes its browser context — a real kill that in-page code
can't perform on a hung iframe.

Two environment variables tune this:

- `TAPE6_GRACE_TIMEOUT` — ms a worker gets to drain after a terminate before its context is force-closed (default: `5000`).
- `TAPE6_WORKER_TIMEOUT` — per-worker wall-clock deadline in ms; on expiry the worker is drained then force-killed (default: `0`, disabled).

The cooperative drain requires a `tape-six` that ships the hub control plane; the force-kill backstop works with any version.
