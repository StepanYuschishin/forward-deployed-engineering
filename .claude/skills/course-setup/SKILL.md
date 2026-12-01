---
name: course-setup
description: Checks, saves and repairs a student's setup for the Forward Deployed Engineering course. Use it when the student says "check my setup" (or "is my setup working", "am I ready for Module 1", "test my setup"); when they say "save my work" (or "save my progress", "push my work", "back up my work"); and when they describe a setup problem in their own words, such as GitHub asking them to sign in, their work not showing up on GitHub, saving failing, their repo being private or their instructor not seeing their work, or opening the wrong folder.
---

# Course setup

You're helping a student in Product School's "Forward Deployed Engineering" course. They
aren't technical. Their course folder is a copy of their own GitHub repo,
`<their username>/marlow-dossier`, which the course setup (the
steps in `setup/SETUP.md`) created before this session. This skill checks that setup, saves their work, and
repairs common problems.

## Rules for every part of this skill

- Keep messages to the student short and plain. Say what will happen to them
  and their work, not how the system works. Don't show them raw command output.
- Put `GIT_TERMINAL_PROMPT=0` in front of every git command that talks to
  GitHub (fetch, pull, push, clone, ls-remote), so nothing freezes waiting for a
  password. The scripts below already do this.
- Never ask for, type, print or store a password or token. GitHub sign-in only
  ever happens in the student's web browser, through the setup prompt.
- Commit the student's work before any repair (run `scripts/save.sh`, or at
  least `git add -A && git commit`), so a repair can never lose it.
- Never delete anything. If a file or folder is in the way, rename it with
  `-old` on the end and tell the student.
- Repairs are yours to do, not the student's. For each one, tell the student
  in one plain sentence what you're about to do, wait for their yes, do it,
  then tell them the result. The student never does file work by hand.
- Their repo stays Public until the course ends, so their instructor can see
  their work. Never make it Private.
