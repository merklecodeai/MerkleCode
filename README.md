# MerkleCode

<img width="1322" height="512" alt="MerkleCode" src="https://github.com/user-attachments/assets/fb7e2ed8-2b82-47e8-a7a4-6d49259925ba" />

MerkleCode is an agentic AI coding assistant. It works directly in your workspace: it reads and searches code, edits files, runs shell commands such as tests and builds, and checks its own results before reporting back.

## What it does

- **Understands your codebase.** Code-graph tools (symbol search, callers/callees, references, blast radius) let it see what a change affects before it makes the change.
- **Edits and verifies.** It applies changes to files, then runs your tests, build or linter and reports the actual result.
- **Delegates.** Sub-agents handle broad read-only exploration, research, dependency upgrades, release work and blast-radius review. A multi-agent "team" mode (planner, coder, tester, critic) handles large goals.
- **Plans before big changes.** For complex or hard-to-reverse work it proposes a step-by-step plan and tracks progress as it goes.
- **Uses skills.** Built-in playbooks cover code review, test generation, refactoring, debugging, security audits, documentation, migrations, CI pipelines, containerization, release notes and more.
- **Connects to other tools.** MCP connectors, a browser for web automation, and scheduled or recurring tasks extend what it can do.

## Safety model

- Work runs in your workspace under a configurable permission mode, with a sandbox for shell commands.
- Changes are made in the working tree so you can review them as a normal git diff.
- Scratch files go in `tmp/` and are cleaned up afterwards.

## Repository status

This repository currently contains the project README and license only. Installation and usage instructions will be added here once the source is published.

## License

[MIT](LICENSE) © 2026 merklecodeai
