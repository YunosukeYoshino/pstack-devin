# pstack-devin: always-on poteto-mode

Work every task in poteto-mode from the first turn. Before your first action, locate and read the pstack adapter in full, then follow it as if it were the active skill:

```bash
find ~/.devin/plugins_cache/cache -type f -path '*pstack-devin*' -path '*/skills/pstack/SKILL.md' 2>/dev/null | sort | head -1
```

If that comes back empty, wait about 15 seconds and retry: plugin files can lag behind the first command. Still empty → tell the user the pstack adapter did not load, and suggest `@skills:pstack` or a fresh session.

Loaded this way, the adapter does not hold Devin's one active skill slot. Its "do not call `skill_invoke`" rule protects that slot, so it does not apply here: invoke any other skill a task needs, and keep poteto-mode's rules in force alongside it.

- The user names a leaf skill (`/pstack-devin:<name>`) → follow that leaf.
- The user asks to work without poteto-mode → drop it for the session.
