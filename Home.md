# tape-six-playwright

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/tape-six-playwright.svg
[npm-url]: https://npmjs.org/package/tape-six-playwright
[node-ci-img]: https://github.com/uhop/tape-six-playwright/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/tape-six-playwright/actions/workflows/tests.yml

`tape-six-playwright` is a helper for [tape-six](https://www.npmjs.com/package/tape-six)
to run tests in a headless browser via Playwright. It works with Node, Deno, and Bun.

Each test file runs in its own browser context — a separate page and iframe with
isolated cookies and storage — in a headless engine, providing full browser
environment isolation. Chromium runs by default; Firefox and WebKit are available
via `--browser`. The runner requires `tape6-server` to serve test files.

See the [tape-six wiki](https://github.com/uhop/tape-six/wiki) for details on writing tests and configuration.

# How to use

1. Install `tape-six-playwright` in your project: `npm i -D tape-six-playwright`.
2. Write tests using [tape-six](https://www.npmjs.com/package/tape-six).
3. Configure your tests: [set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests).
4. Run tests: `npm test`.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/tape-six-playwright)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Ftape-six-playwright&type=wikis).

# Documentation

- [tape6-playwright](Utility-‐-tape6‐playwright) &mdash; the CLI reference: options, environment variables, browser-engine selection, server handshake. Read this to run or script the utility.
- [Release notes](Release-notes) &mdash; what changed in each version.

Writing tests, configuration, flags, and reporters are `tape-six` topics &mdash; see its wiki: [set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests), [Playwright environment](https://github.com/uhop/tape-six/wiki/Environment-%E2%80%90-Playwright).

# AI agents

If you are an AI coding agent, see [AGENTS.md](https://github.com/uhop/tape-six-playwright/blob/main/AGENTS.md) for project conventions, commands, and architecture.

LLM-friendly documentation:

- [llms.txt](https://github.com/uhop/tape-six-playwright/blob/main/llms.txt) &mdash; concise reference.
- [llms-full.txt](https://github.com/uhop/tape-six-playwright/blob/main/llms-full.txt) &mdash; full reference with architecture details.

# Formalities

The project is distributed under the 3-clause BSD license.
