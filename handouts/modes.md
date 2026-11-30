# Modes: where the agent sits

You can work with an agent in five modes. Each mode gives more of the work to the agent. In each mode, you decide less of the code and you review more of the result.

Consultant is where many people start. Do not stay there: an agent that can see your code gives better answers. You do not have to use only one of the other four modes. Use the mode that fits the task.

| Mode | What you ask | Who types the code | Where you approve | Who runs the tests |
|---|---|---|---|---|
| **Consultant** | "Help me think" | You | You use the answer, or not | You |
| **Pair programmer** | "Work with me while I drive" | You and the agent | Each change, one at a time | You |
| **Implementer** | "Do this task" | The agent | The plan first, then the diff | The agent |
| **Delivery agent** | "Deliver this outcome" | The agent | The pull request | The agent and CI |
| **Managed teammate** | "Own this kind of work, inside these limits" | The agent | Your review queue | The agent and CI |

## Each mode

### Consultant

The chat is in a different window, for example in the browser. The agent cannot see your code. You ask a general question, then you read the answer and change it to fit your code.

- **Example:** "How do I keep data when the user goes to a different page in JavaScript?"
- **The problem:** the answer is correct in general, but it does not know your code. You do all the work to make it fit.
- **Instead:** ask the same question to an agent in your repo. For example: "How does this app keep data between pages? Do not change any files." It reads your code before it answers.

### Pair programmer

The agent is in your editor and it can see your files. You decide each step. The agent shows each change, and you accept it or not.

- **Use it for:** work where you know the steps and want to go faster.
- **Example:** "Save the answer when the student clicks Back too."
- **Look out for:** small changes that you accept without reading them.

### Implementer

The agent changes many files for one task. You agree to the plan before it starts. Then you review the full diff. In the workshop, we use this mode most of the time.

- **Use it for:** one bug or one feature, with a clear result.
- **Example:** "Fix the timer when the page reloads. Tell me how you will do it first."
- **Look out for:** a "done" with no proof. Tell the agent to run the tests and show the output.

### Delivery agent

The chat is the main part of your screen. You see the changed files at the side. You tell the agent the full outcome, and it does all of the change: the ticket, the plan, the code, the tests and the pull request.

- **Use it for:** a group of similar changes, or a change that has clear acceptance criteria.
- **Example:** "Fix all the accessibility issues in `audit.md`. Make one commit for each issue. Open a PR with a 'What I verified' section."
- **Look out for:** a big pull request that is easy to open and difficult to review.

### Managed teammate

The agent works in a different place, not on your computer. You see only the pull requests that it opens. It does only the kinds of work that the team gave it. A person must approve each change before it merges.

- **Use it for:** repeated work that has clear limits. Examples are dependency updates, small fixes from error reports, and a daily summary of new errors.
- **Look out for:** work that nobody reads. The person who approves the change is responsible for it.

> "…fire yourself from writing code and operating terminals." — Patrick McKenzie

## Which mode?

- **You do not know what you want yet:** ask an agent in your repo for options. Tell it not to change any files yet.
- **You know each step:** use Pair programmer.
- **You know the result, and you can check it:** use Implementer.
- **You can write the acceptance criteria, and CI can check most of them:** use Delivery agent.
- **The team does the same work again and again, and it has clear rules:** use Managed teammate.

If you are not sure, use the mode before it. Then go to the next mode when you trust the result. Start at Pair programmer, not at Consultant.
