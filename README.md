# My agentic coding setup

Everything from the reel: the skills, the rules, the Obsidian template and the full workflow. Setup takes about 15 minutes.

**You need:** [Claude Code](https://code.claude.com/docs/en/overview), and a folder for your project. [Obsidian](https://obsidian.md) is free and lets you see the second brain.

> **Check this first:** depending on your plan, Fable can cost extra. Type `/model` in Claude Code. If Fable says "Requires usage credits", use Opus as the lead instead. Everything else works the same.

## What's inside

| File | What it does |
|---|---|
| `CLAUDE.md` | The rules your agent follows |
| `agents/` | Five helpers, each on the right model |
| `brain/` | The empty Obsidian second brain |
| `SKILLS.md` | The skills I use, and who made them |
| `WORKFLOW.md` | The full workflow, with prompts to copy |

## Set it up

**1. Download it.** Click the green **Code** button at the top of this page, then **Download ZIP**. Unzip it.

**2. Let Claude do the copying.** Open Claude Code in your project folder and paste this, with the path to the folder you unzipped:

```
I saved a setup kit in [PATH TO THIS KIT]. Copy its CLAUDE.md and brain folder into this
project, and copy the files in its agents folder into .claude/agents here. Don't overwrite
anything: if a file already exists, show me both versions and ask.
```

**3. Install the skills.** Follow [SKILLS.md](SKILLS.md).

**4. Open the second brain.** In Obsidian, choose **Open folder as vault** and pick your project's `brain` folder.

**5. Restart Claude Code with Fable in charge:**

```
claude --model fable
```

**6. Give it your first idea:**

```
Read brain/Home.md. I want to build: [YOUR IDEA].
Send scout and researcher to find what you need, then show me a plan in plain words.
Don't build anything until I approve it.
```

Then follow [WORKFLOW.md](WORKFLOW.md).

## Using a different coding agent?

Rename `CLAUDE.md` to `AGENTS.md`, which many other agents read. The rules, the brain and the workflow still work. The `agents` folder only works in Claude Code.

## Can I use this?

Yes. Use it, change it and share it, no credit needed. The skills in [SKILLS.md](SKILLS.md) belong to the people who made them.
