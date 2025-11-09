# Claude Code Repository Map

> **Generated:** 2025-11-09
> **Repository:** https://github.com/anthropics/claude-code.git
> **Purpose:** Comprehensive map of the claude-code repository structure, components, and architecture

---

## Table of Contents

1. [Overview](#overview)
2. [Repository Structure](#repository-structure)
3. [Core Directories](#core-directories)
4. [Technology Stack](#technology-stack)
5. [Configuration Files](#configuration-files)
6. [GitHub Workflows](#github-workflows)
7. [Development Environment](#development-environment)
8. [Architecture](#architecture)
9. [Quick Reference](#quick-reference)

---

## Overview

**Claude Code** is an official agentic coding tool from Anthropic, published as the npm package `@anthropic-ai/claude-code`. This repository contains essential configurations, examples, CI/CD workflows, and development environments for working with Claude Code, though the main source code is distributed as a compiled npm package.

### Key Details

- **Package:** `@anthropic-ai/claude-code`
- **Current Version:** 1.0.65
- **Runtime:** Node.js 18+
- **License:** Anthropic Proprietary (Commercial Terms of Service)
- **Repository Type:** Configuration, Examples, and Automation

---

## Repository Structure

```
claude-code/
├── .claude/                    # Custom slash commands and configurations
│   └── commands/
│       └── dedupe.md          # GitHub issue deduplication command
│
├── .devcontainer/             # Development container setup
│   ├── Dockerfile             # Container image definition
│   ├── devcontainer.json      # VS Code dev container config
│   └── init-firewall.sh       # Network security script
│
├── .github/                   # GitHub-specific configurations
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md      # Bug report template
│   └── workflows/             # CI/CD automation
│       ├── claude.yml                    # Main @claude mention handler
│       ├── claude-dedupe-issues.yml      # Auto deduplication
│       ├── claude-issue-triage.yml       # Auto labeling
│       └── lock-closed-issues.yml        # Stale issue locking
│
├── .vscode/                   # VS Code configuration
│   └── extensions.json        # Recommended extensions
│
├── examples/                  # Example implementations
│   └── hooks/
│       └── bash_command_validator_example.py
│
├── Script/                    # Automation scripts
│   └── run_devcontainer_claude_code.ps1
│
├── CHANGELOG.md              # Version history (65+ releases)
├── LICENSE.md                # Anthropic proprietary license
├── README.md                 # Project documentation
├── SECURITY.md               # Security policy
└── demo.gif                  # Demo animation (16 MB)
```

---

## Core Directories

### `.claude/` - Custom Configuration

**Purpose:** Store custom slash commands and Claude Code-specific configurations

**Location:** `/home/user/claude-code/.claude/`

#### Custom Commands

##### `/dedupe` - Issue Deduplication
**File:** `.claude/commands/dedupe.md`

Automated command for finding duplicate GitHub issues using a 5-step parallel agent process:

1. Searches for existing issues with similar keywords
2. Compares issue content and metadata
3. Identifies potential duplicates
4. Formats results with links to duplicates
5. Posts findings as issue comments

**Allowed Tools:**
- `Bash(gh issue view)` - View issue details
- `Bash(gh search)` - Search across issues
- `Bash(gh issue list)` - List issues with filters
- `Bash(gh api)` - Direct GitHub API access
- `Bash(gh issue comment)` - Post comments

---

### `.devcontainer/` - Development Environment

**Purpose:** Provides isolated, reproducible development environment for Claude Code

**Location:** `/home/user/claude-code/.devcontainer/`

#### Dockerfile

**Base Image:** `node:20`

**Installed Tools:**
- **Version Control:** git, gh (GitHub CLI)
- **Shells:** zsh with powerline10k theme
- **Text Editors:** vim, nano
- **Utilities:** fzf (fuzzy finder), jq (JSON processor), git-delta (v0.18.2)
- **Network Tools:** iptables, ipset, dig, ping, curl
- **Development:** @anthropic-ai/claude-code (global npm package)

**Build Arguments:**
- `CLAUDE_CODE_VERSION` - Package version (default: "latest")
- `GIT_DELTA_VERSION` - Delta diff tool version (default: "0.18.2")
- `ZSH_IN_DOCKER_VERSION` - Zsh setup version (default: "1.2.0")
- `TZ` - Timezone (default: "America/Los_Angeles")

#### devcontainer.json

**Container Name:** "Claude Code Sandbox"

**Key Features:**
- **Mounted Volumes:**
  - Persistent bash history
  - `.claude` configuration directory
- **VS Code Extensions:**
  - ESLint (dbaeumer.vscode-eslint)
  - Prettier (esbenp.prettier-vscode)
  - GitLens (eamodio.gitlens)
- **VS Code Settings:**
  - Auto-format on save
  - ESLint auto-fix
  - Zsh as default terminal
- **Node Configuration:** 4096MB max-old-space-size
- **Network Capabilities:** CAP_NET_ADMIN, CAP_NET_RAW

#### init-firewall.sh

**Purpose:** Network security lockdown script (132 lines)

**Functionality:**
1. Preserves Docker DNS resolution rules
2. Allows DNS (port 53) and SSH (port 22)
3. Fetches GitHub IP ranges from api.github.com/meta
4. Resolves and whitelists specific domains:
   - `registry.npmjs.org` (npm packages)
   - `api.anthropic.com` (Anthropic API)
   - `sentry.io` (error tracking)
   - `statsig.anthropic.com` and `statsig.com` (analytics)
5. Blocks all other outbound connections
6. Validates setup with connectivity tests

**Security Model:** Whitelist-based approach using iptables and ipset

---

### `.github/` - GitHub Integration

**Purpose:** CI/CD automation and issue management

**Location:** `/home/user/claude-code/.github/`

#### Workflows

##### 1. `claude.yml` - Main Claude Code Action

**Triggers:**
- Issue comments
- PR review comments
- PR reviews
- New issues

**Activation:** Comment/review/issue contains `@claude` mention

**Configuration:**
```yaml
Uses: anthropics/claude-code-action@beta
Permissions: contents:read, pull-requests:read, issues:read, id-token:write
Secrets: ANTHROPIC_API_KEY (required)
```

##### 2. `claude-dedupe-issues.yml` - Auto Deduplication

**Trigger:** New issues opened

**Configuration:**
```yaml
Uses: anthropics/claude-code-base-action@beta
Command: /dedupe
Timeout: 10 minutes
```

##### 3. `claude-issue-triage.yml` - Auto Labeling

**Trigger:** New issues opened

**Available MCP Tools:**
- `mcp__github__get_issue`
- `mcp__github__get_issue_comments`
- `mcp__github__update_issue`
- `mcp__github__search_issues`
- `mcp__github__list_issues`

**Behavior:** Analyzes issue content and applies relevant labels (no comments posted)

##### 4. `lock-closed-issues.yml` - Stale Management

**Schedule:** Daily at 8am Pacific (14:00 UTC)

**Configuration:**
```yaml
Uses: dessant/lock-threads@v5.0.1
Inactive Period: 7+ days
Action: Lock with explanation comment
```

---

### `examples/` - Example Implementations

**Purpose:** Reference implementations for extending Claude Code

**Location:** `/home/user/claude-code/examples/`

#### Hooks Example

**File:** `examples/hooks/bash_command_validator_example.py`

**Hook Type:** PreToolUse (validates before execution)

**Functionality:**
- Validates bash commands before execution
- Enforces best practices:
  - Replaces `grep` with `rg` (ripgrep)
  - Replaces `find -name` with `rg --files`
- Returns validation results with exit codes:
  - **0:** Command OK
  - **1:** Internal error (shown to user)
  - **2:** Validation failed (blocks execution, shown to Claude)

**Configuration Format:**
```json
{
  "hooks": {
    "PreToolUse": {
      "Bash": {
        "command": "python /path/to/bash_command_validator_example.py"
      }
    }
  }
}
```

---

### `Script/` - Automation Scripts

**Purpose:** Helper scripts for environment setup

**Location:** `/home/user/claude-code/Script/`

#### run_devcontainer_claude_code.ps1

**Platform:** Windows PowerShell

**Purpose:** Automated devcontainer setup and execution

**Parameters:**
- `-Backend` - Choose "docker" or "podman" (default: docker)

**Workflow:**
1. Checks prerequisites (docker/podman, devcontainer CLI)
2. For Podman: Initialize and start machine named "claudeVM"
3. Brings up devcontainer with `devcontainer up`
4. Finds container ID by workspace folder label
5. Executes `claude` command inside container
6. Starts interactive zsh shell

**Error Handling:** Exit codes with descriptive error messages

---

## Technology Stack

### Runtime & Languages

| Component | Technology | Version |
|-----------|-----------|---------|
| Runtime | Node.js | 20 (Docker) / 18+ (General) |
| Language | TypeScript/JavaScript | Compiled |
| CLI Package | @anthropic-ai/claude-code | 1.0.65 |
| Package Manager | npm | Latest |

### Development Tools

| Tool | Purpose | Version |
|------|---------|---------|
| git | Version control | Latest |
| gh | GitHub CLI | Latest |
| git-delta | Enhanced diffs | 0.18.2 |
| zsh | Shell environment | Latest |
| fzf | Fuzzy finder | Latest |
| jq | JSON processor | Latest |
| Prettier | Code formatter | Latest |
| ESLint | JavaScript linter | Latest |

### Container & Orchestration

| Tool | Purpose |
|------|---------|
| Docker | Primary container runtime |
| Podman | Alternative container runtime |
| devcontainer CLI | VS Code dev containers |

### APIs & Services

| Service | Purpose |
|---------|---------|
| Anthropic API | Primary Claude backend |
| AWS Bedrock | Alternative API (supported) |
| Google Vertex AI | Alternative API (supported) |
| GitHub API | Issue/PR management |
| npm Registry | Package distribution |
| Sentry.io | Error tracking |
| Statsig | Analytics & feature flags |

### Network & Security

| Component | Purpose |
|-----------|---------|
| iptables | Firewall rules |
| ipset | CIDR network filtering |
| DNS | Name resolution (port 53) |
| SSH | Secure shell (port 22) |

**Whitelisted Domains:**
- GitHub (api.github.com, github.com)
- npm (registry.npmjs.org)
- Anthropic (api.anthropic.com)
- Sentry (sentry.io)
- Statsig (statsig.anthropic.com, statsig.com)

---

## Configuration Files

### Documentation

| File | Size | Purpose |
|------|------|---------|
| `README.md` | 2.2 KB | Installation, usage, data collection policy |
| `CHANGELOG.md` | 18 KB | Version history (65+ releases) |
| `SECURITY.md` | 693 B | Vulnerability reporting via HackerOne |
| `LICENSE.md` | 150 B | Anthropic proprietary license |

### Git Configuration

**`.gitattributes`**
- Enforces LF line endings repository-wide
- Explicitly sets `.sh` files to LF

### VS Code Configuration

**`.vscode/extensions.json`**

Recommended extensions:
- `dbaeumer.vscode-eslint` - Linting
- `esbenp.prettier-vscode` - Formatting
- `ms-vscode-remote.remote-containers` - Dev containers
- `eamodio.gitlens` - Git history/blame

---

## GitHub Workflows

### Workflow Comparison

| Workflow | Trigger | Purpose | Timeout |
|----------|---------|---------|---------|
| `claude.yml` | `@claude` mentions | Interactive assistance | Default |
| `claude-dedupe-issues.yml` | New issues | Find duplicates | 10 min |
| `claude-issue-triage.yml` | New issues | Auto-labeling | 10 min |
| `lock-closed-issues.yml` | Daily schedule | Lock stale issues | N/A |

### Required Secrets

| Secret | Used By | Purpose |
|--------|---------|---------|
| `ANTHROPIC_API_KEY` | claude.yml, dedupe, triage | Authenticate with Anthropic API |

### Permissions Model

All workflows follow **least-privilege** access:
- Read-only access to contents, PRs, and issues
- Write access only where necessary (labeling, commenting)
- ID token for authentication

---

## Development Environment

### Local Development Setup

#### Prerequisites
- Docker or Podman
- VS Code with Remote-Containers extension
- devcontainer CLI (optional for automation)

#### Quick Start

**Option 1: VS Code (Recommended)**
1. Open repository in VS Code
2. Click "Reopen in Container" when prompted
3. Wait for container build and initialization
4. Run `claude` in integrated terminal

**Option 2: PowerShell Automation (Windows)**
```powershell
.\Script\run_devcontainer_claude_code.ps1 -Backend docker
```

**Option 3: Manual devcontainer CLI**
```bash
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . claude
```

### Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `NODE_OPTIONS` | `--max-old-space-size=4096` | Memory limit for Node.js |
| `CLAUDE_CONFIG_DIR` | `/home/node/.claude` | Config directory |
| `DEVCONTAINER` | `true` | Environment indicator |
| `SHELL` | `/bin/zsh` | Default shell |
| `EDITOR` | `nano` | Default text editor |

### Network Security

The devcontainer runs with **strict network isolation**:

**Allowed:**
- DNS queries (port 53)
- SSH connections (port 22)
- GitHub services (api.github.com, github.com)
- npm registry (registry.npmjs.org)
- Anthropic API (api.anthropic.com)
- Sentry error tracking (sentry.io)
- Statsig analytics (statsig.anthropic.com, statsig.com)

**Blocked:**
- All other outbound connections
- Direct internet access
- Unknown domains

---

## Architecture

### Three-Layer Architecture

```
┌─────────────────────────────────────────────────┐
│          CLI Layer (Published Package)          │
│  - User interaction & command parsing           │
│  - Tool execution (Bash, file ops, etc.)        │
│  - Published as @anthropic-ai/claude-code       │
└─────────────────────────────────────────────────┘
                       ↕
┌─────────────────────────────────────────────────┐
│     Configuration Layer (This Repository)       │
│  - Custom slash commands (.claude/commands/)    │
│  - Hooks configuration                          │
│  - DevContainer setup                           │
│  - GitHub workflows                             │
└─────────────────────────────────────────────────┘
                       ↕
┌─────────────────────────────────────────────────┐
│    Infrastructure Layer (Cloud Services)        │
│  - GitHub Actions automation                    │
│  - GitHub API (issues, PRs)                     │
│  - Anthropic API backend                        │
│  - npm registry distribution                    │
└─────────────────────────────────────────────────┘
```

### Data Flow in GitHub Workflows

```
GitHub Event (issue opened, @claude mentioned)
    ↓
GitHub Action triggered
    ↓
Claude Code CLI invoked with prompt/command
    ↓
Claude Code calls Anthropic API
    ↓
Claude processes with tools (Bash, GitHub API, etc.)
    ↓
Results written back to GitHub (comments, labels)
```

### Hook System Architecture

```
User Command
    ↓
Hook Triggered (PreToolUse, PostToolUse, etc.)
    ↓
External Script Executed (Python, Bash, etc.)
    ↓
Exit Code Determines Action:
    - 0: Continue execution
    - 1: Show error to user
    - 2: Block tool call, show to Claude
    ↓
Tool Execution (if allowed)
```

### Security Isolation

```
DevContainer
    ↓
Network Firewall (iptables + ipset)
    ↓
Whitelist Check
    ├─ Allowed Domain → Pass
    └─ Unknown Domain → Block
```

---

## Quick Reference

### Key Features

- **Custom Slash Commands** - Extend with project-specific commands
- **Hook System** - Validate and transform tool calls
- **Multi-Agent Support** - @-mention different agents
- **Model Customization** - Configure models per agent
- **IDE Integration** - Native VS Code support
- **Multi-API Support** - Anthropic, AWS Bedrock, Google Vertex AI
- **File Operations** - Read PDFs, Jupyter notebooks, images
- **Security** - Network isolation, firewall rules
- **Automation** - GitHub Actions for issue management

### Important Files

| File | Purpose | Location |
|------|---------|----------|
| `dedupe.md` | Issue deduplication command | `.claude/commands/` |
| `Dockerfile` | Container image | `.devcontainer/` |
| `devcontainer.json` | VS Code config | `.devcontainer/` |
| `init-firewall.sh` | Network security | `.devcontainer/` |
| `claude.yml` | Main workflow | `.github/workflows/` |
| `bash_command_validator_example.py` | Hook example | `examples/hooks/` |

### Common Commands

**Development:**
```bash
# Start Claude Code
claude

# Run in devcontainer
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . claude
```

**GitHub CLI (in workflows):**
```bash
# View issue
gh issue view <number>

# Search issues
gh search issues <query>

# List issues
gh issue list --label <label>

# Comment on issue
gh issue comment <number> --body "<text>"
```

**Git Operations:**
```bash
# Fetch GitHub IP ranges
curl -s https://api.github.com/meta | jq -r '.git[]'

# Check firewall rules
iptables -L -n -v
```

### External Resources

- **Documentation:** https://docs.anthropic.com/en/docs/claude-code/overview
- **Hooks Guide:** https://docs.anthropic.com/en/docs/claude-code/hooks
- **Security Reports:** https://hackerone.com/anthropic-vdp
- **Terms of Service:** https://www.anthropic.com/legal/commercial-terms
- **Privacy Policy:** https://www.anthropic.com/legal/privacy

### Data Collection & Privacy

**Data Retention:**
- Transcripts: 30 days
- Feedback: NOT used for model training
- Telemetry: OpenTelemetry (OTel) reporting to Statsig

**User Privacy:**
- Limited data collection
- Transparent retention policies
- No model training on user feedback

---

## Recent Changes

Based on the latest changelog (v1.0.65):

- **IDE Stability:** Improved stability for IDE integrations
- **Windows Support:** Enhanced shell environment handling
- **Model Customization:** Per-agent model configuration
- **Agent Updates:** Improved @-mention support
- **Hook Improvements:** Enhanced hook system reliability
- **SessionStart Hooks:** Initialize environments on startup
- **PDF Support:** Native PDF file reading
- **MCP Health Status:** Monitor MCP server health
- **AWS Bedrock:** Support for AWS Bedrock API keys

---

## Repository Metadata

- **Current Branch:** `claude/map-claude-code-repo-011CUwNikPwkXQcahtukix8K`
- **Latest Commit:** `5faa082` - "chore: Update CHANGELOG.md"
- **Repository Size:** ~32 MB (including .git and demo.gif)
- **Active Workflows:** 4 GitHub Actions workflows
- **Documentation Files:** 5 markdown files
- **Example Implementations:** 1 Python hook example

---

## Summary

The **claude-code repository** serves as the central hub for:

1. **Configuration & Customization** - Slash commands and hooks for extending Claude Code
2. **Development Environment** - Complete DevContainer with security isolation
3. **Automation** - Sophisticated GitHub workflows for issue management
4. **Documentation** - Comprehensive guides, changelogs, and examples
5. **Reference Implementation** - Best practices for using Claude Code in CI/CD

While the main Claude Code source is distributed as a compiled npm package, this repository demonstrates how to **integrate, extend, and automate** Claude Code in production environments.

---

**Last Updated:** 2025-11-09
**Map Version:** 1.0
**Generated By:** Claude Code Repository Mapping Agent
