# Team Standards

[REPLACE: Brief description of what this module provides]

## Installation

```bash
# Add to lola registry
lola mod add /path/to/team-standards

# Install to a project
lola install team-standards
```

## Components

### Skills

[REPLACE: List and describe each skill in module/skills/]

### Commands

[REPLACE: List and describe each command in module/commands/]

### Agents

[REPLACE: List and describe each agent in module/agents/]

### MCP Servers

[REPLACE: List and describe each MCP server in module/mcps.json]

## Development

This module follows the lola module structure:

```
team-standards/
├── README.md           # This file (repo documentation)
└── module/             # Lola-importable content (or lola-module/)
    ├── skills/         # Skill folders with SKILL.md
    ├── commands/       # Slash command .md files
    ├── agents/         # Subagent .md files
    ├── mcps.json       # MCP server configuration
    └── AGENTS.md       # Module-level instructions
```

Edit files in `module/` (or `lola-module/`) to customize the content that gets installed to AI assistants.

## License

[REPLACE: Your license here]
