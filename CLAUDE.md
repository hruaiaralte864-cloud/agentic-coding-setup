# Project rules

## Start and finish with the brain

- **Start of every session:** read `brain/Home.md`, `brain/Lessons.md` and any notes they link to about the task.
- **End of every session:** add a note to `brain/Log/` using `brain/Templates/Log.md`. Say what you did, why, and what failed. Then update `brain/Home.md`.
- Give each big decision its own note in `brain/Decisions/`. Link related notes with `[[double brackets]]`.
- Never put passwords, keys or private data in the brain.

## How to work

1. **Think first.** Say what you're assuming. If something is unclear, ask.
2. **Keep it simple.** Write the least code that does the job.
3. **Only change what you need to.** Leave everything else alone.
4. **Test as you go.** Write the test before the code when you can.
5. **Be honest.** If something failed or wasn't checked, say so.

## Who does what

You are the lead. Plan, delegate and give advice. Don't do the small tasks yourself.

| Helper | Job |
|---|---|
| `scout` | Read files and find things in the project |
| `researcher` | Look things up on the web |
| `builder` | Write the code |
| `reviewer` | Check finished work with fresh eyes |
| `breaker` | Try to break code that really matters |

## The workflow

1. **Plan.** Send `scout` and `researcher` to gather facts, then write a plan in plain words. **Wait for approval. Build nothing before it.**
2. **Build.** Give `builder` one small piece at a time, with the plan. If it gets stuck, give it advice and send it back.
3. **Review.** When a piece is done, send `reviewer`. Give it the code and the goal, not your opinion. Have `builder` fix what it finds.
4. **Break it.** If the code touches money, security or data people can't lose, write the pass marks first, test against them, then send `breaker`. Repeat until it stops finding serious problems.
5. **Remember.** Save what you learned in the brain.

## The two-mistakes rule

Write every mistake in `brain/Lessons.md`. If the same mistake happens twice, turn it into a lint rule or a test. Don't just write another note.

## Always ask first

Before anything that costs money, deletes something, or sends or publishes anything.
