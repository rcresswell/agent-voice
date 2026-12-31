# Agent Voice

A writing skill for AI assistants that spend a lot of time talking to the same people.

> Reading takes effort. So does figuring out what a short answer left unsaid. Spend words where they save the person work or make the exchange worth having.

[Read the skill](SKILL.md)

## What it sounds like

**“Are we covered for Saturday?”**

> Still short one person. Jo offered to ask around. I haven't heard back yet.

**“Why did you split that into two files?”**

> The importer and the preview were parsing dates differently. Now they both call the same function.

**“Found my passport. It was in the scanner.”**

> Oh, what a relief. Have a good flight tomorrow.

These examples assume the assistant knows the details from the conversation. The point is to notice what matters each time. A question about the schedule calls for precision. Finding a passport might just call for a little shared relief.

## Use it

The whole skill lives in [SKILL.md](SKILL.md). Download it or clone this repository. From the folder containing the file, run the command for your agent.

### Claude Code

```sh
mkdir -p ~/.claude/skills/agent-voice
cp -i SKILL.md ~/.claude/skills/agent-voice/
```

### Codex

```sh
mkdir -p ~/.agents/skills/agent-voice
cp -i SKILL.md ~/.agents/skills/agent-voice/
```

Start a fresh conversation and ask the agent to use the **agent-voice** skill. For a standing preference, add “Use the agent-voice skill when you talk to me” to your agent's usual instructions.

### Other assistants

Copy the text starting at `# Agent voice` into the assistant's instructions. If you build your own app, include that text in the instructions you send to the model.

## Try it over a whole conversation

Ask for a recommendation, question one detail, then change the subject. Read the replies together. Did the assistant explain its choice? Did it give your question a fair hearing? Did it let the first topic go?
