# mcp-github

MCP (Model Context Protocol) server for GitHub. Manage your repos, PRs, and issues directly from Claude.

## Features

- List and search repositories
- Read and create issues
- Review pull requests
- Read file contents

## Installation

```bash
npm install
npm run build
```

## Configuration (Claude Desktop)

```json
{
  "mcpServers": {
    "github": {
      "command": "node",
      "args": ["/path/to/mcp-github/dist/index.js"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

## License

MIT
