# Working inside Concord

Concord (also shown as "Concord2 Terminal") is a Studio Pro extension that runs Claude Code, Codex or
Copilot CLI in a pane beside the open app. The details below come from its public source at version
6.0.0 (May 2026). Later releases may differ, so trust the rules and tools installed in the project
over this page.

## Recognise it

Any of: tools named `mcp__concord-mcp__*`; a `concord-mcp` entry in `.mcp.json`; files named
`.claude/rules/concord-*.md`; a `BEGIN CONCORD MANAGED` block in `CLAUDE.md`.

## Who decides what

- **Concord's rules and `mendix-*` skills decide how to change the model**: tool order, payload shape,
  retries, saving. Read the matching one before the operation: `mendix-microflow-common`, `-syntax`,
  `-update`, `mendix-page-gen`, `mendix-view-entities`, `mendix-workflow-common`, `-update`.
- **This skill decides what to build and why**: design, root cause, security, performance, review.
- `.claude/rules/project/` and the user's own `CLAUDE.md` text hold team conventions. Follow them first.

The app is open in Studio Pro, so **do not run `mendix`, `mx`, `mxbuild`, `mxcli` or npm against it**,
and do not register MCP servers by hand. Ignore those parts of `tooling.md`. Concord manages the
wiring. If its tools are missing, tell the user to check *Concord Settings > Studio Pro MCP* and
*Concord MCP*, and *Preferences > AI > MCP Server* in Studio Pro.

## Tool order

1. **Studio Pro MCP** (`mcp__mendix-studio-pro__*`): `ped_*` for reading and changing documents,
   `ped_get_schema`, `ped_check_errors`, `oql_*`, the knowledge base, and files under its registered roots.
2. **Concord MCP** (`mcp__concord-mcp__*`) for what the first cannot do:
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
5. Read the document back: a success message proves only that the call was accepted.
6. Check errors, then `save_all`, `refresh_project`, `run_app`, and poll `get_app_status`.
7. Repeat the failing case, or give the user exact steps and the role to use. Report what was and was
   not verified.

Do not ask Concord to stop a running app, or commit to version control, unless the user expects it.

## Without Concord's tools

If the session is in the Concord pane but the tools do not respond, quote the exact error and give
the change as a build spec, so the user can go on by hand.
