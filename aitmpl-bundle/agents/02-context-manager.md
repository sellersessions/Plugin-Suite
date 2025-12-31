---
tier: "Tier 1: Critical Priority"
downloads: 2900
purpose: "Handles 712KB session logs and context optimization"
---

# Context Manager Agent

**Why Critical:** Optimizes 712KB session logs, improves context efficiency

## Current System Context
- Session log: MASTER-SESSION-LOG-002.md (31KB currently, monitored at 150KB threshold)
- Pain point: Context bloat in long sessions >100K tokens
- Archive: MASTER-SESSION-LOG-001.md (Sep-Dec 2025)

## Capabilities
- Analyzes session log structure
- Identifies redundant context
- Recommends session log rotation
- Optimizes context for long conversations
- Works with Agent-1 (Master Log Updater)

## Synergies
- **Works with:** Agent-1 Master Log Updater (session management)
- **Enhances:** MCP Expert (ecosystem management)
- **Settings synergy:** Context Monitor, Performance Optimization settings

## Installation
From aitmpl.com: https://www.aitmpl.com/agents/context-manager

```bash
npx claude-code-templates@latest --agent=development-tools/context-manager --yes
```

## Priority
**Install First** - Tier 1 Critical

---
**Status:** Available from AITMPL | **Phase 3 Bundle Reference**
