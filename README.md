# issue-spec

A light skill for Claude Code and other agents. `/issue-spec #n` checks an issue before it is
ordered or built, and reports only what would send a build the wrong way: where the body and
later comments disagree, acceptance lines that cannot be met or checked, and claims the code
no longer bears out. Each finding cites its source, and it proposes the smallest edits. With no
issue, `/issue-spec` writes one from the conversation in the project's own format.

It writes to GitHub only when you agree.

```bash
npx skills add g15ecb/issue-spec -g -a claude-code -y
```

It was shaped by what [Archon](https://github.com/dynamous-community/archon-software-factory)'s
software factory reads from an ordered issue: the body and every comment, as they are when ordered.
