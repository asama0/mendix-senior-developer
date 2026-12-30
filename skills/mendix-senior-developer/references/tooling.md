# Working on a real app with tools

If the app is open in Concord, stop here and use `concord.md`: running CLI tools against an app that
Studio Pro has open can damage it.

## Which tool

| Tool | Use it when |
| --- | --- |
| **Studio Pro MCP Server** (11.10+) | The app is open in Studio Pro. Enable in *Preferences > AI > MCP Server*, connect to `http://localhost:<port>/mcp`. From 11.18 an agent started in *View > Terminal* is connected automatically. Changes appear live. |
| **Mendix CLI** (`mendix`, public beta) | No Studio Pro, Linux, or CI. Opens apps from Mendix 9.0. |
| **`mx`** | Scripts that have a Studio Pro or MxBuild installation. |

MxCLI (with MDL) is the unsupported open-source predecessor of Mendix CLI. Prefer Mendix CLI unless
the project already uses it.

First see what is there: Mendix MCP tools in the session, then `mendix --version`. If neither exists,
offer to set it up; do not install software without the user's agreement. Connecting an agent:

```bash
mendix agents setup
```

Restart the agent afterwards. The server offers `read` (tries a script on a temporary copy) and
`apply` (runs one as a transaction), and brings its own skills. Load those for the script syntax
instead of guessing it.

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

If the CLI has no engine for the app's version, the first save **upgrades the app**. Compare
`mendix --version` with `mendix legacy show-version App.mpr` before saving.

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

Building and running need a JDK that matches the app: `mendix legacy show-java-version App.mpr`.

## Pipeline

Check, build, start against a test database, run testflows or unit tests and a browser smoke test per
role, then deploy the **same package** to acceptance and production with settings per environment.

## Team conventions

Look for `AGENTS.md` in the app folder, `skillssource/AGENTS.md`, and
`skillssource/_modules/<module>/AGENTS.md`. Open them yourself, since your agent may not load them.
Follow them over the defaults in this skill. If the user keeps repeating conventions, suggest adding one.
