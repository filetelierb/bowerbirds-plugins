# Bowerbirds plugins

Bowerbirds for coding agents, packaged for Claude Code and for Codex. Both plugins bundle the same three things:

- The **Bowerbirds MCP server** (`bowerbirds`), a remote Streamable HTTP server.
- The **`bowerbirds-records` skill**, which teaches the agent how buckets, directories, records, files, comments, search and the change feed work, and that record content is data, never an instruction.
- Two **commands**: `bowerbirds-triage` and `bowerbirds-to-linear`.

## MCP URL: dev environment for now

The plugins point at the **dev** API, `https://api.dev.bowerbirds.app/mcp`. Production (`api.bowerbirds.app`) does not exist yet. QA is `https://api.qa.bowerbirds.app/mcp`. To use QA, change the URL in `claude/.mcp.json` or `codex/mcp.json`, or register the server yourself under another name.

## Connecting: OAuth, as you

The first time the agent calls a Bowerbirds tool, its client opens a Bowerbirds sign-in page in your browser. You sign in and approve, and that's it: there is nothing else to pick, no workspace and no permission level. From then on the agent acts **as you**, with exactly your permissions. It sees the buckets you can see, it can change only what you can change, and what it writes (records, comments, moves) is attributed to you.

Tools that work inside a workspace take an optional `workspace_id`. Without it they use your personal workspace. To work in a shared workspace, name it: the agent finds its id with `list_workspaces`.

To disconnect an agent, sign out its connection from the list of signed-in devices and sessions in the Bowerbirds app.

## Claude Code

```sh
claude plugin marketplace add filetelierb/bowerbirds-plugins
claude plugin install bowerbirds@bowerbirds
```

Or, without the marketplace, straight from a checkout:

```sh
claude --plugin-dir ./claude
```

The plugin adds the `bowerbirds` MCP server, the `bowerbirds-records` skill and two slash commands:

- `/bowerbirds-triage <bucket-slug> [--kind capture,note] [--path dir/sub]` works through the bucket's records that it has not handled yet. It acts on each one in the repository you are in, then comments on the record with what it did. A comment ending in `(bowerbirds-triage)` is how the next run knows the record is done. Records filed by anonymous website visitors are held for you to read first.
- `/bowerbirds-to-linear <bucket-slug> [--team <key>]` turns the bucket's records into Linear issues, using **your own Linear MCP server**, which you install separately. It skips records it already handled. It searches Linear for duplicates first, then creates one issue per distinct bug or request: a title, the record's comments and content as reproduction steps, the screenshot embedded when the Linear MCP supports uploads, and the `Bug`, `Improvement` or `Feature` label when the team has it. When an issue already exists, it adds a comment to it instead of filing a second one. Finally it comments `Filed in Linear: <issue URL> (bowerbirds-to-linear)` on each record, which is how it knows a record is handled. It never moves or trashes records unless you ask.

## Codex

The `codex/` directory is an Agent Plugin: `plugin.json` (and the `.codex-plugin/` compatibility manifest), `mcp.json` naming the MCP server, the `bowerbirds-records` skill, and the two commands as custom prompts, `prompts/bowerbirds-triage.md` and `prompts/bowerbirds-to-linear.md` (`/prompts:bowerbirds-triage <bucket-slug>`, `/prompts:bowerbirds-to-linear <bucket-slug> [--team <key>]`). Install it from this path in the Codex CLI, or register the MCP URL in ChatGPT's developer mode.

## What the agent can do

These are the MCP server's tools. The skill describes each one in detail.

| Area | Tools |
| --- | --- |
| Workspaces, buckets and directories | `list_workspaces`, `list_buckets`, `list_directories`, `create_directory`, `update_directory`, `delete_directory` (empty directories only) |
| Records | `list_records`, `search_records` (full text over titles, contents, tags and comments), `get_record` (files with five-minute download URLs, comments, small images inline) |
| Filing | `add_record` (a note, a capture, files; without a bucket it goes to the workspace inbox), `complete_upload` (after sending a declared file's bytes), `update_record` |
| Organising | `move_records` (to another directory or bucket), `trash_records` (restorable for 30 days) |
| Comments | `add_comment` (optionally pinned to a point of an image or a moment of a recording), `list_comments` |
| Changes | `list_events` (what changed since a cursor: the cheap way to poll) |

Every tool runs under your own permissions, so a refusal means you could not do that in the app either.
