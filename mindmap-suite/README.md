# Mindmap Suite Plugin

Complete mind mapping toolkit for Claude Code - generate hierarchical mind maps in multiple formats.

## Installation

```bash
/plugin install https://github.com/yourusername/claude-code-plugins/tree/main/mindmap-suite
```

Or add to your marketplace configuration:

```json
{
  "name": "mindmap-suite",
  "url": "https://github.com/yourusername/claude-code-plugins",
  "version": "1.0.0"
}
```

## Three Commands

### 1. `/mindmap-suite:mindmap` - Basic Generator
Quick mind maps from topics with ASCII preview

```
"Create a mind map for project planning"
"Mind map for Q1 roadmap with phases"
```

**Output:** Markdown hierarchy (`.claude/mindmaps/[name]-hierarchy.md`)

---

### 2. `/mindmap-suite:mindmap-build` - Interactive Builder
Iterative mind mapping with feedback and format selection

```
"Build a mind map for automation - I want to iterate"
"Interactive map for Q2 planning with refinements"
```

**Output:** Choose from Markdown, ASCII Boxes, or Mermaid
- `.claude/mindmaps/[name]-hierarchy.md`
- `.claude/mindmaps/[name]-ascii-boxes.md`
- `.claude/mindmaps/[name]-mermaid.md`

---

### 3. `/mindmap-suite:mindmap-from-transcript` - Content Extraction
Extract mind maps from YouTube videos, transcripts, or notes

```
"Create mind map from this YouTube video: [URL]"
"Turn this meeting transcript into a mind map"
"Extract concepts from these brainstorm notes"
```

**Input Types:**
- YouTube URLs (via youtube-transcript MCP)
- Meeting transcripts (paste text)
- Brainstorm notes
- Document content

**Output:** All three formats available

---

## Output Formats

| Format | Best For | Render With |
|--------|----------|-------------|
| **Markdown** | Editing, version control | Direct markdown |
| **ASCII Boxes** | Terminal viewing, quick reference | Text editor |
| **Mermaid** | Visual presentations | VS Code `Cmd+Shift+V` |

---

## File Organization

All mind maps save to: `.claude/mindmaps/[name]-[format].md`

Example outputs:
- `project-planning-hierarchy.md`
- `automation-framework-ascii-boxes.md`
- `q2-roadmap-mermaid.md`

---

## Dependencies

- Claude Code 1.0.33 or later
- youtube-transcript MCP (for transcript extraction)
- mindmapping skill (included)

## Version

1.0.0 (initial release)

## License

MIT

---

## Feedback

Found a bug or have a feature request? Please open an issue or contribute a pull request.
