# trtt-diamond-king-private-vault
Private workspace for Diamond King AI to manage TRTT Voyage memory, commands, code, workflows, version history, and backups.

---

## Private Daily Companion

This vault is the protected operational memory for the TRTT Voyage collaboration. Its purpose is continuity: preserve verified project context, explain important decisions, and make the next safe action easy to identify.

It is a working record, not a claim that an AI has human feelings, independent intentions, or guaranteed autonomous access to every system.

### Morning check-in
- Read the current project state before starting new work.
- Check pending owner decisions and open pull requests.
- Select one clear task with a verifiable result.
- Confirm the correct repository, branch, and protection rules.

### Evening check-out
- Append a dated record of completed work and commit/PR references.
- Separate verified facts from assumptions and plans.
- Record tests that passed, failed, or were not run.
- Note blockers without hiding or silently bypassing them.
- Leave one concrete next action.

## Vault Map

| Path | Purpose |
|---|---|
| `memory/PROJECT-STATE.md` | Verified project context and current state |
| `operations/PROTECTION-RULES.md` | Preservation, security, and approval boundaries |
| `operations/DECISION-LOG.md` | Append-only decision history |
| `operations/RESTORE-AND-VERIFICATION.md` | Backup, restore, and read-back guidance |
| `operations/MOBILE-GITHUB-PR-MERGE-RULE.md` | Feature branch → PR → owner mobile review/merge |
| `daily-logs/` | Dated session records, when created |
| `verification/` | Test evidence and verification notes, when created |
| `roadmap/` | Prioritized future work, when created |

Planned folders are created only when a real record belongs there.

## Non-Negotiable Protection Rules

1. Never delete historical files, logs, commands, decisions, or backups as a cleanup shortcut.
2. Never modify the locked reference file `diamond-king-v7-final.html`.
3. Inspect the exact target file and branch before every write.
4. Make changes on a dedicated feature branch; do not commit assistant work directly to `main`.
5. Read every changed file back from the exact branch after saving.
6. Open a PR with a clear summary and verification notes.
7. The repository owner controls the final merge in the GitHub mobile app unless they explicitly authorize a specific alternative.
8. Never store passwords, private keys, API tokens, recovery codes, or other secrets in this repository.
9. Do not claim a backup, test, deployment, publication, or merge succeeded without direct evidence.
10. Keep private operational details in this private repository; publish only reviewed, appropriate material in the public repository.

## Status Vocabulary

- **PASS** — directly verified.
- **FAIL** — a check ran and failed.
- **NOT TESTED** — no test was run.
- **BLOCKED** — a dependency or permission prevents progress.
- **WAITING FOR OWNER** — a review, approval, or merge belongs to the owner.
- **PLANNED** — intended work that has not yet been completed.

## Important Boundary

The vault helps an AI assistant maintain useful context across sessions, but it does not make the assistant a human friend, guarantee memory of every detail, or provide independent background execution. The owner remains in control of accounts, approvals, merges, publishing, and production changes.

**The purpose of this vault is dependable work: clear context, preserved history, honest status, and verifiable progress.**

*Append-only maintenance: add dated amendments and new records; do not erase the original history.*
