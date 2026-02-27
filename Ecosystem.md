# Ecosystem

Aguara is the detection engine at the center of a security ecosystem for AI agents.

## Components

```
                    ┌─────────────────────┐
                    │   Aguara Watch      │
                    │  28K+ skills/day    │
                    │  5 registries       │
                    └────────┬────────────┘
                             │ uses
                    ┌────────▼────────────┐
  CLI users ──────► │   Aguara CLI        │ ◄────── CI pipelines
                    │  148+ rules         │
                    │  Static analysis    │
                    └────────┬────────────┘
                             │ Go library
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼──────┐ ┌────▼─────┐ ┌──────▼──────┐
     │  Aguara MCP   │ │  Oktsec  │ │  Your Tool  │
     │  MCP server   │ │  Proxy   │ │  (Go API)   │
     │  for agents   │ │  Agent   │ │             │
     └───────────────┘ │  comms   │ └─────────────┘
                       └──────────┘
```

## Aguara CLI

**Repository:** [garagon/aguara](https://github.com/garagon/aguara)

The core scanner. Single Go binary, offline, deterministic.

- 148+ built-in rules across 13 categories
- 5 analysis engines: pattern, NLP, toxic-flow, rug-pull, code block awareness
- 17 MCP client auto-discovery
- Output: terminal, JSON, SARIF, Markdown
- CI-ready with `--fail-on` and `--changed`

See: [CLI Reference](CLI-Reference), [Detection Rules](Detection-Rules)

## Aguara MCP

**Repository:** [garagon/aguara-mcp](https://github.com/garagon/aguara-mcp)

An MCP server that gives AI agents the ability to scan content before acting on it. Imports Aguara as a Go library — one `go install`, no external binary.

### Install

```bash
go install github.com/garagon/aguara-mcp@latest
claude mcp add aguara -- aguara-mcp
```

### Tools provided

| Tool | Description |
|------|-------------|
| `scan_content` | Scan inline text for security threats |
| `check_mcp_config` | Scan an MCP config file for misconfigurations |
| `list_rules` | List available detection rules |
| `explain_rule` | Get details about a specific rule |

The agent gets millisecond security scanning with no network calls. It checks first, then decides whether to proceed.

## Aguara Watch

**URL:** [watch.aguarascan.com](https://watch.aguarascan.com/)
**Repository:** [garagon/aguara-observatory](https://github.com/garagon/aguara-observatory)

A public observatory that continuously scans **28,000+ AI agent skills** across 5 registries:

| Registry | Skills | Description |
|----------|--------|-------------|
| skills.sh | ~15K | Claude Code skills marketplace |
| ClawhHub | ~5K | Community skill hub |
| MCP Registry | ~4K | Official MCP server registry |
| mcp.so | ~3K | MCP server directory |
| LobeHub | ~1K | LobeChat plugin registry |

### How it works

1. **Daily crawl** — Python crawlers fetch new/updated skills from each registry
2. **Scan** — Aguara binary scans all collected content
3. **Aggregate** — Results stored in Turso (SQLite cloud) with dedup and trending
4. **Publish** — Astro dashboard deployed to GitHub Pages

### Key metrics tracked

- Detection rate by category
- New threats per day
- Top triggered rules
- Registry comparison

## Oktsec

**Repository:** [oktsec/oktsec](https://github.com/oktsec/oktsec)

Security proxy for AI agent-to-agent communication. Uses Aguara as an **in-process library** (not subprocess) for content scanning.

### What it does

- **Identity**: Ed25519 keypairs for agent authentication
- **Policy**: YAML-based ACL (who can message whom)
- **Scanning**: Every message scanned by Aguara in real-time
- **Quarantine**: Suspicious messages held for human review
- **Audit**: Full audit trail in SQLite with dashboard

### Pipeline

```
Agent A → Oktsec Proxy → Verify Signature → ACL Check → Aguara Scan → Deliver/Block → Audit Log
```

### Integration

Oktsec imports `aguara.ScanContent()` directly — no subprocess overhead, millisecond latency. Critical findings block messages, high findings quarantine for review.

## Building on Aguara

You can embed Aguara in your own Go tools using the [Go Library API](Go-Library-API):

```go
import "github.com/garagon/aguara"

result, err := aguara.ScanContent(ctx, userInput, "message.md",
    aguara.WithMinSeverity(aguara.SeverityHigh),
)
if len(result.Findings) > 0 {
    // Block or flag the content
}
```
