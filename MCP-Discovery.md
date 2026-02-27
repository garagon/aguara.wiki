# MCP Discovery

Aguara can auto-detect MCP (Model Context Protocol) client configurations across **17 clients**. This lets you scan all your MCP server configs in one command without knowing where each client stores its configuration.

## Supported Clients

| Client | Config Location | Format |
|--------|----------------|--------|
| Claude Desktop | `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) | JSON |
| Cursor | `~/.cursor/mcp.json` | JSON |
| VS Code | `~/.vscode/mcp.json` | JSON |
| Cline | `~/.cline/mcp_settings.json` | JSON |
| Windsurf | `~/.windsurf/mcp.json` | JSON |
| OpenClaw | `~/.openclaw/openclaw.json` | JSON |
| OpenCode | `~/.opencode/mcp.json` | JSON |
| Zed | `~/.config/zed/mcp.json` | JSON |
| Amp | `~/.amp/mcp.json` | JSON |
| Gemini CLI | `~/.gemini/mcp.json` | JSON |
| Copilot CLI | `~/.copilot/mcp.json` | JSON |
| Amazon Q | `~/.amazon-q/mcp.json` | JSON |
| Claude Code | `~/.claude/mcp.json` | JSON |
| Roo Code | `~/.roo-code/mcp.json` | JSON |
| Kilo Code | `~/.kilo-code/mcp.json` | JSON |
| BoltAI | `~/.boltai/mcp.json` | JSON |
| JetBrains | `~/.config/jetbrains/mcp.json` | JSON |

## CLI Usage

### Discover (list only)

```bash
aguara discover
```

Output:

```
Discovered MCP Clients
──────────────────────
Claude Desktop (2 servers)
  - filesystem (/path/to/npx @modelcontextprotocol/server-filesystem)
  - github (npx @modelcontextprotocol/server-github)

Cursor (1 server)
  - aguara-mcp (aguara-mcp)
```

### Discover + Scan

```bash
aguara scan --auto
```

Discovers all configs, then scans each one for security issues (unpinned npx, hardcoded secrets, shell metacharacters, etc.).

### JSON output

```bash
aguara discover --format json
```

## Go Library

```go
import "github.com/garagon/aguara"

discovered, err := aguara.Discover()
if err != nil {
    log.Fatal(err)
}

for _, client := range discovered.Clients {
    fmt.Printf("%s: %d servers\n", client.Client, len(client.Servers))
    for _, server := range client.Servers {
        fmt.Printf("  - %s (%s)\n", server.Name, server.Command)
    }
}
```

## What Gets Scanned with `--auto`

When you run `aguara scan --auto`, each discovered MCP config is scanned for:

- **MCPCFG_001**: npx servers without version pinning
- **MCPCFG_002**: Shell metacharacters in arguments
- **MCPCFG_003**: Hardcoded secrets in environment blocks
- **MCPCFG_004**: Non-localhost remote server URLs
- **MCPCFG_005**: sudo in server commands
- **MCPCFG_006**: Inline code execution
- **MCPCFG_007**: Docker privileged mode or host mounts
- **MCPCFG_008**: Auto-confirm flags

Plus all other applicable rules if the config references skill files or directories.
