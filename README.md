# Mendix Senior Developer

An agent skill for building, debugging, reviewing, securing, optimising and upgrading Mendix apps. It
works in **Claude Code** and **OpenAI Codex**, on its own or in the Concord terminal in Studio Pro.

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

## Install by hand

Copy `skills/mendix-senior-developer` into your Mendix project, under `.claude/skills/` for Claude Code
or `.agents/skills/` for Codex.

This is an independent project, not an official Mendix or Concord product.
