# Hakenly

**A command center for your AI coding agents, on your Mac.**

You already have Claude Code or Codex. Hakenly gives them names, roles and a place to work — so you hand out tasks, see who is doing what, and step in only when someone needs you.

[繁體中文](README.zh-TW.md)

[![Watch the 40-second demo](media/demo-poster.png)](media/hakenly-demo.mp4)

**[▶ Watch the 40-second demo](media/hakenly-demo.mp4)**

![Overview](screenshots/overview.png)

## Download

**[Download the latest build](https://github.com/JasonSung0724/hakenly-app/releases/latest)** · macOS 15 or later · free

> The first public build is on its way. Watch this repo's releases to hear when it lands.

Open the `.dmg`, drag Hakenly to Applications, open it. No account, no sign-up.

You need [Claude Code](https://claude.com/claude-code) or [Codex](https://developers.openai.com/codex) installed and signed in — Hakenly runs them with your own subscription.

## What it does

### A crew, not a pile of terminals

Hire agents and give each a role: developer, architect, QA, DevOps, security. Every one keeps its own settings, memory and connections. The overview shows who is working, who is idle and who is waiting on you.

![Agents](screenshots/agents.png)

### Every task in one place

A task can be code, a message to answer or a ticket to triage. Today shows what is due, what is waiting on you and what your agents did while you were away. Projects and repos are optional context, not the starting point.

![Today](screenshots/today.png)

### Assign it to whoever fits

Pick the agent, the folder and how much it may do without asking. Two agents in the same repo? Give one its own copy so they don't trip over each other.

<img src="screenshots/assign.png" alt="Starting a session" width="420">

### A workflow that hands work on

Define your steps once — requirements, build, release check, security review, test, your review — and give each an owner: a role, or you. When an agent finishes its step, the task moves on and the next role picks it up with a written handoff. Any step can send it back.

![Workflows](screenshots/workflows.png)

![A task moving through its workflow](screenshots/task.png)

### Prompts you manage, not paste

Each role has a playbook: what it owns, what it does, what it leaves to others. Add skills and connections per role, and a team prompt every agent reads. Change it once and every new session follows it.

![Roles](screenshots/roles.png)

### A manager you can talk to

Tell the manager what you want in plain words. It turns that into tasks, gives each to the right agent, follows up and reports back.

Away from your Mac? Message it through your own Telegram, Slack or Discord bot. It wakes up, does the work, and when the agent it asked is finished, the result comes back to the same chat. Only the chat you paired can reach it; everyone else is ignored.

### Know what needs you

Pull requests waiting for your review, failing CI, deploys: Monitor watches them with your own `gh` sign-in and spends no tokens until you hand something to an agent.

![Monitor](screenshots/monitor.png)

### Connect your tools, keep your secrets

GitHub, Jira, Linear, Notion, Slack, Supabase, Sentry, your own APIs, your Telegram account. Each agent gets only the connections you give it. Secrets stay in the macOS Keychain and never reach an agent — and when one wants to send a message in your name, Hakenly asks you first.

![Connections](screenshots/connections.png)

## Yours, on your Mac

- **Local.** No server and no Hakenly account. Your tasks, notes and history live in a folder on your Mac.
- **Private.** Hakenly sends nothing anywhere. What your agents send goes to the services you connected, under your own accounts.
- **Calm.** Light and dark, themes, English and 繁體中文.

![Light mode](screenshots/overview-light.png)

## Questions and bugs

[Open an issue](https://github.com/JasonSung0724/hakenly-app/issues). Say what you did, what you expected and what happened.

## Terms

Hakenly is free to use. It is provided as is, without warranty of any kind. The source code is not public. Hakenly is not affiliated with Anthropic or OpenAI; Claude Code and Codex are products of their owners.

© 2026 Probizio
