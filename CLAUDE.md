# CLAUDE.md

## Keeping in sync with GitHub (read this first, every session)

Scott builds this project from two places: Claude Code online (which works directly on GitHub) and Claude Code on his Mac. **GitHub `main` is the one true copy.** Work left only on the Mac gets lost or goes out of date.

**At the start of every session on the Mac**
1. Run `git status` and `git pull --ff-only` before changing anything.
2. If the pull fails, or there are local changes that aren't committed, stop and explain the situation to Scott in plain English before doing anything else.

**At the end of every session, or after each finished piece of work**
1. Commit with a clear, plain-English message.
2. Run `git push` so the work is on GitHub. Never finish with work that's only on the Mac.
3. Pushing to `main` usually triggers a live deploy on Vercel, so tell Scott that before you push.

**Always**
- Never commit secrets (`.env` files, API keys, passwords).
- Explain things to Scott in plain English, one step at a time.
