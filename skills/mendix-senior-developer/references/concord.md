# Working inside Concord

Concord (also shown as "Concord2 Terminal") is a Studio Pro extension that runs Claude Code, Codex or
Copilot CLI in a pane beside the open app. The details below come from its public source at version
6.0.0 (May 2026). Later releases may differ, so trust the rules and tools installed in the project
over this page.

## Recognise it

Strongest sign: tools from the MCP server `concord-mcp`, such as `run_app` and `save_all`. Tool
prefixes differ per agent, so match server and tool name. Setup files:

| | Claude Code | Codex | Copilot CLI |
| --- | --- | --- | --- |
| MCP config | `.mcp.json` | `~/.codex/config.toml` | `.mcp.json` |
| Rules | `.claude/rules/concord-*.md` | `.codex/rules/concord-*.md` | `.github/rules/concord-*.md` |
| Skills | `.claude/skills/` | `.codex/skills/` | `.github/skills/` |
| Instructions | `CLAUDE.md` | `AGENTS.md` | `.github/copilot-instructions.md` |

Files show only that Concord was set up, not that it is running, and the Codex config is shared by all
projects. Call `get_app_status` and check the project path. If the tools do not answer, ask whether the
app is open in Studio Pro. Use `tooling.md` only once it is confirmed closed.

**Open the `concord-*.md` rules and the matching skill by path** if their text is not already in your
context; an `@path` line is not the rule itself. Where they mention `.claude/...`, use your own
agent's folder from the table.

## Who decides what

- **Concord's rules and `mendix-*` skills decide how to change the model**: tool order, payload shape,
  retries, saving. Read the matching one before the operation: `mendix-microflow-common`, `-syntax`,
  `-update`, `mendix-page-gen`, `mendix-view-entities`, `mendix-workflow-common`, `-update`.
- **This skill decides what to build and why**: design, root cause, security, performance, review.
- Team conventions are in the `project/` folder under your rules folder, and in the user's own text
  outside the `CONCORD MANAGED` block of the instructions file. Follow them first.

The app is open in Studio Pro, so **do not run `mendix`, `mx`, `mxbuild`, `mxcli` or npm against it**,
and do not register MCP servers by hand. Ignore those parts of `tooling.md`. Concord manages the
wiring. If its tools are missing, ask the user to check in Concord Settings that both MCP servers are on
and that **their agent is ticked** (Codex is off by default), and in Studio Pro 11.10+ that *Preferences >
AI > MCP Server* is on. Then save and restart the agent.

## Tool order

For Studio Pro 11.10 and later. On 10.x there is no Studio Pro MCP and Maia is not used: do all model work
with `concord-mcp` tools such as `read_domain_model`, `create_entity` and `check_model`.

1. **Studio Pro MCP** (server `mendix-studio-pro`): `ped_*` for reading and changing documents,
   `ped_get_schema`, `ped_check_errors`, `oql_*`, the knowledge base, and files under its registered roots.
2. **Concord MCP** (server `concord-mcp`) for what the first cannot do:
   - run and state: `run_app`, `stop_app`, `save_all`, `refresh_project`, `get_app_status`
   - safe renames and deletes: `rename_entity`, `rename_attribute`, `rename_document`, `delete_model_element`
   - microflow edits: `modify_microflow_activity`, `insert_before_activity`
   - security: `audit_security`, `read_entity_access_rules`, `read_microflow_security`
   - diagnosis: `check_model`, `check_project_errors`, `get_last_error`, `get_studio_pro_logs`,
     `analyze_project_patterns`
   - pages and navigation: `generate_overview_pages`, `manage_navigation`
3. **Maia** (`maia__*`, Windows only) for rich pages. On macOS, prepare the prompt, ask the user to
   paste it into Maia, wait for their reply, then check the result.
4. **Files** outside the model only. Never the `.mpr` or `mprcontents`.

Use only tools actually present in the session: names and availability change between versions.

## Fix a bug

1. Read the evidence: `get_last_error`, `get_studio_pro_logs`, `ped_check_errors`, `check_model`.
2. Read the documents involved. For role problems also read the access rules and microflow security.
3. State the cause (`debugging.md`), and the change you intend. Get agreement for deletes, renames,
   security changes or anything that affects stored data.
4. Make the smallest change with the matching Concord skill loaded.
5. `save_all`, then `refresh_project`. Read the document back, because a success message proves only that
   the call was accepted. Then check errors, and do not run the app while any remain.
6. If the app is already running, `run_app` does nothing and you would test the **old** version. Tell the
   user it needs a restart, `stop_app` once they agree, `run_app`, and poll `get_app_status`.
7. Repeat the failing case, or give the user exact steps and the role to use. Report what was and was
   not verified.

Do not commit to version control unless the user expects it.

## Without Concord's tools

If the session is in the Concord pane but the tools do not respond, quote the exact error and give
the change as a build spec, so the user can go on by hand.
