# my-plugin

Starter Claude Code plugin that bundles one example of each component: a skill, a slash command, a subagent, a hook and an MCP server.

## Components

| Component | Path | Purpose |
|---|---|---|
| Skill `hello` | `skills/hello/SKILL.md` | Confirms the plugin is loaded |
| Command `/my-plugin:hello [name]` | `commands/hello.md` | Greets the given name |
| Agent `helper` | `agents/helper.md` | Read-only search helper |
| Hook | `hooks/hooks.json` | Prints a message on `SessionStart` |
| MCP server `context7` | `.mcp.json` | Library documentation lookup, started with `npx` |

## Installation

```
/plugin install my-plugin --marketplace <owner>/<repo>
```

Replace `<owner>/<repo>` with the GitHub repository that holds the marketplace listing this plugin. Requires Claude Code 2.1.275 or later.

## Usage

Run Claude Code with the plugin loaded from this folder:

```
claude --plugin-dir .
```

Then try `/my-plugin:hello Sam` and check `/mcp` for the `context7` server.

## Requirements

Node.js with `npx` on the path, for the MCP server.

## License

MIT. See [LICENSE](LICENSE).
