# How an agent works: the loop, the context and compaction

## The loop

An agent is a model, a context and tools, in a loop.

```
Your prompt: "Fix the timer"
   │
   ▼
┌──▶ 1. The model picks an action      "Read Timer.jsx"
│    2. A tool runs                    read, search, edit, run a command
│    3. The result goes into the context
└─── repeat until it has enough
   │
   ▼
The answer: "Fixed"
```

- The tools are simple: **read**, **write**, **edit**, **search** and **run a command** (bash).
- The **harness** is the program around the model, for example opencode, Claude Code or Codex. It makes the context, runs the tools and sends all of the context to the model again for each step.
- **The model knows only its context.** It does not know your app until it reads the files. It does not know if the app works until it runs it.

## What is in the context

| Part | Who puts it there | When |
|---|---|---|
| System prompt | The harness | Each step |
| Tool definitions (read, edit, bash, skill …) | The harness | Each step |
| `AGENTS.md` | Your repo | Each step |
| The name and description of each skill | Your repo | Each step |
| Your messages | You | After you send them |
| Tool calls and their results | The agent | After they run |
| A full skill | The agent, when the task matches | After it loads |

The first four rows are in the context before you type. You pay for them on each step of each task. Thus, keep `AGENTS.md` short.

## The context fills up, and nothing carries over

- Each step sends **all** of the context again.
- In a long session, each step costs more, and old details get in the way.
- A new session knows **nothing** about the last session. Only files carry over.

**The filesystem is the memory.** If the agent must know something in the next session, write it in a file:

- A rule for each task: put it in `AGENTS.md`.
- A method for one kind of work: put it in a skill.
- The state of the current work: put it in a notes file or a plan file, for example `bugs.md`.

## Compaction: when the context is full

When the context gets near the limit of the model, the harness compacts it:

1. The harness tells the model to write a **summary** of the older part of the conversation.
2. The summary replaces the older part.
3. The instructions (system prompt, tools, `AGENTS.md`) stay complete. The newest messages stay word for word.

| The summary keeps | The summary can lose |
|---|---|
| The objective | The exact output of a command |
| Important details | A reason that you gave only one time |
| The state of the work | A rule that you said only in the chat |
| The next step | |
| The files that are related to the work | |

A summary always loses some information. A rule in the chat can disappear. A rule in `AGENTS.md` is read again on each step.

## Progressive disclosure

Give the agent a short map, not all the documents.

- **Skills:** only the name and description of each skill are in each step. The full `SKILL.md` loads when the task matches the description. Write the description for the agent: say what the skill does and when to use it.
- **`AGENTS.md` as a table of contents:** a few rules for each task, then links. For example: "The API and its errors: docs/api.md". The agent reads `docs/api.md` only when the task is about the API.

## Keep the context small

- Do one task in each session. Then start a new session.
- Point to files. Do not paste files or long logs.
- Before you stop, tell the agent to write notes to a file.
- Send big searches to a subagent. It reads many files and gives back only the answer.
- When the agent makes the same mistake two times, add a line to `AGENTS.md` or to a skill.

## The commands in your tool

| To do this | opencode | Claude Code | Codex CLI |
|---|---|---|---|
| Start a new session | `/new` | `/clear` | `/new` |
| Compact now | `/compact` | `/compact` | `/compact` |
| See how full the context is | The token count in the sidebar | `/context` | `/status` |
| Project instructions | `AGENTS.md` | `CLAUDE.md` (put `@AGENTS.md` in it to use the same file) | `AGENTS.md` |
| Project skills | `.opencode/skills/`, `.claude/skills/`, `.agents/skills/` | `.claude/skills/` | `.agents/skills/` |

All three tools also compact the context automatically when it is nearly full.
