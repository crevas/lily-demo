# Anti-Patterns

- Do not edit managed first-tree blocks by hand when the CLI can regenerate them.
- Do not commit `.first-tree/tmp/`.
- Do not store code implementation details in the tree unless they affect shared decisions, ownership, or operating context.
- Do not update a source repo binding without also publishing or recording the matching tree URL when available.
