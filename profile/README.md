
<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://tackos.dev/logo-dark-512.png"><img src="https://tackos.dev/logo-512.png" width="96" height="96" alt="The tackOS logo: three layers pinned together"></picture></p>

# tackOS

**Compose your agent setup, machine by machine.** For Claude Code and opencode.

Every machine needs a different setup, but most of it is the same. Copy the whole setup to every machine, and a client's rules end up on your home machine. Keep a separate copy on each machine, and a fix on one never reaches the others.

tackOS keeps your rules, skills, settings and MCP servers in git, as layers: how you work, your job, each client, each machine. Each machine stacks only the layers and Projects it needs. A fix in one layer reaches every machine that uses that layer at the next pull. A client's rules stay on the client's machine.

A daily loop records what you did in each Project and tells you where you left each piece of work.

## Get started

On each machine, run:

    curl -fsSL https://tackOS.dev/bootstrap.sh | bash

- [tackos.dev](https://tackos.dev): what it is and how it works
- [The tour](https://tackos.dev/tour/): the problem, the solution and the commands, as slides
- [tackOS-dev/tackOS](https://github.com/tackOS-dev/tackOS): the machinery, with the docs and the glossary
