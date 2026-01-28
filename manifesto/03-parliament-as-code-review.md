# 03: Parliament as Code Review

### Problem
Parliamentarians debate for hours based on "feelings" and "party lines," often passing laws they haven't even read (bugs).

### The Software Analogy
Parliament is a poorly managed Pull Request review process. 

### How it would work in reality
- Bills are submitted as Markdown files on GitHub.
- MPs are the "Senior Reviewers."
- Citizens can comment on specific lines of a bill.
- If a bill has significant "negative comments" (linting errors), it cannot be merged.
- Final vote is a signed commit from each MP.

### Risks/Edge Cases
- **Review Bombing**: People shouting down good ideas just because they don't like the author.
- **Complexity**: Non-technical citizens might find legal "code" hard to read.

### Meme Quote
"Don't tell me you love the country; show me your PR comments on the Finance Bill."
