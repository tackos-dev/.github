
<h1><picture><source media="(prefers-color-scheme: dark)" srcset="https://tackos.dev/lockup-dark.png"><img src="https://tackos.dev/lockup.png" width="320" alt="tackOS"></picture></h1>

**Compose your agent setup, machine by machine.** For Claude Code, opencode, Codex and Antigravity CLI today, with more agents to come.

Every machine needs a different setup, but most of it is the same. Copy your whole setup to every machine, and one machine's rules leak onto the others. Keep a separate copy on each, and a fix on one never reaches the rest.

tackOS keeps your rules, skills, settings and MCP servers in git, as layers: how you work, your role, your company, your team, the machine itself. Each machine stacks only the layers and Projects it needs, and tackOS wires them into every agent in that agent's own format. A fix in one layer reaches every machine that uses it at that machine's next recap, and nowhere else.

The recap, which you run any time, records what you did in each Project and tells you where you left each piece of work.

## Get started

On each machine, run:

    curl -fsSL https://tackOS.dev/bootstrap.sh | bash

- [tackos.dev](https://tackos.dev): what it is and how it works
- [The docs](https://tackos.dev/docs/): tutorials, how-to guides, concepts and the reference
- [The tour](https://tackos.dev/tour/): the problem, the solution and the commands, as slides
- [tackOS-dev/tackOS](https://github.com/tackOS-dev/tackOS): the machinery and the glossary
