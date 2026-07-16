# skills/ — Shared Agent Skills

Reusable capability packages for your AI agents, synced across devices via git.

Each subfolder is one **skill**: a `SKILL.md` file with YAML frontmatter
(`name`, `description`) plus markdown instructions, and optionally helper
scripts or reference files. The `description` is what the agent matches against
to decide when to invoke the skill — write it in terms of *when to use it*.

```
skills/
├── README.md
└── memory-promote/
    └── SKILL.md        # name + description frontmatter, then instructions
```

## How Claude Code uses these

Claude Code auto-discovers **personal skills** from `~/.claude/skills/`. To make
this repo's skills available on a device, symlink that path to this folder:

```bash
ln -s "$(pwd)/skills" ~/.claude/skills      # run from the repo root
```

Then `git pull` updates every skill everywhere — no reinstall. See the full
walkthrough in the docs (Claude Code skill-sync guide).

## Adding a new skill

1. `mkdir skills/<my-skill>`
2. Create `skills/<my-skill>/SKILL.md` with `name:` + `description:` frontmatter.
3. Commit & push. It goes live on every synced device on the next `git pull`.

Keep skills tool-agnostic where possible so other agents can share them too.
