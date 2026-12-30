# Hakenly

**A command center for your AI coding agents, on your Mac.**

You already have Claude Code, Codex or Gemini. Hakenly gives them names, roles and a place to work. You hand out tasks, see who is doing what, and step in only when someone needs you.

[繁體中文](README.zh-TW.md) · [What's new](https://github.com/JasonSung0724/hakenly-app/releases)

![Overview: the office shows who is working, waiting for you or off duty](screenshots/overview.png)

## Download

**[Download the latest version](https://github.com/JasonSung0724/hakenly-app/releases/latest)** · macOS 15 or later · Apple silicon and Intel · free

1. Open the `.dmg`, drag Hakenly to Applications and open it. No Hakenly account needed.
2. Have at least one engine installed and signed in: [Claude Code](https://claude.com/claude-code), [Codex](https://developers.openai.com/codex), or Gemini through Google's Antigravity CLI. Hakenly runs them with your own subscription.

New versions arrive inside the app. Gemini support is new and has had little testing so far.

## What it does

### An office you can read at a glance

Every agent has a name, a role and a place. Those at work sit at their desks, and agents on the same task share a table. Those waiting for you are in the break room, and those off duty are in bed. The cards show which tasks they are on.

### Answer without opening a terminal

Click anyone to see each of their tasks: how far it is, what they last said and what they need. Reply right there.

<img src="screenshots/reply.png" alt="One agent's tasks, with a question to answer" width="380">

### A manager you can talk to

Tell the manager what you want in plain words. It turns that into tasks, gives each to the right agent, follows up and reports back.

Away from your Mac? Message it through your own Telegram, Slack or Discord bot. When the agent it asked is finished, the result comes back to the same chat. Only the chat you paired can reach it. Your Mac has to be on, with Hakenly open.

### Tasks that end with a result

A task can be code, a message to answer or a ticket to triage. When it is done, the top of its page says what came of it, how it was checked and what is still open.

![A task with its result and workflow](screenshots/task.png)

### A workflow that hands work on

Define your steps once and give each an owner: a role, or you. When an agent finishes its step, the next role picks it up with a written handoff. Any step can send it back.

![Workflows](screenshots/workflows.png)

### Assign it to whoever fits

Pick the agent, the folder and how much it may do without asking. Two agents in the same repo? Claude Code agents can work in their own copy, so they don't trip over each other.

<img src="screenshots/assign.png" alt="Starting a session" width="420">

### Memory that stays tidy

What a project has taught your agents is kept in four groups: rules, decisions, development and operations. Every topic says when to read it, so agents open only what the work touches. The manager tidies it when it needs it, and you can edit all of it.

<img src="screenshots/memory.png" alt="A project's memory" width="520">

### Roles you manage, not prompts you paste

Each role says what it owns, what it does and what it leaves to others. Add skills and connections per role, and a team prompt every agent reads. Change it once and every new session follows it.

![Roles](screenshots/roles.png)

### Your day in one place

Today shows what is due, what is waiting on you, today's results and what will still run later. Schedules start an agent or a script at the time you set.

![Today](screenshots/today.png)

### Files, changes and comments

Search by file name, folder or text. Read a change and leave a comment on a line for the agent who wrote it. Right-click a file or folder to hand it to someone.

![A change with a comment for an agent](screenshots/files.png)

### Know what needs you

Pull requests waiting for your review, failing CI, deploys: Monitor watches them with your own `gh` or `glab` sign-in and spends no tokens until you hand something to an agent.

![Monitor](screenshots/monitor.png)

### Connect your tools, keep your secrets

GitHub, Jira, Linear, Notion, Google, Slack, Discord, Supabase, Sentry, your own APIs and more. Each agent gets only the connections it is given. Secrets stay in the macOS Keychain, and when an agent wants to send a message in your name, Hakenly asks you first unless you turn that off.

![Connections](screenshots/connections.png)

## Yours, on your Mac

- **Local.** There is no Hakenly server. Your tasks, notes and history live in a folder on your Mac.
- **Private.** No analytics. Hakenly checks GitHub for new versions; everything else goes to the engines and services you connected, under your own accounts.
- **Yours to look at.** Light and dark, themes, English and 繁體中文.

![Light mode](screenshots/overview-light.png)

**Good to know:** an hour after a task is done and its agent has ended, that agent's conversation is deleted. Results, notes and documents stay. You can change this in Settings → General → Sessions.

[A 40-second demo](media/hakenly-demo.mp4) is also here. It was recorded with an earlier version, so some screens look different now.

## Questions and bugs

[Open an issue](https://github.com/JasonSung0724/hakenly-app/issues). Say what you did, what you expected and what happened.

## Terms

Hakenly is free to use. It is provided as is, without warranty of any kind. The source code is not public. Hakenly is not affiliated with Anthropic, OpenAI or Google; Claude Code, Codex, Gemini and Antigravity are products of their owners.

© 2026 Probizio
