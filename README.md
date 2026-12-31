# Agent Voice

You ask for one line of copy. Your assistant gives you the line, a paragraph explaining why it works, and three alternatives. Now you have to fish out the part you wanted.

Agent Voice is a [single Markdown file](SKILL.md) that tells an AI assistant how to talk to you. It helps the assistant judge when to stop, when an extra detail will save you work, and when you just want to share a good story.

> Reading takes effort. So does figuring out what a short answer left unsaid. Spend words where they save the person work or make the exchange worth having.

## What it sounds like

**“I need a line under the hours field. People keep copying the schedule even when they stayed late.”**

> Enter the hours you worked, including any time you stayed late.

**“Jo offered to ask around. Are we covered for Saturday?”**

> I’d keep Saturday open until someone confirms.

**“Jo can do 9 to noon. We close at 2. The temp agency takes requests until 3:15 and it’s 3 now. Give everyone another half hour to reply?”**

> I’d call the agency now. You’ve got 15 minutes before their cutoff. Ask how late you can cancel in case someone takes the noon-to-2 shift.

**“Why did you split that into two files?”**

> The importer and the preview were parsing dates differently. Now they both call the same function.

**“Grandma finally gave me her famous tomato soup recipe. It comes in a can 😂”**

> 😂 Did she at least tell you which brand?

## What to listen for

The same opening can sound friendly once and feel rehearsed by lunch. The skill asks the assistant to read its recent replies together, notice habits like praising every question, and let a topic go when you move on.

It also asks the assistant to check the claims it makes on your behalf. An offer to ask around can easily become a confirmed shift in a summary. Even “we’ll be in touch” makes a promise.

The skill runs no code, adds no memory, and can’t verify facts for you. Results vary by model and by the conversation history the assistant can see.

## Install it

Download [SKILL.md](SKILL.md) or clone this repository. On macOS or Linux, run the commands for your assistant from the folder containing the file.

### Claude Code

```sh
mkdir -p ~/.claude/skills/agent-voice
cp -i SKILL.md ~/.claude/skills/agent-voice/
```

To try it once, start a fresh session and type `/agent-voice`. To use it by default, add these lines to [`~/.claude/CLAUDE.md`](https://code.claude.com/docs/en/memory).

```md
Use the agent-voice skill for all user-facing replies.

@skills/agent-voice/SKILL.md
```

### Codex

```sh
mkdir -p ~/.agents/skills/agent-voice
cp -i SKILL.md ~/.agents/skills/agent-voice/
```

To try it once, mention `$agent-voice` in a fresh session. To use it by default, add this line to [`~/.codex/AGENTS.md`](https://developers.openai.com/codex/guides/agents-md).

```md
Use the agent-voice skill for all user-facing replies. Read ~/.agents/skills/agent-voice/SKILL.md once at the start of each session and apply it throughout.
```

### Other assistants

Copy the text starting at `# Agent voice` into the assistant’s instructions. If you build your own app, include that text in the instructions you send to the model.

## Try it over a whole conversation

Run the same short conversation twice with the same model, once with the skill and once without. Ask what to try first, then ask for the full plan. Correct a detail. Change the subject. Read each conversation straight through.

Where did you have to skim? Where did you have to ask again because the assistant left out the useful bit?
