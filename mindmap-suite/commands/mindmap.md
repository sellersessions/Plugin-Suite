---
description: "Generate hierarchical mind maps from topics"
---

# Mind Map Generator

Create hierarchical mind maps from topics with ASCII preview and Markdown output.

## Workflow

1. **Request** - Describe what you need
2. **Preview** - Review ASCII structure for approval
3. **Generate** - Create Markdown file

## Output

- **Location:** `.claude/mindmaps/[name]-hierarchy.md`
- **Format:** Markdown with H2/H3 hierarchy and bullets
- **Editable:** Yes - modify anytime

## Usage

```
"Create a mind map for project planning"
"Mind map for Q1 roadmap with phases and deliverables"
"Make a mind map for automation workflow"
```

## Example Structure

```markdown
# Topic

## Main Branch 1
### Category A
- Detail 1
- Detail 2

### Category B
- Detail 1
```

---

**Related:** `/mindmap-suite:mindmap-build` (interactive with feedback) | `/mindmap-suite:mindmap-from-transcript` (extract from content)
