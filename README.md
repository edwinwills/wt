# wt

Git worktree helper. Creates sibling worktrees (`<repo>-<feature>`) and cleans up old ones.

```bash
wt <feature-name> [-d]        # create ../<repo>-<feature-name> on branch emw/<feature-name>, then open Claude Code
wt rm <feature-name>          # remove the worktree, optionally delete its branch
wt cleanup [days] [-y]        # remove worktrees whose last commit is older than N days (default 7)
wt cleanup -r|--recent [-y]   # remove everything but the last 3 days
```

With `-d` / `--deps`, new worktrees get their `node_modules` as APFS copy-on-write clones of the current checkout's (`cp -c`), followed by `yarn install`, so they share disk blocks until files change. macOS only.

## Install

```bash
alias wt="~/code/wt/worktree"
```
