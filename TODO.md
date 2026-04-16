# PLFM_RADAR Migration TODO

## Status: In Progress

### Plan Steps:
- [x] Step 1: Create full backup mirror clone in ../PLFM_RADAR_backup
- [x] Step 2: Setup Python virtual environment (skipped, global)
- [x] Step 3: Activate venv and install git-filter-repo (already installed)

- [ ] Step 2: Setup Python virtual environment (python -m venv venv)
- [ ] Step 3: Activate venv and install git-filter-repo (pip install git-filter-repo)
- [x] Step 4: Create mailmap or env-filter for author rewrite (used filter-branch)
- [x] Step 5: Run git filter-branch --force to rewrite all authors (331/331 refs rewritten successfully!)
- [x] Step 6: Backup refs (refs.backup.txt created)
- [x] Step 7: Update remote origin to target repo with PAT
- [ ] Step 8: git checkout main; git pull (safe)
- [ ] Step 9: git push origin --force-with-lease --all
- [ ] Step 10: git push origin --force-with-lease --tags
- [ ] Step 11: Verify ls-remote origin matches branches
- [ ] Step 12: Test: clone target, check authors/dates

**Notes**: No file changes. Preserve dates/messages/branches.
