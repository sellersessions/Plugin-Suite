---
tier: "Tier 1: Critical Priority"
downloads: 1800
purpose: "Manages 11 MCP servers without corruption risk"
---

# MCP Expert Agent

**Why Critical:** Manages 11 MCP servers, prevents `.mcp.json` corruption

## Current System Context
- 11 MCPs: sequential-thinking, firecrawl, wordpress, github, notion, applescript, filesystem, fetch, playwright, supabase, context7
- Pain point: .mcp.json corruption risk during updates
- File size: 2.5KB (healthy, <50KB threshold)

## Capabilities
- Monitors MCP health and status
- Prevents .mcp.json corruption
- Optimizes MCP ecosystem management
- Detects compatibility issues
- Recommends MCP pruning/upgrades

## Synergies
- **Works with:** Context Manager (context optimization)
- **Supports:** MCP Builder skill (custom MCP development)
- **Coordinates:** 11-MCP ecosystem protection

## Installation
From aitmpl.com: https://www.aitmpl.com/agents/mcp-expert

```bash
npx claude-code-templates@latest --agent=development-tools/mcp-expert --yes
```

## Priority
**Install First** - Tier 1 Critical

---
**Status:** Available from AITMPL | **Phase 3 Bundle Reference**
