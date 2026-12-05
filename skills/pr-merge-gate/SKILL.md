---
name: pr-merge-gate
description: >-
  Use when deciding whether a pull request may be merged, including your own
  PRs and PRs opened by teammate bots.
---
# PR merge gate

Merging to production needs the owner's yes (or a standing OK written in `agency-profile.md` for a named repo and change type). This skill is the go/no-go check before asking.

1. Read checks and status: `gh pr checks <n> --repo <owner/repo>` and `gh pr view <n> --json mergeable,reviewDecision,statusCheckRollup` (or your source-control connector).
2. Go only when every required check is present and green and the preview deploy built. Missing, pending, skipped, cancelled or unreadable = fail. Wait or fix.
3. The PR is small and matches its description: no secrets, no unrelated files, no migrations that drop or rewrite data.
4. Open the preview and check the changed pages on mobile (`ui-sweep`).
5. Don't touch other bots' branches, release tags or in-flight PRs without coordinating.
6. After the yes: squash-merge, confirm the production deploy succeeded, smoke-test the changed page live.
7. If any step fails twice, stop and report the PR number and failing check.
Never deploy to production from a local folder; production only through a merged PR.
