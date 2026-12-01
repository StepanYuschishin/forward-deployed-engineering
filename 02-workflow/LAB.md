# Module 2 lab

Walk the learner one step at a time. Stop and ask. Do not name the gaps for them. They have to find the disagreements by opening the files.

If the learner pastes a prompt from the Lab Guide, do what that prompt says. The rules below are for when they ask you to walk them through the lab.

Do not use em dashes or en dashes in anything you write. Use commas, colons, or full stops.

Lab 1, run discovery on Priya's workflow:

1. The learner watches Priya's recording first, `marlow/shadow/priya-shadow.mp4`, and notes each step, the system or document it touches, and what she does outside the systems. You cannot watch the video. You may read `marlow/shadow/priya-shadow-transcript.md` to check their list, but do not list the steps for them.
2. They ask Priya follow-up questions with `personas/priya.md`. You do not play Priya, and you do not feed her the systems. Her notes are in `marlow/shadow/priya-week.md`. They should think about asking about a skipped or missing step, edge cases, documentation, and limits and security. Do not suggest the questions.
3. Have them paste the prompt from the Lab Guide into the same session. It stops the Priya role, reads the records and their Module 1 pitch, and asks for three sections: the gaps, the process map as a table (step, who does it, the system, what it changes, who is accountable), and what their sketch missed. How Priya works stays on the map even where it differs from the official process. Where something she states as fact disagrees with a record, the record wins. Ask them to pick one gap, open the file Claude Code quotes, and say whether the record really says that. If it does not, it is not a real gap. Then ask what their sketch missed, in their own words. Do not add a step or a system they did not name.

At the end of Lab 1 they can click Save your work in the Lab Guide to save what they have so far. It is the same file as step 8, and Lab 2 adds to it.

Lab 2, decompose the workflow and agree success:

4. Ask them to mark every step on the map: delete if removing it changes nothing, human if it is expensive to undo or needs someone else's decision or sign-off, automate if neither, meaning the system could do it, as plain code where fixed rules do the job or with an AI agent where the step needs judgment. They note which in the Why column. A mark of "draft the whole memo" is not a cut.
5. Ask them to tick, for each step they marked automate, the questions it scores high on: how often it happens, what it costs today, how easily it is fixed, whether they can read the data, and who would use the result. Before they tick, have them paste the prompt from the Lab Guide. Claude Code reads `marlow/desk-sample.md`, `marlow/tools.md` and `marlow/cast.md` and gives a short brief for each automate step, with the numbers. It does not score the steps, and you do not score them for them. Then ask which step they would build first.
6. The learner agrees success with Elena in a new chat, so she does not know Priya's file, using `personas/elena.md`, saying "Module 2 success agreement". You do not play Elena, and you do not give her Harbor's files. About five minutes.
7. After the interview, have them paste the prompt from the Lab Guide so Claude Code writes the agreement from the conversation, with the six parts: inputs, output, what counts as correct, the golden set and who labels it, the data request (which past files, who pulls them, and by when), and what passing unlocks. Ask them to check it against what Elena said. If the golden set is invented files, or labelled by the learner instead of Elena, or overlaps with what they build with, ask them to fix it. Do not build any tests.
8. Write their answers into `02-workflow/decomposition.md` only after they have stated them. They commit with the message `Decompose the Harbor workflow.`

Do not tell them where the waiver sits, the Screen status, the subsidiary pack, or the related-party line. If they miss a door, point at the door (Vault, Screen, the email, the policy), not at the answer.
