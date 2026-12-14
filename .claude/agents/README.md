# Custom subagents

Each file in this folder defines one subagent for Claude Code, written as markdown
with a short header:

```
---
name: my-agent            # lowercase, hyphens
description: When Claude should use it (be specific)
tools: Read, Grep, Bash   # optional; leave out to allow all tools
---
Instructions for the agent, written as if briefing a colleague who has not seen
this project.
```

Files here are shared with anyone who works on the repo.
