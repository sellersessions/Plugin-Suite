# AITMPL Bundle Plugin

Strategic collection of 10 priority agents from [aitmpl.com](https://www.aitmpl.com/) to enhance Claude Code with MCP management, context optimization, and advanced capabilities.

## Installation

**Prerequisites:**
- Claude Code 1.0.33 or later
- Existing 33+ agent ecosystem
- 11 MCPs operational (sequential-thinking, firecrawl, wordpress, github, notion, applescript, filesystem, fetch, playwright, supabase, context7)

### Quick Installation

After reviewing agent descriptions in `agents/` folder, install from aitmpl.com:

```bash
# View available agents in this bundle
ls -la plugins/aitmpl-bundle/agents/

# Each agent links to aitmpl.com installation command
# Install by tier (see "Installation Strategy" below)
```

---

## 10 Priority Agents Overview

### Tier 1: Critical Priority (Install First)
Essential for system stability and optimization. Install in any order.

| Agent | Downloads | Purpose | Project Benefit |
|-------|-----------|---------|-----------------|
| **MCP Expert** | 1.8K | Manage 11 MCPs without corruption | Protects core infrastructure |
| **Context Manager** | 2.9K | Optimize 712KB session logs | Enables long-session workflows |
| **Prompt Engineer** | 4.7K | Amplify all 33+ agents | Multiplicative quality improvement |

**Estimated install time:** 30 minutes
**Risk level:** Low (configuration only)
**Success criteria:** All 3 agents accessible, 11 MCPs still functional

---

### Tier 2: High Value Capabilities (Install Second)
Fill critical capability gaps. Install in order or in parallel.

| Agent | Downloads | Purpose | Project Benefit |
|-------|-----------|---------|-----------------|
| **Task Decomposition Expert** | 2.7K | Orchestrate multi-agent workflows | Complex project coordination |
| **Frontend Developer** | 9.4K | SQPR Analyzer UI development | Primary project enhancement |
| **Test Engineer** | 2.4K | Systematic testing strategy | Quality assurance |
| **AI Engineer** | 1.9K | RAG systems and LLM optimization | Agent capability enhancement |
| **Error Detective** | 2.1K | Production debugging and log analysis | System reliability |

**Estimated install time:** 1-2 hours
**Risk level:** Low-Medium (isolated capabilities)
**Success criteria:** All 5 agents functional, existing agents unaffected

---

### Tier 3: Project-Specific Value (Install Third)
Targeted enhancements for current projects. Optional based on active work.

| Agent | Downloads | Purpose | Project Benefit |
|-------|-----------|---------|-----------------|
| **Backend Architect** | 6.7K | Agent-11 Notion Integration backend | Specialized architecture support |
| **TypeScript Pro** | 2.7K | SQPR Analyzer TypeScript optimization | Code quality improvement |

**Estimated install time:** 30-45 minutes
**Risk level:** Low (project-specific)
**Success criteria:** Both agents functional, project systems unaffected

---

## Installation Strategy

### Phase-Based Approach

**Option 1: Conservative (Recommended)**
```
Session 1: Install Tier 1 (MCP Expert, Context Manager, Prompt Engineer)
  - Test thoroughly
  - Verify 11 MCPs still working
  - Run health checks

Session 2: Install Tier 2 (All 5 agents)
  - Test each agent individually
  - Verify quality improvements
  - Monitor system performance

Session 3: Install Tier 3 (Backend Architect, TypeScript Pro)
  - Test with active projects
  - Verify specialized functionality
```

**Option 2: Aggressive (If confident)**
```
Session 1: All 10 agents from all tiers
  - Pre-install all backups
  - Comprehensive post-install testing
  - Full health check
```

### Pre-Installation Checklist

- [ ] Backup .claude/ directory
- [ ] Backup .mcp.json file
- [ ] Document current system state
- [ ] Review agent descriptions in `agents/` folder
- [ ] Prepare test cases for each agent

### Installation Commands

**Tier 1 Installation:**
```bash
# Install from aitmpl.com (see agent reference files for links)
npx claude-code-templates@latest --agent=development-tools/mcp-expert --yes
npx claude-code-templates@latest --agent=development-tools/context-manager --yes
npx claude-code-templates@latest --agent=ai-specialists/prompt-engineer --yes
```

**Tier 2 Installation:**
```bash
npx claude-code-templates@latest --agent=development-tools/task-decomposition-expert --yes
npx claude-code-templates@latest --agent=development-team/frontend-developer --yes
npx claude-code-templates@latest --agent=development-tools/test-engineer --yes
npx claude-code-templates@latest --agent=data-ai/ai-engineer --yes
npx claude-code-templates@latest --agent=development-tools/error-detective --yes
```

**Tier 3 Installation:**
```bash
npx claude-code-templates@latest --agent=development-team/backend-architect --yes
npx claude-code-templates@latest --agent=programming-languages/typescript-pro --yes
```

---

## Agent Synergies

### Synergy Group 1: MCP Management & Optimization
```
MCP Expert → Manages 11 MCPs
  ↓
Context Manager → Optimizes session context
  ↓
Prompt Engineer → Amplifies all agent quality
  ↓
Result: Stable 13-14 MCP ecosystem with optimal performance
```

**Agents involved:** MCP Expert, Context Manager, Prompt Engineer
**Benefit:** Protects .mcp.json, enables long sessions, improves quality
**Tier:** Critical

---

### Synergy Group 2: Project Coordination
```
Task Decomposition Expert → Orchestrates multi-step projects
  ↓
All 33+ agents → Coordinated execution
  ↓
Error Detective → Handles failures systematically
  ↓
Result: Complex projects execute with clear task mapping
```

**Agents involved:** Task Decomposition Expert, Error Detective, Prompt Engineer
**Primary use:** SQPR Analyzer, CURV Tools, Agent-11 Notion Integration
**Benefit:** Coordinated multi-agent workflows
**Tier:** High Value

---

### Synergy Group 3: Code Quality Enforcement
```
Frontend Developer → UI/UX implementation
  ↓
Test Engineer → Systematic testing
  ↓
TypeScript Pro → Type-safe implementation
  ↓
Error Detective → Debugging support
  ↓
Result: Production-quality code with comprehensive testing
```

**Agents involved:** Frontend Developer, Test Engineer, TypeScript Pro, Error Detective
**Primary project:** SQPR Analyzer
**Benefit:** Automated quality gates across development
**Tier:** High Value + Project-Specific

---

### Synergy Group 4: Agent Development
```
AI Engineer → RAG systems and LLM optimization
  ↓
Prompt Engineer → Advanced prompt engineering
  ↓
Task Decomposition Expert → Complex agent orchestration
  ↓
Result: Enhanced agent development capabilities for all 33+ agents
```

**Agents involved:** AI Engineer, Prompt Engineer, Task Decomposition Expert
**Benefit:** Multiplicative improvement across entire agent system
**Tier:** Critical + High Value

---

## Testing After Installation

### Post-Installation Checklist (Per Tier)

**After Tier 1:**
- [ ] MCP Expert loads successfully
- [ ] Context Manager accessible
- [ ] Prompt Engineer responsive
- [ ] All 11 existing MCPs still functional
- [ ] .mcp.json unchanged (2.5KB)
- [ ] Session log operations normal

**After Tier 2:**
- [ ] All 5 new agents invoke correctly
- [ ] Task Decomposition Expert orchestrates sample workflow
- [ ] Frontend Developer recognizes React/CSS
- [ ] Test Engineer provides test strategy
- [ ] AI Engineer responds to LLM questions
- [ ] Error Detective analyzes sample logs
- [ ] No conflicts with existing 33 agents
- [ ] Performance acceptable

**After Tier 3:**
- [ ] Backend Architect provides API design guidance
- [ ] TypeScript Pro offers type improvements
- [ ] Agent-11 Notion Integration systems unaffected
- [ ] SQPR Analyzer recognizes TypeScript patterns

### System Health Check

```bash
# After each tier installation:

# 1. Verify .mcp.json size
ls -lh .mcp.json  # Should still be ~2.5KB (MCPs unchanged)

# 2. Verify agent count increase
ls .claude/agents/ | wc -l  # Should be 33 + tier count

# 3. Test command invocation
/agents  # List all agents, verify new ones appear

# 4. Monitor system responsiveness
# Run a simple agent task, measure response time

# 5. Check Claude Code startup time
# Should be <10 seconds with new agents
```

---

## Risk Management

### Key Risks and Mitigation

| Risk | Severity | Mitigation |
|------|----------|-----------|
| Agent conflicts with existing 33 agents | Medium | Phase-based installation, testing between tiers |
| MCP ecosystem disruption | High | MCP Expert agent specifically prevents this |
| Context bloat from 10 new agents | Medium | Context Manager agent addresses this |
| Performance degradation | Medium | Test system responsiveness after each tier |

### Rollback Procedures

**If Tier 1 causes issues:**
```bash
# Remove new agents
rm .claude/agents/mcp-expert.md
rm .claude/agents/context-manager.md
rm .claude/agents/prompt-engineer.md

# Verify 11 MCPs still functional
# Restart Claude Code
```

**If Tier 2/3 cause issues:**
```bash
# Remove problematic agent
rm .claude/agents/[agent-name].md

# Test system
# If still broken, remove entire tier
rm .claude/agents/*-developer.md
rm .claude/agents/*-engineer.md
rm .claude/agents/*-architect.md

# Restart and verify
```

**Emergency: Remove all new agents**
```bash
# Restore from backup if available
cp .claude.backup/agents/* .claude/agents/

# Or manually remove agent files installed during Phase 3
# Restart Claude Code
# Verify 33 original agents work
```

---

## Post-Installation Recommendations

### Week 1 After Installation
- Use Prompt Engineer to optimize existing 33 agents
- Let Context Manager analyze session logs
- MCP Expert monitors .mcp.json health

### Week 2 After Installation
- Task Decomposition Expert coordinates complex projects
- Frontend Developer starts SQPR Analyzer UI work
- Test Engineer creates testing strategy

### Week 3+ After Installation
- AI Engineer improves agent architectures
- Error Detective analyzes production logs
- Backend Architect guides Agent-11 Notion system

---

## Version

1.0.0 (initial release)

## Source

AITMPL Community: https://www.aitmpl.com/agents

## License

MIT

---

## Feedback

Found an issue with the AITMPL Bundle? Need clarification on agent installation?

1. Check agent reference files in `agents/` folder
2. Review [AITMPL documentation](https://docs.aitmpl.com/)
3. Test individual agents in isolation
4. Check rollback procedures if needed

---

## Related Plugins

- [Phase 1: Mindmap Suite](../mindmap-suite/README.md) - Mind mapping toolkit
- [Phase 2: Core Utilities](../core-utilities/README.md) - Foundation agents (Agent-1 through Agent-5)
- **Phase 3: AITMPL Bundle** (this plugin) - Advanced agent ecosystem

---

**Status:** Production Ready | **Tier:** Enterprise
**Last Updated:** 2025-12-24
**Installation Guide:** [AITMPL Components Analysis](https://github.com/yourusername/claude-code-plugins/blob/main/docs/AITMPL-COMPONENTS-ANALYSIS.md)
