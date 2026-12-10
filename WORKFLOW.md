# The full workflow

```mermaid
flowchart TD
    A[Your idea] --> B[Fable makes a plan]
    S[Sonnet and Haiku look things up] --> B
    B --> C{You approve?}
    C -- No --> B
    C -- Yes --> D[Opus builds one small piece]
    D --> E[A fresh agent reviews it]
    E -- Problems --> D
    E -- Good --> F{Really important?}
    F -- Yes --> G[More agents try to break it]
    G -- Serious problems --> D
    G -- None left --> H[Second brain]
    F -- No --> H
    H -. next build starts smarter .-> B
```

Your `CLAUDE.md` already tells the agent to work this way. Use these prompts to start each step, or when it skips one.

## 1. Plan

```
Read brain/Home.md. I want to build: [YOUR IDEA].
Send scout and researcher to find what you need, then show me a plan in plain words:
what you'll build, in what order, and what could go wrong.
Don't build anything until I approve it.
```

Read the plan. If you don't understand part of it, ask. This is the cheapest time to fix a mistake.

## 2. Build

```
Approved. Give builder the first piece only, and test it as you go.
If it gets stuck, step in with advice. Show me when that piece works.
```

Small pieces matter most here. A small mistake is easy to find.

## 3. Review

```
Send reviewer to check this piece with fresh eyes. Give it the code and the goal, not
your opinion. Then have builder fix every real problem, and run the tests again.
```

## 4. Break it (only for important code)

Use this for money, passwords, or data you can't lose. Skip it for everything else, because it uses a lot of tokens.

```
This code really matters. First, write down the pass marks: exactly what it must get right,
with numbers. Show me before testing, and don't lower them later.
Test against them, then send three breaker agents. Have builder fix what they find, and
repeat until they stop finding serious problems.
```

## 5. Remember

```
Save this session to the brain: what we did, why, and what failed. Update Home.
If any mistake has now happened twice, turn it into a lint rule or a test.
```

Then start a new session for the next piece. It reads the brain first, so it picks up where this one stopped.
