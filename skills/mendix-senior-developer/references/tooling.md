# Working on a real app with tools

If the app is open in Concord, stop here and use `concord.md`: running CLI tools against an app that
Studio Pro has open can damage it.

## Which tool

| Tool | Use it when |
| --- | --- |
| **Studio Pro MCP Server** (11.10+) | The app is open in Studio Pro. Enable in *Preferences > AI > MCP Server*. Changes appear live. |
| **Mendix CLI** (`mendix`, public beta) | No Studio Pro, Linux, or CI. Opens apps from Mendix 9.0. |
| **`mx`** | Scripts that have a Studio Pro or MxBuild installation. |

If both servers are connected, the open app decides: **open in Studio Pro, use only the Studio Pro
server; closed, use only Mendix CLI.** This also covers `mendix app run` and `build`.

MxCLI (with MDL) is the unsupported open-source predecessor of Mendix CLI. Prefer Mendix CLI unless
the project already uses it.

First see what is there: Mendix MCP tools in the session, then `mendix --version`. If neither exists,
offer to set it up; do not install software without the user's agreement.

## In the Studio Pro terminal

*View > Terminal*, 11.17 beta, 11.18 release. An agent started there is connected to the open app
automatically, as long as the MCP Server is enabled.

- **No Mendix tools?** Ask the user to enable the MCP Server, then start the agent again from that pane.
- **Protected mode** is the default: the agent runs with the strictest sandbox and approvals it
  supports, so commands and file writes may be refused. That is expected. Do the work through the MCP
  tools. For anything else, ask for approval or give the user the command or Studio Pro step.
- To run the app, use a run tool if the server offers one. Otherwise ask the user to click *Run Locally*.
- An agent outside this pane connects to `http://localhost:<port>/mcp`, with the port from the same
  preferences page.

## With Mendix CLI

| Purpose | Command |
| --- | --- |
| Connect agents, then restart them | `mendix agents setup` (or `--agents claude,codex`) |
| Server missing or not answering | `mendix agents doctor`, which names the fix |
| What is registered | `mendix agents list` |
| Versions it can save and open | `mendix --version` |
| Find guidance on a task | `mendix skills search <words>`, then `mendix skills show <name>` |
| Server that refuses every change, for audits | `mendix mcp serve App.mpr --read-only` |

The server has two tools: `read` tries a script on a temporary copy, and `apply` runs one as a
transaction in memory. Scripts are Scheme. **Load the CLI's own skills for the syntax instead of guessing
it**: they are served by the server, and `agents setup` installs one named `mendix`. That skill covers
how to operate the CLI; this one covers what to build and what to check.

## Safe sequence for the Studio Pro MCP Server

The app must be open, and **every change appears in it at once: there is no trial copy**. Confirm
version control is clean, describe the change and get agreement before the first write, make one
small change at a time, and check the Errors pane after each. Do not use Mendix CLI on the app
meanwhile.

## Safe sequence for Mendix CLI

1. Confirm version control is clean, or work on a copy.
2. Make sure the app is not being edited in Studio Pro at the same time.
3. Record the current errors as a baseline: `mendix app check App.mpr -w -d`
4. Explore existing conventions, then try the change and check it.
5. Show the user the change and the check results. **Save only once they agree.** In an MCP
   session nothing is written before the save.
6. Recheck against the baseline, run the app, and ask the user to open it in Studio Pro. The CLI does
   not check everything Studio Pro does, and a clean check says nothing about behaviour.

**These commands write immediately, without asking:** `app convert` (without `--dry-run`),
`legacy module-import`, and `legacy merge`, which overwrites `mine`. Get agreement first.

If the CLI has no engine for the app's version, the first save **upgrades the app** and older Studio Pro
versions can no longer open it. Compare `mendix --version` with `mendix legacy show-version App.mpr`
before saving.

## Commands

| Purpose | Command |
| --- | --- |
| Check, with SARIF for CI | `mendix app check App.mpr -w --sarif findings.sarif` |
| Performance / all best practices | `mendix app check App.mpr -p` / `-b` |
| Selected rules (11.18+) | `mendix app check App.mpr -c MXP001,MXS004` |
| Fail a pipeline on warnings | `mendix app check App.mpr -w --fail-on warning` |
| Upgrade preview, then upgrade | `mendix app convert -p App.mpr --target-version <v> --dry-run`, then without `--dry-run` |
| Build tools | `mendix toolchain download <version>` (Linux, Windows) |
| Build / run locally | `mendix app build App.mpr -o app.zip` / `mendix app run App.mpr` |
| Run testflows (11.18+) | `mendix app test App.mpr` |
| Add a module | `mendix legacy module-import Module.mpk App.mpr --import-mode add` |
| Compare / merge | `mendix legacy diff base.mpr mine.mpr out.json` / `mendix legacy merge base mine theirs` |
| Model as JSON | `mendix legacy dump-mpr` (see `--help`) |

**Do not update or replace a module with `module-import`** if it has persistable entities: the 11.18
release notes list data loss as a known issue for `mx`. Use the Marketplace update in Studio Pro and
test on a copy of the database. (`update` also needs `--original-mpk <installed version>`.)

`mendix legacy <command>` matches `mx <command>`, including exit codes. For `check` these add up:
1 errors, 2 warnings, 4 deprecations, 8 best practices. Run `--help` before using an option not
listed here, because the CLI is in beta.

`app build` and `app run` use the **saved** app, so save first. `app run` keeps its built-in database in
`.mendix-cache/cli/run`, apart from the Studio Pro one, so expect different data. On macOS there is no
toolchain download: install Studio Pro and run `mendix toolchain find`.

Building and running need a JDK that matches the app: `mendix legacy show-java-version App.mpr`.

## Pipeline

Check, build, start against a test database, run testflows or unit tests and a browser smoke test per
role, then deploy the **same package** to acceptance and production with settings per environment.

## Team conventions

Look for `AGENTS.md` in the app folder, `skillssource/AGENTS.md`, and
`skillssource/_modules/<module>/AGENTS.md`. Open them yourself, since your agent may not load them.
Follow them over the defaults in this skill. If the user keeps repeating conventions, suggest adding one.
