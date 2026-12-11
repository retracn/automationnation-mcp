# Installing automationnation-mcp (for AI assistants such as Cline)

1. The user needs an Apify API token: https://console.apify.com/settings/integrations (a free account works; tools bill per result to that account). Ask the user for it; never invent one.
2. Add this server to the MCP settings file (for Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "automationnation": {
      "command": "npx",
      "args": ["-y", "github:retracn/automationnation-mcp"],
      "env": { "APIFY_TOKEN": "<the user's Apify token>" }
    }
  }
}
```

3. Requirements: Node.js 18 or newer (`npx` must be on PATH). No other setup.
4. To load fewer tools, add `"--tools", "travel"` (or `trends`, `youtube`, `jobs`, `web`, `search`, `leads`) to `args`.
5. Check it works by calling `get_google_trends` with `{"q": "coffee,tea"}`; it returns interest over time.
