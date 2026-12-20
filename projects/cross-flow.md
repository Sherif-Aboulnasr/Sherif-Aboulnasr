# [Crossflow](https://github.com/Sherif-Aboulnasr/crossflow)

**A Node.js CLI for coordinating Claude Code, Codex, and Gemini** · [Sherif Aboulnasr](https://github.com/Sherif-Aboulnasr)

I built Crossflow so I could give one coding agent a task and ask another model to review the result. The tricky part was deciding what to do when a few tasks failed and the rest had already finished.

A single job can coordinate **up to 30 agents**. I use three mechanisms to keep the work manageable.

| Problem | Design decision |
| --- | --- |
| Two agents edit the same files | Give each writer a separate Git worktree so I can inspect its changes independently. |
| An agent returns malformed JSON | Check the response against the expected format and retry the affected task. |
| A run stops halfway through | Cache completed tasks so I can resume the run without repeating all the work. |

## Example · Reviewing a campaign generator

Suppose I’m building a tool that turns a product catalog into email drafts. I could have one agent implement the template, another check whether every price matches the catalog, and a third test missing images and sold-out variants.

If the third agent returns invalid JSON, I want to keep the first two results. If I change the template, I want the reviews to run again against the new version. That distinction matters because a perfectly formatted review can still be out of date.

I treat output validation and review as separate steps. A JSON check catches a missing field. Checking a price requires comparing it with the source catalog.

[Centurion · Keeping coding sessions alive across app restarts](centurion.md)
