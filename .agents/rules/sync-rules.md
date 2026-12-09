# Project Synchronization & Git Invariants

1. **Mandatory `PROJECT_DETAILS.md` Synchronization**:
   - Read `PROJECT_DETAILS.md` before planning or making code changes.
   - Whenever any code, schema, route, API, component, or configuration is modified, update `PROJECT_DETAILS.md` immediately in the same task (keep each doc under 10,000 characters).
2. **Mandatory Auto-Git Push**:
   - After completing any edit, stage (`git add -A`), commit (`git commit -m "<concise summary>"`), and push (`git push origin HEAD`) so `gami`, `ubuntu`, and the local Windows laptop stay synchronized.
3. **Shared Workspace Hygiene**:
   - Preserve group-writable permissions in `/srv/projects/` (`umask 0002`).
   - Close headless browsers cleanly and respect 1 GB RAM limits on Oracle VM.
