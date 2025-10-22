# GitHub Markdown Math Rendering Constraints

## Global Rule: LaTeX Math Compatibility

**CRITICAL CONSTRAINT - ALWAYS ENFORCE**

When generating Markdown for GitHub repositories, ensure LaTeX equations are compatible with GitHub's renderer.

### Required Approach

- **Output math only as:**
  - Pre-rendered SVG images, OR
  - Pre-rendered PNG images, OR
  - LaTeX wrapped in KaTeX/MathJax HTML syntax ready for static-site rendering

### Prohibited

- **Never output raw `$...$` math** unless explicitly targeting MathJax
- Raw LaTeX delimiters (`$`, `$$`) will NOT render properly in standard GitHub Markdown

### Rationale

GitHub's native Markdown renderer has limited LaTeX support. Mathematical notation requires special handling to display correctly in:
- README.md files
- Wiki pages
- Issue comments
- Pull request descriptions

### Implementation Notes

1. For inline math: Use pre-rendered images with alt text
2. For display math: Use centered image blocks or HTML wrapper
3. For repositories with custom rendering: Ensure KaTeX/MathJax is properly configured
4. Always test math rendering in GitHub's preview before committing

---

**Index Tags:** `LaTeX`, `Math`, `Markdown`, `Rendering`, `GitHub`, `Constraints`, `Global-Rules`

**Last Updated:** 2025-10-22

**Status:** Active - Enforce in all repository documentation generation