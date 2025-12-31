# Core Utilities Plugin

Essential foundation agents for Claude Code projects - session management, documentation, and organization utilities.

## Installation

```bash
/plugin install https://github.com/yourusername/claude-code-plugins/tree/main/core-utilities
```

Or add to your marketplace configuration:

```json
{
  "name": "core-utilities",
  "url": "https://github.com/yourusername/claude-code-plugins",
  "version": "1.0.0"
}
```

## Five Core Agents

### 1. `/core-utilities:agent-1` - Master Log Updater
**Purpose:** Updates MASTER-SESSION-LOG-002.md (current active log)

**Capabilities:**
- Append-only session logging in reverse chronological order (newest first)
- Record session progress and key decisions
- Maintain UK timestamp format
- Insert new entries at TOP of SESSION LOG section

**Tools:** Read, Edit, Bash

**How to Use:**
- "update master log"
- "log this session"
- "record session"

**Critical Rule:** Must insert new entries at TOP of SESSION LOG section, above existing entries

**File Path:** `MASTER-SESSION-LOG-002.md`

---

### 2. `/core-utilities:agent-2` - Doc Formatter
**Purpose:** Professional .md formatting with enhanced visual styling

**Capabilities:**
- ASCII card boxes for key metrics
- Visual indicators (✓ ⚠️ 🔴 🟡 🟢 ★)
- Enhanced tables with status columns
- Mermaid diagrams (DIAGRAM_STYLE_GUIDE.md compliant)
- Section icons (📊 💰 📈 🛒)
- Professional layout with clear hierarchy

**Tools:** Read, Edit

**Scope:** Format enhancement and visual styling only - preserves content meaning

**How to Use:**
- "format document"
- "professional formatting"
- "enhance report"
- "apply visual styling"

**Style Guide Reference:** `REPORT-FORMATTING-STYLE-GUIDE.md`

---

### 3. `/core-utilities:agent-3` - Timestamp Manager
**Purpose:** UK timezone queries only

**Capabilities:**
- Provides current UK time in BST/GMT format
- Generates timestamps for session logging
- Ensures UK timezone consistency across all operations

**Tools:** Bash

**Scope:** Time query only - no other operations

**How to Use:**
- "what time is it"
- "uk time"
- "current time uk"
- "timestamp"

**Trigger Keywords:** time, timestamp, date, when, clock, uk, gmt

**Confidence Threshold:** 57.5% for auto-activation

---

### 4. `/core-utilities:agent-4` - Session Resume
**Purpose:** Context restoration between sessions

**Capabilities:**
- Reads previous session logs
- Analyzes context from MASTER-SESSION-LOG-001.md
- Restores conversation state
- Identifies where previous session ended
- Provides summary of prior work

**Tools:** Read, Grep

**Scope:** Read-only context analysis - no modifications

**How to Use:**
- "resume session"
- "continue session"
- "where were we"
- "what did we work on last"

**Trigger Keywords:** resume, continue, session, state, context, previous

---

### 5. `/core-utilities:agent-5` - File Organizer
**Purpose:** Directory structure optimization and project organization

**Capabilities:**
- Analyzes current project structure
- Recommends optimal folder organization
- Moves files to appropriate locations
- Creates logical directory hierarchies
- Maintains clean project structure

**Tools:** Read, Write, Bash, Glob

**Scope:** Filesystem structure only - no file content modification

**How to Use:**
- "organize files"
- "structure directories"
- "organize project"
- "clean up folders"

**Trigger Keywords:** organize, structure, directory, folder, file, clean

---

## Behavioral Inheritance

All agents inherit behavioral standards from CLAUDE.md:

| Standard | Rule |
|----------|------|
| **Timestamps** | Always UK timezone (Europe/London), auto-generated (never ask user) |
| **Session Logging** | Reverse chronological (newest first), insert at TOP of log |
| **Emoticon Usage** | Flat Notion-style only (☐☑), no colored emoji |
| **File Organization** | Project/Subfolder/filename hierarchy, NEVER loose in root |
| **Mermaid Diagrams** | Light mode for docs (#f0f0f0 fill, #000000 text), dark mode for reports |
| **Git Commits** | Brief description (50 char limit) with 2-3 bullet points, file list |

---

## File Organization

All core utilities save to `.claude/agents/` by default.

Session logs archive structure:
- **Active:** `MASTER-SESSION-LOG-002.md` (current, rotate at 150KB)
- **Archive:** `MASTER-SESSION-LOG-001.md` (Sep-Dec 2025)

---

## Dependencies

- Claude Code 1.0.33 or later
- Notion API MCP (for session context)
- Filesystem MCP (for file operations)

---

## Version

1.0.0 (initial release)

## Status

Production - All agents at Priority 1-5 (High)

## License

MIT

---

## Quick Start

After installation, invoke agents via slash commands:

```bash
/core-utilities:agent-1    # Update session log
/core-utilities:agent-2    # Format document
/core-utilities:agent-3    # Get UK time
/core-utilities:agent-4    # Resume session
/core-utilities:agent-5    # Organize files
```

---

## Feedback

Found a bug or have a feature request? Please open an issue or contribute a pull request.
