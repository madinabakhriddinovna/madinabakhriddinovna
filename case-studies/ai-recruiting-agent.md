# AI Recruiting Agent: Case Study

Company work, so the code and data stay private.

Problem: First-round hiring took a lot of manual work: answering applicants, checking requirements and booking interviews.

Solution: A Claude-powered Telegram agent that talks with applicants, screens them against each role's rules, books interviews and logs everything to Google Sheets. Unclear cases go to a person.

My role: I design the workflow and rules, build with Claude, review changes before release and test the agent live.

## How I test it
- I write the expected result before each test.
- I check the decision, the reason and the behavior.
- I test the edge of a rule, not only easy cases.

## What testing found
- The first live test passed 7 of 8 checks. The agent had accepted a language score that was too low.
- I rewrote the rule. It now rejects a score just below the limit and accepts one exactly on it.
- I added an open/closed setting, so it doesn't offer closed roles.
- I designed a human check: if a candidate's language score changes, the agent asks for a short video and a person decides.

## What I learned
- The right decision with the wrong reason is still a bug.
- Important limits belong in code, not only in the prompt.
- Before adding a rule, ask: "Can the system really do this?"

Tools: Claude, Python, Telegram, Google Sheets, Railway
