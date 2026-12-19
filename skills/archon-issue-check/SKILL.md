---
name: archon-issue-check
description: "Check a GitHub issue before it is ordered or built: find where its body and later comments disagree, acceptance lines that cannot be met or checked, and claims the code no longer bears out, each with its source, and propose the smallest edits."
argument-hint: "<issue number or URL>"
disable-model-invocation: true
---

# Archon issue check

The user's issues are already grounded: reproducers, measurements and decisions, in the
body and the comments. Those are your only sources besides the code. Do not restyle the
issue or re-argue it. Find only what would make whoever builds the issue build the wrong
thing or be unable to show it is done, and propose the smallest fix.

## Rules

- **Cite everything.** Each finding names its source: a comment's link, a quoted line of the
  body, a GitHub link to a line at a commit, or a command and what it printed. Nothing from
  memory or general knowledge. What you cannot cite, leave out, however likely it seems.
- **Report only what changes the outcome.** A finding is one of:
  1. **Contradiction:** the title or body says one thing and a later comment decided
     another, so it would mislead.
  2. **Can't be met or checked:** an acceptance line that the sources show is impossible, or
     that can only be checked after merge.
  3. **Out of date:** a claim the code at `origin/<default branch>` contradicts.
- **Not findings:** wording, headings, structure, roles or names, how sure a claim is,
  anything missing that the issue does not need, and questions whose answer would not
  change what gets built. Trust the user's evidence; do not re-run or re-check it.
- **Few is normal.** An issue with no findings is the expected result. Say so in one line.

## Steps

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
4. Ask about a finding only when its fix is the user's choice. Ask about all of them at once.
   Resolve those choices and show the final findings and proposed edits before requesting
   approval. Always run the review gate below, even when there are no findings or edits.
5. Write nothing to GitHub until the user explicitly approves the current review. If there
   are no edits, end after approval without writing anything. Otherwise edit their own issue's body
   (`gh issue edit <n> --body-file <file>`), changing only the agreed lines. At its top,
   replacing any earlier such note, put this note, with a line for every comment so far
   (`gh api repos/<owner>/<repo>/issues/<n>/comments` gives each one's author, time and
   link):

   ```
   > **This description is the reference.** It already includes the first <N> comments
   > below, so where they differ, this description holds:
   > - <login>, <YYYY-MM-DD HH:MM> UTC ([comment](<link>))
   >
   > Comments after these are newer than this description.
   ```

   A reader may see the comments after the body with no dates, so without the note they
   look newer than the edit. On someone else's issue, post the edits as one comment
   instead.

## Required review gate

In Claude Code, call the native `AskUserQuestion` tool after presenting the review whenever
it is available. Do not substitute a prose question, a Bash permission prompt, or a statement
that you are waiting for approval when you can invoke the native tool. Use a single-select question with these options:

```json
{
  "questions": [
    {
      "question": "Do you approve this issue review?",
      "header": "Review",
      "multiSelect": false,
      "options": [
        {
          "label": "Approve",
          "description": "Accept the review and apply only the edits shown, if any."
        },
        {
          "label": "Request changes",
          "description": "Reject this review and provide a comment explaining what needs to change."
        }
      ]
    }
  ]
}
```

- **Approve:** proceed to step 5. Approval covers only the review and edits just shown.
- **Request changes:** obtain a non-blank comment from the user before treating the rejection
  as complete. If the user has already supplied their comment in the answer, use it.
  Otherwise immediately ask for it as free text and wait. Do not invent a comment or
  accept an empty reply or the option label alone as a comment.
- Use the comment as review feedback, not as a GitHub issue comment. Keep the issue
  unchanged. Address the feedback using the same evidence rules, show the revised review
  and proposed edits (or explain why no change is warranted), then present the same review
  gate again. Repeat until explicitly approved or the user abandons the review.
- Treat an ambiguous answer, dismissal, interruption or unanswered prompt as no approval;
  make no GitHub writes. Never carry approval over to a revised proposal.
- On other agents, use their native single-select user-input UI with the same choices when
  available. On any agent (including non-interactive Claude Code), if no interactive question
  tool is available, explicitly present both choices
  in text and wait for the user's reply; still require a comment for rejection and explicit
  approval before any write. Never silently skip the gate.
