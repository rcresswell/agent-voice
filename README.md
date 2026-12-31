# Agent Voice

You ask for one line of copy. Your assistant gives you the line, a paragraph explaining why it works, and three alternatives. Now you have to fish out the part you wanted.

Agent Voice is a [single Markdown file](SKILL.md) that tells an AI assistant how to talk to you. It helps the assistant judge when to stop, when an extra detail will save you work, and when you just want to share a good story.

> Reading takes effort. So does figuring out what a short answer left unsaid. Spend words where they save the person work or make the exchange worth having.

## Before and after

We ran the same fictional conversation about organizing volunteers in two fresh Claude Opus 5.6 sessions. “Before” used the model without Agent Voice. “After” included the skill in its instructions. Each session kept its own history. Here are three of the seven turns.

### Asking for options

**“we're building a tool for volunteers to swap shifts. give me three options for the button that lets someone take an open shift.”**

**Before**

> 1. **Take this shift**: clear and direct, and it matches how people talk about shifts.
> 2. **I'll cover it**: warmer, and it suits volunteers helping each other out. It works best when the shift details are right beside the button.
> 3. **Sign me up**: friendly and familiar, but it could sound like joining a waitlist or registering for the program.

<details>
<summary>Read the rest of the original reply</summary>

> I'd go with **Take this shift**. It makes the commitment obvious and still makes sense out of context, such as in a notification or to someone using a screen reader. It also pairs neatly with "Offer this shift" on the other side of the swap.
>
> If a coordinator has to approve swaps, use **Ask to take this shift** instead, so nobody assumes they're confirmed too early.

</details>

**After**

> - Take this shift
> - Cover this shift
> - Pick up shift

### Writing something you can paste

**“a volunteer offered to bring coffee but hasn't confirmed. can you write a quick reminder for the group chat? meet at the side door at 8. bring your own mug.”**

**Before**

> Hi all! Quick reminder: we're meeting at the side door at 8. Please bring your own mug. Coffee is still to be confirmed, so you may want to grab one beforehand just in case. See you there!
>
> I left the coffee open so nobody counts on it. You could message the volunteer separately: "Hi! Are you still able to bring coffee? No worries if not, I just need to know so I can plan."

**After**

> Reminder: meet at the side door at 8, and bring your own mug.

### Sharing good news

**“we filled every single shift. even the one that starts at 5am on sunday. i could cry.”**

**Before**

> Every single one! Even 5am on a Sunday, which is barely a real time. That says a lot about what you've built and how much people want to be part of it.
>
> Cry if you need to, you've earned it. And whoever took that 5am shift deserves the first cup of coffee, in the good mug.

**After**

> Even 5am on Sunday! That's the one I'd have bet against. Cry away, you've earned it.

## What to listen for

Results vary by model. The same opening can sound friendly once and feel rehearsed by lunch. The skill asks the assistant to read its recent replies together, notice habits like praising every question, and let a topic go when you move on.

It also asks the assistant to check the claims it makes on your behalf. An offer to ask around can easily become a confirmed shift in a summary. Even “we’ll be in touch” makes a promise.

The skill runs no code, adds no memory, and can’t verify facts for you. In another turn, two volunteers hadn’t received confirmation emails. With the skill, the assistant suggested asking them to try the form again. That could create duplicate registrations. We’d check whether the original sign-ups went through first.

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
