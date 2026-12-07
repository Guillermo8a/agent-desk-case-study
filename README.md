# Agent desk · case study

One person, 30 projects and 680+ coding-agent sessions in the first month. I direct it from my phone, and it gets better every night from my own corrections. The source is private because it holds personal data. This page shows how it works and what it did.

<img src="img/first-month.svg" alt="Agent desk, first month in numbers" width="600">

## The problem

I run three products, an MBA and a job search at the same time. Coding agents can do most of the work. But an agent that works alone forgets what I told it last week, repeats the same mistake, and can send or spend things it should not. I wanted the speed of many agents with the judgment of one person, and a system that stops needing reminders.

## What I built

![How the agent desk works](img/system-loops.svg)

A desk where each project has a short brief, a plan and a status, all in plain markdown in git. Agents run in the background, one task each, in their own git branch. When they need me they leave one card on my phone: a decision with the options and the one they recommend, or a draft to approve. I answer with a tap or by voice. Nothing is published, sent, paid for or deployed to production without my OK.

## Three coding plans, one queue

I use two Claude plans and one OpenAI Codex workspace. The desk treats them as one pool:

- It reads each plan's 5-hour and weekly usage and runs up to 6 agents at once (3 when a plan passes 85 %).
- When one plan runs out, new work moves to the next one: Claude, then Codex, then the second Claude plan.
- Before an agent starts, it checks for work already running or already asked. If it finds a match, it joins that work instead of starting a copy.

In the first month this ran 680+ agent sessions: 600+ on Claude and 80 on Codex.

## The loops

### Every answer becomes a rule

My answer to each card is saved as a dated lesson in that project. The draft and my final version are kept as examples: 1,281 so far, and the edited ones teach the most. Every agent reads its project's rules and recent lessons before it starts. Every two days, and deeper on Sundays, a separate review agent judges the results and proposes up to 3 changes for me to approve.

### Nightly self-review

Every night a model reads the day: where I had to correct or remind it, where I chose a different option from its recommendation, which drafts I edited. It names the cause (a missing rule, a rule nobody read, a wrong default, a dropped task, a broken tool) and writes the smallest fix that would have prevented it. Safe fixes, like a new lesson or a routing example, apply by themselves, at most 5 a night. Anything that changes what needs my OK comes to me as a decision, at most 3 a night. It never widens what runs unattended on its own. First month: 133 fixes found, 93 applied, 29 sent to me.

The goal I gave it: I should never have to say the same thing twice.

### Every break leaves a check behind

When something breaks, the fix follows one protocol: restore the service, keep the evidence, find the root cause in the logs and why nobody noticed, fix the whole class of failure, add a detector with a safe auto-fix and an alert, test it on the real incident data, and add it to the health check. 10 incidents so far, 13 health checks.

Example: my Telegram assistant went quiet for 16 hours because a login expired, while every check said healthy. Now a guard spots a lost login, restarts the assistant with its pending messages, and puts a backup bot in place if it can't. When the guard later raised a false alarm, the next fix taught it to wait for two bad readings.

### Nothing gets dropped

Work I send back with changes is watched. No new version in 24 hours, the desk restarts the agent once. Another 24 hours, it shows up on my home screen. This page is a real case. On 2 Dec I asked for a stronger version, and nothing came back for five days. That miss became an incident, the incident built this loop, and the loop restarted the agent that wrote this version.

### The agents also build the desk

Agents improve the desk itself in their own branches. A clean branch merges by itself, but changes to the rules agents follow always wait for me. Twice a week a release train bundles each product's passing pull requests into one tested branch and asks me once: ship this version?

## Guardrails

- One approvals file that every agent reads first: what it can do alone and what waits for me.
- Secrets stay in the macOS keychain. They never go in files, commits or chat, and a check warns if a card asks for one.
- Before any run that calls a paid API, the desk shows the cost. Above $2 it asks.
- No heavy local jobs while I am in class or a meeting, because the same Mac runs my glasses copilot ([Sotto](https://github.com/Guillermo8a/sotto-case-study)).

## Why it matters at work

The same pattern works inside a company. Agents do the work, people keep the decisions, and every correction turns into a rule the next run follows. The hard part is not the model. It is the queue, the approval rules, the follow-through and the feedback loop. That is the part I designed.

## Numbers

Source: git log, the desk's job and Codex run logs, and its self-improvement and incident logs, 7 Dec 2026.

| | First month (7 Nov → 7 Dec 2026) |
|---|---|
| Agent sessions | 680+ (600+ Claude, 80 Codex) |
| Commits | 4,468 |
| Cards sent to my phone | 917 (323 decisions, 594 drafts to review) |
| Dated lessons | 3,791 across 30 projects |
| Self-improvement fixes | 133 found · 93 applied · 29 asked me |
| Incidents with a root cause | 10 |
| Code | ~52k lines (TypeScript, Python, shell, tokei), 98 test files |

**Stack.** Claude Code and OpenAI Codex agents running headless in the background · desk in TypeScript on Bun, a phone-first web app · Python watchers on launchd · one git worktree per task · Telegram bot for quick asks and voice answers · markdown files as the database.

**Status.** In daily use since 7 Nov 2026.
