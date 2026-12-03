# Peer Review Comment

A single review comment, written in Conventional Comments format, to be posted on someone else's pull request. Drafted
by the agent, refined with the human, and posted only after explicit approval.


## Template Variables

| Variable      | Description                                                                          |
| ------------- | ------------------------------------------------------------------------------------ |
| `label`       | Conventional Comments label: `praise`, `nitpick`, `suggestion`, `issue`, `question`, `thought`, `chore` |
| `decorations` | Optional, e.g. `non-blocking`, `blocking`, `if-minor`. Empty if none                 |
| `subject`     | One-line summary of the comment                                                      |
| `discussion`  | Body: reasoning, context, and (if applicable) concrete suggestion                    |


## Rules

- Header line is `**label (decorations): subject**`; omit the parentheses when there are no decorations.
- Keep the body concise, self-contained, and kind. Do not assume the reader shares your context.
- Code suggestions use fenced blocks (```suggestion blocks only for inline single-hunk replacements).
- The footer `(Co-authored by an agent)` is always present.
