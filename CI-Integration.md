# CI Integration

Aguara is designed to run in CI pipelines. Use `--ci` for sensible defaults or fine-tune with individual flags.

## GitHub Actions

### Basic scan

```yaml
name: Security Scan
on: [push, pull_request]

jobs:
  aguara:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Aguara
        run: curl -fsSL https://raw.githubusercontent.com/garagon/aguara/main/install.sh | bash

      - name: Scan for security issues
        run: aguara scan .claude/skills/ --ci
```

### SARIF upload (GitHub Code Scanning)

```yaml
name: Security Scan (SARIF)
on: [push, pull_request]

jobs:
  aguara:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Aguara
        run: curl -fsSL https://raw.githubusercontent.com/garagon/aguara/main/install.sh | bash

      - name: Scan
        run: aguara scan . --format sarif -o results.sarif --fail-on high
        continue-on-error: true

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: results.sarif
```

### Incremental scan (only changed files)

```yaml
      - name: Scan changed files
        run: aguara scan . --changed --ci
```

## GitLab CI

```yaml
security-scan:
  image: golang:1.25
  script:
    - curl -fsSL https://raw.githubusercontent.com/garagon/aguara/main/install.sh | bash
    - aguara scan .claude/skills/ --format sarif -o gl-sast-report.sarif --fail-on high
  artifacts:
    reports:
      sast: gl-sast-report.sarif
  allow_failure: false
```

## Other CI Systems

### Jenkins

```groovy
stage('Security Scan') {
    steps {
        sh 'curl -fsSL https://raw.githubusercontent.com/garagon/aguara/main/install.sh | bash'
        sh 'aguara scan .claude/skills/ --ci'
    }
}
```

### CircleCI

```yaml
- run:
    name: Install Aguara
    command: curl -fsSL https://raw.githubusercontent.com/garagon/aguara/main/install.sh | bash
- run:
    name: Security Scan
    command: aguara scan .claude/skills/ --ci
```

### Azure Pipelines

```yaml
- script: |
    curl -fsSL https://raw.githubusercontent.com/garagon/aguara/main/install.sh | bash
    aguara scan .claude/skills/ --ci
  displayName: 'Aguara Security Scan'
```

## CI Mode Details

`--ci` is shorthand for:
- `--fail-on high` — exit code 1 on high or critical findings
- `--no-color` — plain text output (no ANSI codes)

For more control, use the individual flags:

```bash
# Fail on medium and above
aguara scan . --fail-on medium --no-color

# JSON output for parsing
aguara scan . --format json --fail-on high --no-color
```

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | No findings above threshold |
| `1` | Findings at or above `--fail-on` severity |
| `2` | Runtime error |

## PR Comment with Markdown Output

```yaml
      - name: Scan
        run: aguara scan . --format markdown -o scan-report.md --fail-on high || true

      - name: Comment on PR
        uses: marocchino/sticky-pull-request-comment@v2
        with:
          path: scan-report.md
```
