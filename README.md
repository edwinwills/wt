# wt

Git worktree helper. Creates sibling worktrees (`<repo>-<feature>`) and cleans up old ones.

```bash
wt <feature-name> [-d]        # create ../<repo>-<feature-name> on branch <username>-<feature-name>, then open Claude Code
wt rm <feature-name>          # remove the worktree, optionally delete its branch
wt cleanup [days] [-y]        # remove worktrees whose last commit is older than N days (default 7)
wt cleanup -r|--recent [-y]   # remove everything but the last 3 days
```

## What `wt <feature-name>` does

Run it from inside any git repo. It:

1. Creates a new branch `<username>-<feature-name>` from your current commit. The username is your GitHub login from `gh`, falling back to `git config github.user`, then your `git config user.name` lowercased with spaces removed.
2. Checks it out as a worktree in a sibling folder, `../<repo>-<feature-name>`, so your main checkout is untouched.
3. Opens Claude Code in that folder.

With `-d` / `--deps`, new worktrees get their `node_modules` as APFS copy-on-write clones of the current checkout's (`cp -c`), followed by `yarn install`, so they share disk blocks until files change. macOS only.

## Install

```bash
alias wt="~/code/wt/worktree"
```
