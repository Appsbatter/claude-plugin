# Apps Batter for Claude Code

`/plugin install appsbatter` (from the plugin directory once listed), or locally: clone this repo and run `claude --plugin-dir .` in it.
The plugin adds the remote Apps Batter MCP server (OAuth sign-in on first use) and slash commands:
`/appsbatter:deploy`, `/appsbatter:status`, `/appsbatter:fix`, `/appsbatter:invite`, `/appsbatter:publish`, `/appsbatter:rollback`,
`/appsbatter:logs`.

Without OAuth: create an agent token in Account → Access → Agent tokens, then
`claude mcp add --transport http appsbatter https://mcp.appsbatter.com/mcp --header "Authorization: Bearer apsm_…"`.

MIT licence (see LICENSE).
