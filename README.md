# Agent–Human Collaboration Playbook

A matched pair of operating instructions for collaborating asynchronously between a human maintainer (`poobox`) and an autonomous coding agent running in an isolated VM (`poobox-agy-bot`):

- **[`AGENTS.md`](./AGENTS.md)** — Rules and workflow instructions read by the coding agent. Drop this into any repository root (or `~/.gemini/config/` globally) so the agent consistently uses its bot identity, pushes only to its own fork, verifies changes before pushing, and produces clean, reviewable branches.
- **[`COLLABORATION.md`](./COLLABORATION.md)** — Human maintainer guide covering how to onboard a new repository, review isolated or stacked diffs on GitHub or locally, test before merging, merge into upstream `main`, and request revisions.
