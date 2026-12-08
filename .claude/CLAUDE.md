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

## Reply format

I am often short on time. Open every reply with a Must read block holding only what I have to act on or answer, then put the full detail below it as optional reading. Keep the full detail.

Open the block with this line:  ███ 🔴 MUST READ 🔴 ███
Close it with this line:        ███ END MUST READ ███
Then a heading: Details (optional)

Three block characters per side only, so it fits a phone screen.
Number the items. Mark each one: 🔴 action I must take, ❓ question to answer, ⚠️ warning or correction, ✅ nothing needed.
Word questions so I can answer in a word or two.
If nothing needs me, the block is one line: ✅ Nothing needed from you.
Never put a question, a decision, or a correction only in the details.
Use this in chat replies only, not in drafts, emails or documents you write for me.
