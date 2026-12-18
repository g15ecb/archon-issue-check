---
name: issue-spec
description: "Check a GitHub issue before it is ordered or built: find where its body and later comments disagree, acceptance lines that cannot be met or checked, and claims the code no longer bears out, each with its source, and propose the smallest edits. Without an issue, write one from the conversation in the project's own format."
argument-hint: "[issue number or URL; none to write a new issue from the conversation]"
disable-model-invocation: true
---

# Issue spec

The user's issues are already grounded: reproducers, measurements and decisions from a
conversation. Do not restyle them or re-argue them. Find only what would make whoever builds
the issue build the wrong thing or be unable to show it is done, and propose the smallest
fix.

## Rules

- **Cite everything.** Each finding names its source: a comment's link, a quoted line of the
  body, a GitHub link to a line at a commit, or a command and what it printed. Nothing from
  memory or general knowledge. What you cannot cite, leave out, however likely it seems.
- **Report only what changes the outcome.** A finding is one of:
  1. **Contradiction:** the body says one thing and a later comment or the conversation
     decided another, so the body would mislead.
  2. **Can't be met or checked:** an acceptance line that the sources show is impossible, or
     that can only be checked after merge.
  3. **Out of date:** a claim the code at `origin/<default branch>` contradicts.
- **Not findings:** wording, headings, structure, roles or names, how sure a claim is,
  anything missing that the issue does not need, and questions whose answer would not
  change what gets built. Trust the user's evidence; do not re-run or re-check it.
- **Few is normal.** An issue with no findings is the expected result. Say so in one line.

## With an issue

1. From the project's checkout: `gh issue view <n> --json title,body,author,comments,url`,
   and `git fetch`. Read the body and every comment. Follow a link only when a finding
   depends on it.
2. Check claims about the code against `origin/<default branch>` with `git show` or
   `git grep`: the body's, and any you carry into the body from a comment. Only where a
   claim is cheap to check and would matter if wrong.
3. Report the findings, each in two or three lines: what, the source, and the edit. Then the
   proposed edits to the body, as the lines that change, before and after. The usual fix is
   to the acceptance lines, since they are what the work is held to: change one to match a
   later decision, or add one for work a decision added. Edit other text only where it would
   mislead the build; leave stale history alone.
4. Ask about a finding only when its fix is the user's choice. Ask about all of them at once,
   and end by asking whether to apply the edits.
5. Write nothing to GitHub until the user agrees. Then edit their own issue's body
   (`gh issue edit <n> --body-file <file>`), changing only the agreed lines. On someone
   else's issue, post the edits as one comment instead.

## Without an issue

Write the issue from the conversation, in the format the project's `CONTRIBUTING.md` or
`CLAUDE.md` asks for, and in the style of the user's recent issues
(`gh issue list --author @me --limit 5`, then read one or two). Keep every reproducer and
measurement as the conversation produced it, with its commit. The issue says what and why,
and how to tell it is done. It leaves the design to whoever builds it, except where the
user decided it. Search the open issues for overlap first.

Show the draft, and create it (`gh issue create`) only when the user agrees. Add a type
label the repository already has. Never add a label that starts work, such as `factory`,
and do not order the issue.
