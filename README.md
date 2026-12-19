# archon-issue-check

A light skill for Claude Code and other agents. `/archon-issue-check <issue>` checks a GitHub issue
before it is ordered or built. It works only from the issue (its title, body and comments) and
the code on the default branch, and reports only what would send a build the wrong way:

- the title or body says one thing, and a later comment decided another;
- an acceptance line that cannot be met, or can only be checked after merge;
- a claim about the code that the code no longer bears out.

Each finding cites its source: a comment, a quoted line of the body, or a line of code at a
commit. Nothing comes from memory. An issue with no findings is the normal result.

It proposes the smallest edits to the body and always presents an **Approve / Request changes**
review, even when there are no findings. In Claude Code this uses its native interactive question
UI. Requesting changes requires a comment; the skill revises the review and asks for approval
again without writing to GitHub. Only explicit approval permits the proposed edits. An edited body
starts with a note that it is the reference and names each comment it already includes, so a
reader who sees the comments after the body, with no dates, does not take them as newer.

```bash
npx skills add g15ecb/archon-issue-check -g -a claude-code -y
```

It was shaped by what [Archon](https://github.com/dynamous-community/archon-software-factory)'s
software factory reads from an ordered issue: the title, the body and every comment, as they are
when ordered. It is not part of Archon.
