---
description: "Interactive mind map builder with feedback and multiple output formats"
---

# Mind Map Builder - Interactive

Build mind maps with feedback cycles and choose your output format.

## Workflow

1. **Request** - Describe topic with context
2. **Preview** - Review ASCII structure and provide feedback
3. **Refine** - Adjust based on your feedback
4. **Generate** - Create in your chosen format

## Output Format Options

- **Markdown Hierarchy** - Clean H2/H3 structure with bullets
- **ASCII Box Drawing** - Terminal-native boxes with connectors
- **Mermaid Diagram** - Interactive nodes (render with Cmd+Shift+V)

## Usage

```
"Build a mind map for automation framework - I want to iterate on structure"
"Interactive mind map for Q2 planning with feedback cycles"
"Create a mind map for this project, let me refine it before generating"
```

## Output Location

Files save to: `.claude/mindmaps/[name]-[format].md`

Formats: `-hierarchy`, `-ascii-boxes`, `-mermaid`

---

**Related:** `/mindmap-suite:mindmap` (basic generator) | `/mindmap-suite:mindmap-from-transcript` (extract from content)
