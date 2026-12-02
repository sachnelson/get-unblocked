## What this changes

## Checklist

Anything that adds code to run or extra permissions reaches the computers of
people who install this plugin, so it needs a close review.

- [ ] Adds no `hooks/`, `.mcp.json`, `.lsp.json`, `monitors`, `bin/` or scripts
- [ ] Adds no `allowed-tools` to any skill's frontmatter
- [ ] Adds no links other than sources for the methods
- [ ] Adds no hidden or invisible characters
- [ ] Keeps the "This is not therapy" house rule, crisis wording included, in every skill it touches
- [ ] Bumps `version` in `.claude-plugin/plugin.json` if the skills change
- [ ] If the skills change: after this merges, update the pinned SHA in
      `README.md` and `SECURITY.md` to the merged commit, in a separate commit
