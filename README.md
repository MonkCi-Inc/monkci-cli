# Monk CI CLI

[![npm version](https://img.shields.io/npm/v/%40monkci%2Fcli.svg)](https://www.npmjs.com/package/@monkci/cli)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

Inspect GitHub Actions runs and jobs from your terminal with [Monk CI](https://monkci.com). Find a failed workflow, see which job failed, and check the runner and timing for that job. The CLI has read-only access to CI data.

> **Beta** — The Monk CI CLI is under active development. Commands, flags, and JSON output may change between releases. Please report issues in the [**GitHub repository**](https://github.com/MonkCi-Inc/monkci-cli/issues).

## Install

Install [`@monkci/cli`](https://www.npmjs.com/package/@monkci/cli) with npm. You'll need Node.js 22 or later and an unlocked OS credential store.

```sh
npm install -g @monkci/cli
monkci --version
```

## Sign in

```sh
monkci auth login
```

Compare the code in your browser with the one in your terminal before approving. If the browser doesn't open, follow the link printed in your terminal on the same computer.

```sh
monkci auth status
monkci orgs list
```

## Find a failed job

Replace `acme` with a slug from `monkci orgs list`. Saving a default applies to your CLI account on this computer and leaves your dashboard selection unchanged.

```sh
monkci orgs use acme
monkci runs list --status failure
```

Copy the **Run ID** from the list and use it in place of `123456`.

```sh
monkci runs view --run 123456
monkci jobs list --run 123456
```

Find the failed job and replace `789` with its **Job ID**.

```sh
monkci jobs view --run 123456 --job 789
```

By default, these commands show the latest attempt. To inspect a rerun, pass the same `--attempt` number to all three commands. Job IDs can change between attempts.

## Use the CLI in scripts

Pass `--org` to override the default for one command. Add `--json` for structured output.

```sh
monkci runs list --org acme --status failure --json
```

A successful request can return a failed workflow. Check the run's `conclusion` to determine whether the workflow passed.

## Useful commands

| Command | Purpose |
| --- | --- |
| `monkci orgs use --clear` | Clear the saved default organization. |
| `monkci config show` | Check your CLI settings and saved organization. |
| `monkci health` | Check whether the Monk CI API is reachable. |
| `monkci auth logout` | Revoke CLI access on this computer. |
| `monkci --help` | List commands, filters, and pagination options. |

## Report an issue

[Open an issue](https://github.com/MonkCi-Inc/monkci-cli/issues) with your OS, the output of `monkci --version`, and steps to reproduce the problem. Remove credentials, login codes, and private project details before posting.

## License

<details>
<summary>MIT License</summary>

Copyright (c) 2026 SYSTEM MONKCI PRIVATE LIMITED

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>
