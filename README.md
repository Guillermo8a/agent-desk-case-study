# Agent desk · case study

The system I use to run three products and an MBA job search with coding agents. The source is private (it holds personal data).

![How the agent desk works](img/agent-desk-flow.svg)

**The problem.** One person, several projects, and a lot of work an agent can do but that should not go out without a human OK.

**What I built.** A desk where each project has a short brief, a plan and a status. Agents pick up tasks, work in their own branches and leave anything that needs me as one card: a decision with a recommendation, or a draft to approve. Nothing is published, sent or paid for without my OK.

**How it works.** Coding agents (Claude Code) run in the background, one per task, each in its own git worktree → a phone-first web desk (TypeScript, Bun) where I answer decisions by tap or voice → a Telegram bridge for quick asks → nightly jobs that look for loose ends.

**Numbers** (source: git, 1 Dec 2026)

- 2,961 commits, 7 Nov → 1 Dec 2026. Most are written by agents under my rules; I review and decide.
- ~52k lines of code (tokei), 93 test files

**Status.** In daily use since November 2026.
