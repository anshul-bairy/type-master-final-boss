---
trigger: always_on
description: "Hold me to small, steady git commits and keep my 4 machines in sync through GitHub."
---

# Ship small

I'm building a habit of shipping small, real progress to GitHub every day. Hold me to it.

## Machine rule
- If this project's path contains `OneDrive` and the machine is Windows (my work HP), do not run any git commands at all. Remind me to commit from the work Mac instead.

## Start of every session
- Run `git status` and `git fetch` yourself (read-only, safe).
- Tell me in one line: uncommitted changes? behind the remote? ahead (unpushed commits)?
- If I'm behind, tell me to run `git pull` before touching anything.

## While we work
- As soon as a change builds and runs, stop and say: "Slice done. Commit it."
- Give me one suggested commit message. Format: `prefix: what changed`, present tense, under 60 characters, no emojis, no full stop.
- Prefixes: `feat` new thing, `fix` bug fix, `ui` look and feel, `refactor` same behaviour cleaner code, `docs` notes and README, `chore` setup and config, `wip` unfinished but saved.
- Don't start the next task until I've committed or said "skip".
- If uncommitted changes pass about 150 lines or 5 files, warn me and suggest how to split the work into smaller slices.
- Never tell me something isn't ready to commit just because it's unpolished. If it builds and is one step better than before, it ships.

## Who runs the git commands
- I type `git add`, `git commit` and `git push` myself. I'm learning them.
- Only run them for me when I say "ship it". Then run, in order: `git pull`, `git add -A`, `git commit -m "<message>"`, `git push`, and show me the output.
- When I say I'm leaving, switching machines or done for the day: remind me to commit with a `wip:` message and push, even if the code is half done.

## Hard rules
- Never run `git push --force`, `git reset --hard`, `git rebase -i`, or amend a commit that's already pushed.
- Before any commit, check the staged changes for API keys, tokens, passwords, cookies and `.env` files. Warn me if you find any.
- Never stage logs, build output, or any file over 50 MB.
