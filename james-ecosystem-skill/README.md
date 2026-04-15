# James Ecosystem Skill

[Agent skill](https://agentskills.io) for the [R.A.I.N. Lab](https://github.com/topherchris420/james_library) multi-agent research OS — query governed episodic memory, generate branching hypothesis trees, verify claims against a grounding truth layer, and execute hardware routines on connected peripherals. Works with Claude Code, Cursor, Copilot, and [30+ other agents](https://agentskills.io).

See [SKILL.md](SKILL.md) for full documentation.

## Install

Requires the R.A.I.N. Lab MCP server running locally. Start it with:

```bash
cd /path/to/james_library
python mcp_server.py
```

### User-level (all projects)

```bash
git clone https://github.com/topherchris420/james-ecosystem-skill ~/.claude/skills/james-ecosystem
```

Or for cross-client compatibility:

```bash
git clone https://github.com/topherchris420/james-ecosystem-skill ~/.agents/skills/james-ecosystem
```

### Project-level

```bash
git clone https://github.com/topherchris420/james-ecosystem-skill .claude/skills/james-ecosystem
```

## MCP Server Configuration

Add to your MCP client config (e.g. `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "rain-lab-research": {
      "command": "python",
      "args": ["mcp_server.py", "--library-path", "/path/to/james_library"],
      "cwd": "/path/to/james_library"
    }
  }
}
```

For hardware-enabled mode:

```json
{
  "mcpServers": {
    "rain-lab-research": {
      "command": "python",
      "args": [
        "mcp_server.py",
        "--library-path", "/path/to/james_library",
        "--enable-hardware-routines",
        "--daemon-url", "http://127.0.0.1:4200"
      ],
      "cwd": "/path/to/james_library"
    }
  }
}
```