- Outside the course folder, the course folder's CLAUDE.md allows exactly
  these, for this skill only:
  - When the student asks you to check their setup or save their work, that
    request is their yes. You may run the GitHub program installed at
    `~/.fde/gh` for those checks and saves, and look in that folder to find
    it.
  - For a repair, first tell the student in one plain sentence what you're
    about to do, and act only after they say yes. Repairs may: run that GitHub
    program (including setting this folder's own git sign-in setting and
    changing this repo's visibility back to Public); copy the student's own
    course files into the course folder from another folder on their
    computer (copy only; never move, edit or delete the originals); and
    rename something outside the course folder that blocks setup, by adding
    `-old` to its name (never delete it).

  Outside the course folder you never write, edit or delete anything else.

The scripts are in this skill's folder (the folder this file is in). Run them
with `bash`, from the session's folder, for example
`bash <this skill's folder>/scripts/checkup.sh`. They print `KEY=value` lines
for you to read.

## "check my setup"

The student's request is their yes: start right away, with at most one plain
sentence such as "Checking your setup now." Run the six checks in order and
show the checklist. Work out each result first;
don't narrate every step.

Run `bash <skill folder>/scripts/checkup.sh`. It answers the first three:

1. **Course folder linked to your GitHub repo** — `CHECK1=pass`. If it failed,
   use the matching fix from `references/troubleshooting.md`:
   `inside-subfolder` and `not-a-repo` → "Wrong folder";
   `linked-to-template` → "Linked to the course template"; `not-linked`,
   `linked-elsewhere`, `someone-elses-repo` → "Linked to the wrong repo";
   `git-missing` → paste the course setup prompt again (the one-line prompt
   from their pre-class materials).
2. **Your repo is Public** — `CHECK_PUBLIC=pass`. If `fail:private`, say:
   "Your repo on GitHub is set to Private, so your instructor can't see your
   work. Can I switch it back to Public?" On yes, run
   `bash <skill folder>/scripts/checkup.sh make-public`. `RESULT=public`
   passes; tell them it's Public again. If `fail:cannot-check`, check 1 or 3
   failed; fix that first.
3. **Signed in to GitHub** — `CHECK2=pass`. If `gh-missing` or
   `not-signed-in`, the fix is: paste the course setup prompt again (the
   one-line prompt from their pre-class materials; troubleshooting,
   "GitHub tool missing or not signed in"). If `git-not-connected`, the
   student is signed in but this folder's git isn't using that sign-in: use
   the repair in troubleshooting, "Signed in, but git isn't using the
   sign-in".

If check 1 or 3 fails, still do checks 4 and 5, but skip check 6 (saving can't
work yet) and mark it ✗ with "fix the checks above first".

**Check 4. Marlow case files are there.** Run `test -f marlow/engagement.md && test -f marlow/cast.md && echo yes`
from the course folder. It passes if it prints `yes`. If it fails, the student's copy was made without the
template files: go to troubleshooting, "Repo created before the template files".

**Check 5. Python 3 is installed.** Run `python3 --version` (on Windows, if that fails, run `python --version`). It passes if it prints a version that starts with `Python 3`. If it fails, tell the student to install Python 3 from python.org/downloads (on Windows, tick "Add python.exe to PATH"), then quit and reopen the Claude app and type: check my setup. Python is needed from Module 4, so this check does not stop the saving check.

**Check 6. Saving works.** Only if checks 1 and 3 passed:

1. `bash <skill folder>/scripts/checkup.sh record <4> <5>`, where `<4>` and `<5>` are `pass` or `fail`. This writes `setup/setup-complete.md` with the
   username, date, Mac or Windows, the setup prompt version, and each check's
   result, including whether the repo is Public (it checks that again
   itself). Don't add anything else to that file: no email, computer name or
   paths.
2. `bash <skill folder>/scripts/save.sh "Setup complete" setup/setup-complete.md`.
   `RESULT=saved` is what you want. For anything else, see "save my work"
   below.
3. `bash <skill folder>/scripts/checkup.sh confirm`. `CONFIRMED=yes` passes;
   give the student the `LINK`.

**Finish** with the checklist, one line per check, ✓ or ✗:

```
✓ Course folder linked to your GitHub repo
✓ Your repo is Public
✓ Signed in to GitHub
✓ Marlow case files are in the folder
✓ Python 3 is installed
✓ Saving works: <link>
```

If the checkup said `OLD_FOLDER=yes`, the student has earlier work in
`marlow-dossier-old`: offer to copy it in (troubleshooting,
"Linked to the course template").

- All ✓: "You're all set. You're ready for Module 1."
- Any ✗: give the fix for the first ✗ in one or two plain sentences. If the
  fix doesn't work, tell them to post in their course Slack channel: which
  check failed, the exact error message, and whether they're on a Mac or
  Windows (`OS` from the checkup).

## "save my work"

The end-of-module routine. Full steps, and what to do when saving is refused,
are in `references/saving-work.md`. In short:

1. The student's request is their yes: start right away, with at most one
   plain sentence such as "Saving your work to GitHub now."
2. `bash <skill folder>/scripts/checkup.sh`. If check 1 or 3 fails, fix that
   first (the save would go nowhere). If the repo is Private, offer to switch
   it back to Public (check 2).
3. Pick a short plain message from what changed, like "Module 2 work".
4. `bash <skill folder>/scripts/save.sh "<message>"`.
5. `RESULT=saved`: tell them their work is saved to GitHub and give the link
   `https://github.com/<GH_USER>/marlow-dossier`.
   `COMMITTED=nothing-new` with `RESULT=saved` means everything was already
   saved; say so.
   Anything else: follow `references/saving-work.md`.

## Problems described in plain words

Match the symptom to `references/troubleshooting.md` and follow it. Run
`scripts/checkup.sh` first when you're not sure what's wrong. If the student
hasn't set up yet at all, see `references/first-time-setup.md`.
