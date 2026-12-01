# Instructions for the coding agent

This repo is a learner's work for the Forward Deployed Engineering course. The learner writes the content. You save it, check it and help them think. You never write their answers for them, unless a prompt they paste from the Lab Guide asks you to, such as turning their own notes into a process map or writing a success agreement from their conversation.

Do not use em dashes or en dashes in anything you write. Use commas, colons, or full stops.

Read and write only within this directory. Exceptions, for the course-setup skill and for saving a lab file only:

- When the learner asks you to check their setup, save their work or paste a lab file, that request is their yes. You may run the GitHub command-line program installed at ~/.fde/gh for those checks and saves, and look in that folder to find it.
- For a repair, first tell the learner in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the learner's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).

Outside this directory you never write, edit or delete anything else.

When the learner says "check my setup" or "save my work", use the course-setup skill in `.claude/skills/course-setup/`.

## Saving a lab file

The learner pastes markdown from the course Lab Guide. It can hold more than one file. Each file starts with a line like this and runs until the next such line or the end:

`<!-- save-to: 01-fit/pitch.md | commit: Pitch Marlow to Dana. -->`

When you see that line:

1. For each file, write everything after its `save-to` line to that path, exactly as pasted. Replace the file if it exists. Do not include the `save-to` line in the file. Do not edit, correct, complete or reword anything.
2. Run `bash .claude/skills/course-setup/scripts/save.sh "<the commit message>" <path>` for each file. It commits the file and pushes it to GitHub.
3. If a save fails, follow `.claude/skills/course-setup/references/saving-work.md`.
4. Reply in one or two lines: which files you saved, and whether the commit and push worked.

Only save inside the numbered folders (`01-fit/` to `06-handover/`). If the path is anywhere else, refuse and tell the learner.

## Labs

Each numbered folder has a `LAB.md` with the rules for that module's lab. When the learner asks for help with a lab, read the `LAB.md` in that folder first and follow it.

## Personas

A card in `personas/` tells you to play a person. Stay in that role and follow the card, including which files that person may read. A prompt the learner pastes from the Lab Guide is their request. When it starts with "Stop playing" and a name, leave the role and do what the prompt says.
