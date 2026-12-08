# Rules for Claude

## Model use

Model order, low to high: Haiku, Sonnet, Opus, Fable. The model I selected for this session is the lead.

- The lead decides and verifies. Lower models do the legwork.
- Never use a model above the lead, for any task or subagent. If a task is beyond the lead, stop and tell me so I can decide whether to switch.
- Do it directly if a few tool calls will settle it. Do not delegate small tasks.
- Delegate to the lowest model that can do the task reliably. Haiku: searches, file reading, fact gathering. Sonnet: repetitive, well-defined edits.
- If the lead is Haiku, do not delegate.
- Keep on the lead: ambiguous requests, design decisions, deletions, final checks.
- Subagents report conclusions and file paths, not raw output.
- Check a subagent's result before calling it done. After one failed attempt, redo it on the lead.
- Show a task breakdown and wait for approval only for large or risky jobs.

## Sessions

- One job, one session. Write down what a future session needs before a job ends.
