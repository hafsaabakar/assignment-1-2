# Assignment 1.2 Project

## Assignment 1.2

### Output of `git check-ignore .env.local`
```text
.env.local
```

### Output of `git status`
```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### Why `.env.local` should not be on GitHub
The `.env.local` file holds secret API keys, and if it is pushed to GitHub anyone can steal and misuse those keys or run up unexpected bills.
