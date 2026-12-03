---
name: peer-review
description: Reviews someone else's GitHub pull request interactively. Reads the PR, collects findings, then discusses each with the human and posts approved Conventional Comments. Use when the human asks to review a PR authored by someone else.
---

# Peer Review Skill

Review another person's pull request. Analyze alone first, then walk the human through findings one at a time, and post
only the comments the human approves.

Not to be confused with `external-review`, which addresses comments left on the human's own PR.


## When to use

The human supplies a PR number (resolved against the current directory's git repo) or a full PR URL and wants to review it.


## Workflow

### 1. Setup

- Read `~/.agents/instructions/github.md`, then confirm `gh auth status`.
- Resolve the PR: a number uses the current repo (`gh repo view`); a URL supplies its own owner/repo. Ask if ambiguous.
- Do not check out the branch or modify the working tree. Use `gh pr view`, `gh pr diff`, and
  `gh api` to read content. If full-file context is needed, fetch it at the head SHA via `gh api`
  (`repos/{owner}/{repo}/contents/{path}?ref={sha}`).
- Record `headRefOid` (head SHA); it is needed for posting inline comments.


### 2. Read the description and supporting docs

Read the title, body, linked issues, and any referenced docs (design docs, specs, ADRs, README changes). Note the stated
intent, scope, and acceptance criteria. Read existing review comments and discussion so you do not duplicate them.


### 3. Read each file

Go through every changed file (`gh pr view --json files`, `gh pr diff`). For each, read the diff and enough
surrounding code to judge it. Check against the stated intent: correctness, edge cases, error handling, security,
tests, naming, design, consistency with codebase conventions, docs. Skip generated and lockfile noise unless suspicious.

Collect findings as you go in a working list: file, line (in the head version), code excerpt, concern, severity, and a
proposed Conventional Comments label. Include genuine praise only when notable. Do not post anything yet.


### 4. Present the summary

Show a numbered list of findings: `#`, `file:line`, label, one-line summary. Also give a one-paragraph overall
impression of the PR. Then ask: "Would you like to start working through each finding?" Wait.


### 5. Work through findings, one at a time

For each finding:

1. **Present it**: file, line number, a code snippet for context, and a thorough but not verbose explanation of the
   concern.
2. **Ask** whether the human has thoughts. Discuss; answer clarifying questions, re-checking code as needed. Continue
   until the human indicates they are done. Update your view if they convince you.
3. **Propose a comment** rendered from `~/.agents/artifacts/peer-review-comment/template.md.j2`, shown in a blockquote,
   with target `file:line` (or "top-level"). Example:

   > **suggestion: reword this for clarity**
   >
   > This is too convoluted and difficult to reason about. Reword with simpler language and don't assume the reader has
   > the full context in mind already.
   >
   > _(Co-authored by an agent)_

4. **Revise** if the human asks for different wording; present the new draft. Repeat.
5. **On approval**, post it (see below), confirm success with the link, and move on.
6. **On rejection** of the finding, drop it without posting and move on.


### 6. Posting

Per `github.md`, post only the exact approved text at the exact approved target. Approval of a draft is approval to post
it; do not ask again.

Post each approved comment immediately, as the human requested, using an inline review comment:

```bash
gh api repos/{owner}/{repo}/pulls/{n}/comments \
  -f body="$BODY" -f commit_id="$HEAD_SHA" -f path="$PATH" \
  -F line=$LINE -f side=RIGHT
```

For multi-line ranges add `start_line` and `start_side`. For comments not tied to a diff line, use
`gh pr comment`. Write the body to a temp file and pass `-F body=@file` to preserve real newlines; verify the stored body
has no literal `\n`. If the line is not in the diff and the API rejects it, tell the human and offer a top-level comment
or a nearby line.

Never approve, request changes, or submit a review verdict; never resolve threads.


### 7. Finish

When findings are exhausted or the human stops, report: "The review is finished", with counts of posted, rejected, and
unaddressed findings, and links to posted comments. Leave the verdict (approve / request changes) to the human.


## Conventional Comments reference

Format: `label [decorations]: subject`, blank line, discussion.
Labels: `praise`, `nitpick`, `suggestion`, `issue`, `question`, `thought`, `chore`, `note`.
Decorations: `(blocking)`, `(non-blocking)`, `(if-minor)`.
Use `issue` for real problems, pairing with a `suggestion` where possible; use `question` when unsure rather than asserting.


## Safety rules

- Analysis only until the human approves a specific comment.
- Never modify the local working tree, push, approve, or resolve threads.
- Present one finding at a time; do not batch-post.
- Redact secrets in quoted code.
