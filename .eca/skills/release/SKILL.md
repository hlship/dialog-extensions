---
name: release
description: Cut a new release of dialog-extensions; verifies the default branch and milestone, finalizes CHANGES.md, commits, tags, pushes, then closes the milestone and creates the next one. Use when asked to release, cut a release, or ship a version.
---

# Release dialog-extensions

Invoking this skill is the user's explicit approval for the release commit, the tag, and the push described
below. Do not push anything else. Stop and report at the first failed or unexpected check; never
work around a failed check (no force pushes, no skipping hooks).

Pushing the `vX.Y.Z` tag triggers `.github/workflows/release.yml`, which packages the distribution
(`bb package`) and attaches the zip to the GitHub release.

## Conventions

- Tags are `v<version>`, e.g. `v0.9.0`.
- The default branch may be `master` or `main`; determine it, don't assume:
  `gh repo view --json defaultBranchRef,nameWithOwner`. Use `nameWithOwner` from this as `OWNER/REPO`
  (the git remote URL may be an old repository name that redirects).
- Use `gh api` for milestones (there is no `gh milestone` command).
- Dates in `CHANGES.md` look like `30 Apr 2026` (`date +"%-d %b %Y"`).
- Commit messages are concise conventional commits.

## Steps

### 1. Determine the version

Read the top heading of `CHANGES.md`; it should be `# <version> -- UNRELEASED`. That version is the
one being released. Also check that `lib/ext/version.dg` contains the same version. If the heading is not
`UNRELEASED` or the versions disagree, stop and report.

### 2. Ensure the default branch is up to date

- `git status --porcelain` must be clean. If not, stop and report (do not stash or discard).
- Must be on the default branch; if not, stop and ask the user (do not switch silently).
- `git fetch origin --tags`, then `git pull --ff-only`. Confirm `git rev-parse HEAD` equals
  `git rev-parse origin/<default-branch>` and that there are no unpushed commits.
- Confirm the tag `v<version>` doesn't already exist locally or on origin.

### 3. Check the milestone is ready to close

List milestones: `gh api 'repos/OWNER/REPO/milestones?state=open' --jq '.[]|[.number,.title,.open_issues,.closed_issues]|@tsv'`

- The current milestone is the open one whose title matches the version (e.g. `0.9.0`, `0.9`, or
  `v0.9.0`). If none or several plausibly match, ask the user which one.
- `open_issues` must be 0 (pull requests count as issues). If not, list the open ones
  (`gh issue list --milestone "<title>" --state open`, and likewise `gh pr list --search 'milestone:"<title>" is:open'`)
  and stop.
- Remember the milestone's `number`, `title`, and `html_url`; the link used in `CHANGES.md` is
  `https://github.com/OWNER/REPO/milestone/<number>?closed=1`.

### 4. Update CHANGES.md

Replace the heading `# <version> -- UNRELEASED` with:

```
# [<version>](https://github.com/OWNER/REPO/milestone/<number>?closed=1) -- <today's date, e.g. 31 Dec 2026>
```

Change only that line. Show the user the resulting diff.

### 5. Commit, tag, push

Ask the user to confirm before this step if anything in the steps above was surprising; otherwise proceed.

```
git add CHANGES.md
git commit -m "chore: release <version>"
git tag v<version>
git push origin <default-branch>
git push origin v<version>
```

Push the branch first, then the tag. If the branch push fails, don't push the tag.

### 6. Close the milestone and create the next one

- Close it: `gh api -X PATCH repos/OWNER/REPO/milestones/<number> -f state=closed`
- Ask the user (with the `eca__ask_user` tool) for the title of the next milestone. Suggest
  the likely candidates computed from the released version (e.g. for `0.9.0`: `0.9.1`, `0.10.0`, `1.0.0`),
  and allow a freeform answer.
- Create it: `gh api -X POST repos/OWNER/REPO/milestones -f title=<next>`

### 7. Report

Summarize: version released, commit and tag pushed, milestone closed (with link), next milestone created,
and a link to the workflow run (`gh run list --workflow release.yml --limit 1`) so the user can confirm the
distribution zip gets attached to the release. Remind the user that `CHANGES.md` and `lib/ext/version.dg`
do not yet have a section/version for the next release, if that is the case.
