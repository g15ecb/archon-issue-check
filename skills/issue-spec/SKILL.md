---
name: issue-spec
description: "Turn the conversation, a GitHub issue and its comments into one issue that an agent, or a software factory such as Archon, can build from without asking: the outcome, evidence, what must hold, acceptance, decisions and scope. Shows the draft, and writes to GitHub only on approval."
argument-hint: "[issue number or URL; none to file a new issue]"
disable-model-invocation: true
---

# Issue spec

Write the issue that whoever builds this will work from: a person, an agent, or a factory
that orders the issue and then triages, splits, plans, builds and checks it by itself. Do not
interview the user. Synthesise what the conversation, the issue, its comments and the
code already say, and ask only about a contradiction you cannot settle.

The issue says **what** and **why**, and how anyone can tell it is done. It never says
**how**: whoever builds it reads the code, weighs the ways to build it and chooses. A design
in the issue steers that choice before anyone has read the code, and a factory's checks
then hold the change to it.

## Steps

### 1. Gather

1. `gh repo view --json nameWithOwner,url` for the repository. Run `gh` from the project's
   checkout.
2. Read the project's own rules for issues: the parts of `CONTRIBUTING.md`, `CLAUDE.md` and
   `AGENTS.md` that say how to raise or write one. Where they name a section or a
   wording (such as "Expected outcome"), use theirs.
3. **With an issue:** `gh issue view <n> --comments`, and
   `gh issue view <n> --json title,body,author,labels,comments,url`. Read every comment: what
   was found or decided after the description is often only there. Then read what the issue
   links to: other issues and pull requests, documents and IDs it cites (grep the repository
   for them), and code at the commit it names.
4. **Without one:** search the open issues for this work with two or three wordings
   (`gh issue list --state open --search "<words>"`), and read the likely matches with
   their comments. When one already covers it, tell the user and work on that issue
   instead.
5. `gh label list` for the labels the repository has.

### 2. Reconcile

List every claim from the description, each comment (who, when) and the conversation:
each finding, measurement, decision, requirement and question. Then:

- Where two disagree, the later decision holds. Note which earlier text it replaces, so the
  issue can say so: whoever builds it reads the old text too.
- Mark how each claim is known: **measured** (by whom, at which commit), **read in the
  code** (file and line at a commit), **reported** (by whom), or **not checked**. Where
  a claim is cheap to check against the code at `HEAD`, check it and say so. Do not run
  long experiments, and never present a guess as a finding.
- A question the conversation settled is a decision now: record it with its reason.
- A contradiction you cannot settle from these sources is the one thing to ask the user
  about. Ask about all of them in one message.

### 3. Write

Use the outline below. Leave out a section only where it says so.

### 4. Check the draft

- Each acceptance line is a result someone else can check: a command, a reply, a count, a
  behaviour under stated conditions. "More reliable" is not one.
- It names no files to change, functions to add, design options, test approach or order
  of work. Code appears only as evidence of the problem, at a commit.
- It is one issue. A large piece of work stays whole: whoever builds it decides how to cut
  it. When the user wants a particular cut, write it under **Decided**.
- It is called a PRD only when it states a hypothesis (if we ship this, what changes), the
  signal that shows it, with the command that measures it, and the threshold, with the
  window it is judged over. Otherwise do not use the word.
- Every claim says how it is known.
- It reads as a normal issue for the project's people. Name no tool, factory, policy or
  agent process.
- It holds no secret, credential or private detail from the conversation.

### 5. Show it, then write it

Show the user the title, the label and the full text. Say where it will go: the issue's
body, a comment, or a new issue (below). Write nothing to GitHub until they agree.

- **An issue the user opened** (its author is `gh api user --jq .login`): replace the body
  with `gh issue edit <n> --body-file <file>`, and the title when it changed. GitHub keeps
  the earlier body in its edit history.
- **Someone else's issue:** post the spec as a comment whose first line is
  `<!-- issue-spec -->`. When the user already has a comment starting with that marker on
  the issue, update it instead (`gh api` on `issues/comments/<id>`). Do not change
  their title or body.
- **No issue:** `gh issue create --title <title> --body-file <file>`.

Add one type label that the repository already has (for example `bug`, `enhancement`,
`documentation` or `testing`). Do not create a label without asking. Never add a label that
starts work or orders the issue, such as `factory`, and do not order it yourself: the
user orders it when it is ready. A factory reads the issue as it is when ordered, so
changes after that reach no stage. Give the user the URL.

## Outline

**Title:** the outcome, in the project's style ("Stop the importer dropping rows with an
empty date"), not the task ("Investigate the importer").

**Outcome wanted.** Who or what gets what, and how they will notice. Name whoever it is
for: a client, an operator, another component. Whoever builds it has to show the outcome
reaches them, not only that tests pass.

**Problem.** What happens today, against what should. Then the evidence, each item marked
with how it is known:

- To reproduce: the commit, the setup, the steps or a script, what was expected and what
  happened. Whoever builds it runs this first.
- What was not reproduced, what was tried, and what points to it anyway.

**Why it matters.** Who it costs, how often, how badly. Cite the requirement, document or
user report it rests on.

**What must hold.** The rules the result must keep, including under failure: invariants,
compatibility, limits, and properties already agreed for a model or protocol. Only what
the sources say: do not invent properties. When the project requires something before
code (a model, a measurement), name what exists and what was agreed.

**Expected outcome.** A checklist of acceptance lines, each checkable by someone else. Each
line follows from the outcome or from what must hold.

**Decided.** Each decision already made, why, and who made it or where (a comment, a
meeting, this conversation). A decision written here is not asked again. Leave this
section out when nothing was decided.

**Not in this item.** What it deliberately leaves alone: next to it, tempting to fix in the
same change, or split off to another issue (link it). Whoever builds it leaves these, and
a check reports them as noticed, not as missing.

**Open questions.** Each question still open, and what its answer would change. Leave the
section out when none is open: an open question means the issue is not ready, and
whoever builds it will stop to ask.

**Builds on.** Issues that must land first, when they are known (`Depends on #42`), and
the links that give context: issues, pull requests, documents, requirement IDs.

**Supersedes.** On an issue with history: which parts of the earlier description or
comments this replaces, linked, in one line each. Leave it out on a new issue.
