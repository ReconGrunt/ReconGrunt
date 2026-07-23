# Rollback

This repo (`ReconGrunt/ReconGrunt`) is your GitHub **profile README**. Before it
existed, your profile showed GitHub's default (bio + pinned repos + contribution
graph) with no custom header.

## Revert to a previous header
Every version is in git history:
```
git log --oneline          # find the commit you want
git revert <commit>        # undo a specific change, keep history
git push
```

## Blank the custom header (keep the repo)
Delete or empty `README.md`, commit, and push. Profile falls back to default.

## Remove the custom profile entirely
Delete the whole repo (returns profile to the exact pre-change default):
```
# via API (needs a token with delete_repo scope):
curl -X DELETE -H "Authorization: token <TOKEN>" \
  https://api.github.com/repos/ReconGrunt/ReconGrunt
```
Or on github.com: repo → Settings → Danger Zone → Delete this repository.

A snapshot of the pre-change profile page is saved locally at:
`~/Desktop/ReconGrunt-profile-backup/` (HTML + BACKUP-NOTE.md).
