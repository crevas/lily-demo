---
name: first-tree
description: Use first-tree Context Tree workflows to find, read, update, and bind organizational context for a source repo or workspace.
version: 0.5.2
cliCompat:
  first-tree: ">=0.5.0"
---

# First Tree

Use this skill when a task involves Context Tree onboarding, binding, syncing, or writing. A Context Tree is the shared organizational memory for source repositories. Prefer the `first-tree` CLI over hand-editing managed blocks.

## Workflow

1. Inspect the local repo with `first-tree tree inspect` or `first-tree tree status`.
2. If the repo is unbound, use `first-tree tree init`, `first-tree tree bind`, or `first-tree tree integrate`.
3. Read `NODE.md`, `AGENTS.md`, and relevant domain `NODE.md` files from the tree before making context-sensitive changes.
4. When updating tree context, edit the tree repo and open a tree PR before or alongside the source PR.
5. Keep generated `.first-tree/tmp/` contents local only.

## References

- `references/structure.md`
- `references/functions.md`
- `references/anti-patterns.md`
- `references/maintenance.md`
- `references/cli-manual.md`
- `references/llms.txt`
