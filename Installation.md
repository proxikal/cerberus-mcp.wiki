# Installation

## Prerequisites

*   **OS:** macOS, Linux, or Windows (WSL2 recommended)
*   **Python:** 3.10 or higher
*   **Git:** Installed and available in PATH

## 1. Install via pip

Cerberus is currently installed directly from the source repository.

```bash
# Recommended: Install with pipx for isolation
pipx install git+https://github.com/proxikal/cerberus-mcp.git

# OR: Install in your local environment
pip install git+https://github.com/proxikal/cerberus-mcp.git
```

## 2. Configure Your Client

### Claude Desktop

Edit your configuration file:
*   **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
*   **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Add the Cerberus server:

```json
{
  "mcpServers": {
    "cerberus": {
      "command": "cerberus-mcp"
    }
  }
}
```

### Windsurf / Cursor

Refer to your editor's MCP documentation. Generally, you will point to the `cerberus-mcp` executable.

## 3. Install Agent Skills (Optional but Recommended)

To help your AI agent understand *how* to use Cerberus, we provide a "Skill" definition (system prompt).

```bash
# Create the skills directory
mkdir -p ~/.claude/skills/Cerberus

# Copy the skill files from the repo
# (Assuming you cloned the repo locally to ./cerberus-mcp)
cp -r ./cerberus-mcp/skill/* ~/.claude/skills/Cerberus/
```

## 4. Verification

Restart your AI client (Claude/Cursor). You should see a "Cerberus" icon or indicator that the server is connected.

Ask the agent:
> "Are you connected to Cerberus? Run a health check."