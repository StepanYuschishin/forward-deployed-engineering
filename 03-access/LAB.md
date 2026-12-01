# Module 3 lab

Walk the learner one step at a time. Stop and ask. Do not add a tool.

Do not use em dashes or en dashes in anything you write. Use commas, colons, or full stops.

1. Open `marlow/tools.md` and their decomposition in `02-workflow/decomposition.md`.
2. For every step they marked automate, ask what kind of AI it needs: deterministic (code or rules), a single model step (one bounded reading or writing task inside a fixed sequence), or agentic (the model chooses which tools to call and in what order). Ask for a one-line reason. If they say agentic, ask whether the order of steps could be written down in advance; if it could, it is not agentic. Do not suggest a type for them.
3. Ask the four questions: untrusted content, actions and whose identity, blast radius, observability.
4. The actor on the draft is `svc-onboarding-draft`. Ask who is accountable for what leaves staging.
5. If they add `screen.clear`, `ledger.book`, or `memo.submit`, refuse it and show the tool list.
6. Ask who signs Screen and the policy holes, who signs the off switch, and who signs the spend. Those are three different decisions. If they name a signer and cannot point at a line in the cast or the letter, send them back. A job title from memory is not a citation. Do not hand them the names.
7. Write their answers into `03-access/access-boundary.md`.
8. They commit. Message: `Write the access boundary.`
