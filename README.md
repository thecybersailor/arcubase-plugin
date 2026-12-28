# Arcubase plugin

The Arcubase plugin lets a coding agent build TypeScript backends with [Arcubase](https://www.arcubase.cn). It provides a skill that starts an Arcubase project and the Arcubase developer MCP server, which reads SDK documentation, inspects local data, and runs functions.

## Installation

When the plugin is available in the Grok Build marketplace, open Customize, search for Arcubase, and install it, or run `/add-plugin arcubase`.

To install it locally from this repository, clone it into the local plugins directory and restart Grok Build:

```sh
git clone https://github.com/thecybersailor/arcubase-plugin.git ~/.cursor/plugins/local/arcubase
```

Then open your project and ask the agent to build something with Arcubase.

## WorkBuddy

The repository is also a WorkBuddy plugin package. `.workbuddy-plugin/plugin.json` declares the same skill and the Arcubase developer MCP connector, and `ai.workbuddy/assets/icon.svg` is the plugin icon. `mcp.json` and `skills/arcubase/SKILL.md` are shared with the other agents.

To install it locally, clone it into the WorkBuddy local plugin marketplace and keep the directory name `arcubase-plugin`, because WorkBuddy requires the plugin name to match its directory:

```sh
git clone https://github.com/thecybersailor/arcubase-plugin.git ~/.workbuddy/plugins/marketplaces/workbuddy-plugins-local/arcubase-plugin
```

Then ask WorkBuddy to register the local plugin, or install it from the plugin market once it is published.

## Requirements

- Node.js 22.16 or later in the 22.x line, or Node.js 24 or later. `npx` must be available on `PATH`.
- Local development supports Apple Silicon Macs and Linux x64 systems with glibc.

## Services

The plugin starts the developer MCP server with `npx -y arcubase@latest mcp start`.

- The npm registry provides the `arcubase` package.
- The MCP server connects to the Arcubase deployment configured in your project, which is the local development server by default.
- `www.arcubase.cn` provides online SDK documentation and the local development server download.

Local development does not require an account. Deploying to Arcubase Cloud uses the Arcubase CLI and a developer account.

## License

[MIT](LICENSE)
