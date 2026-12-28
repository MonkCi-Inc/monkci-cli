# Monk CI CLI and MCP Server

[![CLI version](https://img.shields.io/npm/v/%40monkci%2Fcli.svg?label=CLI)](https://www.npmjs.com/package/@monkci/cli)
[![MCP server version](https://img.shields.io/npm/v/%40monkci%2Fmcp-server.svg?label=MCP%20server)](https://www.npmjs.com/package/@monkci/mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

Inspect GitHub Actions runs and jobs in [Monk CI](https://monkci.com) from your [terminal](#install) or your [coding assistant](#mcp-server). Both tools provide read-only access to CI data and share one CLI login.

> **Beta** — The CLI and MCP server are under active development. Commands, tools and response formats may change between releases. Please report issues in the [**GitHub repository**](https://github.com/MonkCi-Inc/monkci-cli/issues).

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
| `monkci auth logout` | Revoke access for the CLI and MCP server on this computer. |
| `monkci --help` | List commands, filters, and pagination options. |

## MCP server

The optional [`@monkci/mcp-server`](https://www.npmjs.com/package/@monkci/mcp-server) package connects your coding assistant to Monk CI over the Model Context Protocol (MCP). It runs locally over standard input and output (stdio).

[Install the CLI](#install) and [sign in](#sign-in) first. If you're already signed in, install just the server.

```sh
npm install -g @monkci/mcp-server
monkci-mcp --version
```

### Connect your assistant

In Codex CLI, register the server once.

```sh
codex mcp add monkci -- monkci-mcp
codex mcp list
```

For Claude Code, Cursor, VS Code and troubleshooting, see the [setup guide](https://monkci.com/docs/mcp). The client starts `monkci-mcp` as the same OS user who signed in. Keep credentials out of client configuration and prompts. Only connect clients you trust with your CI metadata.

Ask your assistant to call `get_auth_status` and compare the account with `monkci auth status`. Then try “In the acme organization, show the latest failed workflow and list its failed jobs.” Replace `acme` with a slug from `monkci orgs list`.

### Tools

| Tool | What it returns |
| --- | --- |
| `get_platform_health` | Public API availability. |
| `get_auth_status` | Signed-in account, active organization and API origin. |
| `list_organizations` | Organization slugs, roles and billing-only access. |
| `list_runs` | A page of workflow runs, optionally filtered by status. |
| `get_run` | Workflow details, duration and job count. |
| `list_jobs` | Up to 50 jobs for a run attempt per page. |
| `get_job` | Job result, runner, label and timing. |

Run and job tools require an explicit `org` slug. Pass GitHub `run` and `job` IDs as decimal strings. Omit `attempt` for the latest attempt or supply a known attempt number. The server cannot retrieve raw logs, change workflows or rerun jobs.

Use `monkci auth login` to renew an expired session. Run `monkci auth logout` to revoke the shared credential for both the CLI and MCP server.

## Report an issue

[Open an issue](https://github.com/MonkCi-Inc/monkci-cli/issues) with your OS, the output of `monkci --version`, and steps to reproduce the problem. For MCP issues, include your client name and the output of `monkci-mcp --version`. Remove credentials, login codes, and private project details before posting.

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
