# CLI Reference

## Commands

### `aguara scan [path] [flags]`

Scan files or directories for security issues.

| Flag | Description | Default |
|------|-------------|---------|
| `--auto` | Auto-discover and scan all MCP client configs | `false` |
| `--severity <level>` | Minimum severity: `critical`, `high`, `medium`, `low`, `info` | `info` |
| `--format <fmt>` | Output format: `terminal`, `json`, `sarif`, `markdown` | `terminal` |
| `-o, --output <file>` | Output file path | stdout |
| `--workers <n>` | Number of worker goroutines | NumCPU |
| `--rules <dir>` | Additional rules directory | — |
| `--disable-rule <ids>` | Rule IDs to disable (comma-separated, repeatable) | — |
| `--no-color` | Disable colored output | `false` |
| `--no-update-check` | Skip automatic update check | `false` |
| `--fail-on <level>` | Exit code 1 if findings at or above this severity | — |
| `--ci` | CI mode: `--fail-on high --no-color` | `false` |
| `--changed` | Only scan git-changed files | `false` |
| `-v, --verbose` | Show rule descriptions for critical and high findings | `false` |

**Examples:**

```bash
# Scan with custom rules
aguara scan . --rules ./my-rules/

# Disable specific rules
aguara scan . --disable-rule CRED_004,EXTDL_004

# SARIF output for GitHub Code Scanning
aguara scan . --format sarif -o results.sarif --fail-on high

# Only scan files changed in current git branch
aguara scan . --changed --severity medium
```

### `aguara discover [flags]`

Discover MCP client configurations on the local machine. Supports 17 clients.

| Flag | Description | Default |
|------|-------------|---------|
| `--format <fmt>` | Output format: `terminal`, `json` | `terminal` |

**Supported clients:** Claude Desktop, Cursor, VS Code, Cline, Windsurf, OpenClaw, OpenCode, Zed, Amp, Gemini CLI, Copilot CLI, Amazon Q, Claude Code, Roo Code, Kilo Code, BoltAI, JetBrains.

### `aguara list-rules [flags]`

List all available detection rules.

| Flag | Description |
|------|-------------|
| `--category <name>` | Filter by category |
| `--format <fmt>` | Output: `terminal`, `json` |

### `aguara explain <RULE_ID>`

Show detailed information about a rule: description, severity, patterns, and example matches.

```bash
aguara explain MCP_001
```

### `aguara version`

Print version, Go version, platform, and rule count.

### `aguara init`

Generate a starter `.aguara.yml` configuration file in the current directory.

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Scan completed, no findings above threshold |
| `1` | Findings found at or above `--fail-on` severity |
| `2` | Error (invalid arguments, file not found, etc.) |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `AGUARA_NO_UPDATE_CHECK=1` | Disable automatic update check |
| `NO_COLOR=1` | Disable colored output (standard convention) |
