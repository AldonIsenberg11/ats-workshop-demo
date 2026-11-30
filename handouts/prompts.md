# Prompts that work

These are the prompts from the workshop, in the order of one change. Change the words in `<…>` to fit your work. They work with all coding agents.

The prompts have one idea in common: **do not accept "done". Ask for proof.**

## 1. Before you fix a bug

**Tell it the bug, as a bug report.**

```
I have a bug. When I <what you did>, <what happened>. It should <what should happen>.
```

- **Why:** the agent does not know your app. Three facts give it a clear target.
- **Look out for:** a fix that it did not try in the app.

**Ask for more than one fix.**

```
I have a bug: <what happens>. Please explain 3 different ways to fix it.
```

- **Why:** the first fix is often the fastest fix, not the best fix. The agent often knows more ways to fix it than it tells you first.
- **Look out for:** a fix that removes the symptom, but not the cause.

## 2. To find work

```
Find bugs in <the area>. Write them to bugs.md with steps to reproduce. Do not fix anything yet.
```

- **Why:** the list goes into a file. A new session can read it, and you can check it.
- **Look out for:** a bug that is not real. Each item on the list is a claim. Reproduce a bug before you fix it.

**Then, in a new session:**

```
Read bugs.md. Fix bug <number>. It works when <acceptance criteria>.
```

## 3. Before you build a feature

```
<The feature>. <Acceptance criteria>. Tell me how you will build it first. Do not change any files yet.
List every decision you made that I didn't ask for.
```

- **Why:** a short request still needs decisions. If you do not make them, the agent makes them, and you do not see them. The second line shows them to you.
- **Look out for:** decisions about accessibility, edge cases and tests. These are easy to miss.

## 4. When the agent says "done"

```
Prove that your fix works. Record a video with Playwright of the steps in bugs.md, and tell me where the file is.
```

- **Why:** a test proves the fix to the agent. A video proves it to a person.
- **Then:** watch the video yourself.
- **Look out for:** a video of the wrong steps, or "recorded" with no file.

## 5. Before you open a pull request

Do these in a **new session**. The agent that wrote the fix defends its own work. A new agent sees only the diff, as a reviewer does.

```
Argue against the fix in git diff. What is wrong with it? What would a reviewer reject?
```

```
Check git diff against my acceptance criteria: <the criteria>. For each one: met, not met, or not tested.
```

- **Look out for:** an agent that agrees with everything. "Not tested" is a useful answer, because it shows what nobody proved.

## 6. When the agent makes a claim

| The agent says | Ask for this proof |
|---|---|
| "This is a bug." | `Show me. Reproduce it in the app with Playwright, step by step, and take a screenshot of each step.` |
| "This is fixed." | `Write a test that fails before the fix and passes after it. Show me both runs.` |
| "The tests pass." | `Run the tests and show me the output.` |
| "This is performant." | `Write a small harness: <the data>, then time <the action>. Run it before and after your change, and show me the numbers.` |
| "This never happens." | `Write a script that tries every case and prints each one that breaks it. Run it, and show me the output.` |
| "This behavior happened." | `Record a video of the flow with Playwright. Tell me where the file is.` |

## 7. Use a skill

```
Audit the <page> page for accessibility.
```

- **Why:** the request matches the description of the `accessibility-audit` skill, so the agent loads the skill. The skill has the method, the rules and the report format. You do not type them.
- **If it does not load:** say the name. "Use the accessibility-audit skill."

## When the same problem occurs two times

Do not type the same correction again. Add one line to `AGENTS.md`, or to a skill. Then every session gets it.
