# issue-spec

A skill for Claude Code and other agents. `/issue-spec [#n]` turns the conversation, a GitHub
issue and its comments into one issue that a person, an agent or a software factory such as
[Archon](https://github.com/dynamous-community/archon-software-factory) can build from without
asking: the outcome wanted, the problem and its evidence, why it matters, what must hold, the
expected outcome as checkable lines, what was decided, what is left out, and what is still open.

It says what and why, never how: the design, the split into pieces and the test approach are
left to whoever builds it. It shows the draft first and writes to GitHub only when you agree:
the body of your own issue, one marked comment on someone else's, or a new issue.

```bash
npx skills add g15ecb/issue-spec -g -a claude-code -y
```

The outline draws on [mattpocock/skills](https://github.com/mattpocock/skills)' `to-spec`
(MIT) and on what Archon's software factory reads from an ordered issue.
