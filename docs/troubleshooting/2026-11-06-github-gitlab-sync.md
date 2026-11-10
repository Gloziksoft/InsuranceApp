# GitHub → GitLab secondary repository

**Date:** 2026-11-06

## Configuration

- Primary: GitHub (`origin`)
- Secondary: GitLab (`gitlab`)
- Repository: `Gloziksoft/InsuranceApp`
- Branch: `main`

## Work performed

- Added GitLab as a second Git remote.
- Compared the remote histories:
  - GitHub `main`: `04f3cc1`
  - GitLab `main`: `cbaded02`
- Confirmed a shared history, but GitHub contained 134 additional commits and GitLab one additional commit.
- Inspected the GitLab-only commit. It contained only two blank lines added to `README.md`.
- GitLab protected branch rejected the force push.
- Temporarily enabled **Allowed to force push** in GitLab branch rules.
- Updated GitLab `main` to match GitHub using `--force-with-lease`.

## Final verification

Both remotes pointed to:

`04f3cc1a2e16f107c1a3697b7916160597c13653`

Only the local `main` branch was present.

## Routine synchronization

```bash
git push origin main
git push gitlab main
```

## Important

GitHub remains the primary repository. GitLab is a secondary copy of Git content. Issues, pull requests, comments, releases and attachments are not synchronized.

Keep GitLab branch protection enabled. Force push should only be enabled temporarily when necessary.
