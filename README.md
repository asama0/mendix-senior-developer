# Mendix Senior Developer

An agent skill for building, debugging, reviewing, securing, optimising and upgrading Mendix apps. It
works in **Claude Code** and **OpenAI Codex**:

- in the **Studio Pro terminal** (*View > Terminal*, Studio Pro 11.18 and later)
- with **Mendix CLI** (the `mendix` command), without Studio Pro
- in the **Concord** terminal

## Claude Code

Inside a Claude Code session, run one at a time, then start a new session:

```
/plugin marketplace add asama0/mendix-senior-developer
```

```
/plugin install mendix-senior-developer@mendix-skills
```

Update:

```
claude plugin marketplace update mendix-skills
```

```
claude plugin update mendix-senior-developer@mendix-skills
```

## Codex

In a terminal, run one at a time, then start a new Codex session:

```
codex plugin marketplace add asama0/mendix-senior-developer
```

```
codex plugin add mendix-senior-developer@mendix-skills
```

Update:

```
codex plugin marketplace upgrade mendix-skills
```

```
codex plugin add mendix-senior-developer@mendix-skills
```

For Codex inside Concord, also tick Codex in Concord Settings. It is off by default.

## Use it in the Studio Pro terminal

Install the skill as above in a normal terminal. In Studio Pro, open your app, turn on
*Preferences > AI > MCP Server*, go to *View > Terminal* and start `claude` or `codex`.

## Use it with Mendix CLI

Close the app in Studio Pro, connect your agents, then restart them:

```
mendix agents setup
```

If the agent does not see the `mendix` server:

```
mendix agents doctor
```

## Use it with Maia

Copy `skills/mendix-senior-developer` into the `skillssource` folder of your app and press F4 in Studio
Pro (not yet tested).

## Install by hand

Copy `skills/mendix-senior-developer` into your Mendix project, under `.claude/skills/` for Claude Code
or `.agents/skills/` for Codex.

This is an independent project, not an official Mendix or Concord product.
