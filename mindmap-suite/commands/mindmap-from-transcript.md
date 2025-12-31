---
description: "Extract mind maps from YouTube videos, transcripts, or meeting notes"
---

# Mind Map from Transcript

Generate mind maps by extracting key concepts from content.

## Input Types

- **YouTube URLs** - Extracts via youtube-transcript MCP
- **Meeting transcripts** - Paste transcript text
- **Brainstorm notes** - Paste session notes
- **Document content** - Paste text to analyze

## Workflow

1. **Provide content** - YouTube URL or paste text
2. **Extract concepts** - I identify key ideas and hierarchy
3. **Preview** - Review extracted structure
4. **Generate** - Create in your chosen format

## Output Format Options

- **Markdown Hierarchy** - Clean H2/H3 structure with bullets
- **ASCII Box Drawing** - Terminal-native boxes with connectors
- **Mermaid Diagram** - Interactive nodes (render with Cmd+Shift+V)

## Usage

```
"Create mind map from this YouTube video: https://www.youtube.com/watch?v=..."
"Turn this meeting transcript into a mind map"
"Extract concepts from these brainstorm notes into a mind map"
```

## Output Location

Files save to: `.claude/mindmaps/[name]-[format].md`

Formats: `-hierarchy`, `-ascii-boxes`, `-mermaid`

---

**Related:** `/mindmap-suite:mindmap` (basic generator) | `/mindmap-suite:mindmap-build` (interactive with feedback)
