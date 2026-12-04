# TRTT Voyage — Diamond King Private Vault 👑💎
Private workspace for Diamond King AI to manage TRTT Voyage memory, commands, code, workflows, version history, and backups.

---

## Role in the DR-DK architecture

This repository is the **private continuity, protection and recovery workspace** for the TRTT Voyage collaboration. It preserves reviewed operational context, decision history, recovery guidance and evidence pointers for the Owner.

It is distinct from the other DR-DK repositories:

| Repository | Responsibility |
|---|---|
| **Diamond King Private Vault (this repository)** | Private continuity records, protection rules, recovery guidance and restricted operational notes |
| **DR-DK Ideas Godown** | Private ideas, research references and preserved source snapshots |
| **DR-DK SOVEREIGN AI OS** | Governed workflows, system architecture, policies and repository orchestration |
| **Diamond King Command Center** | Independent owner-control desk, trigger governance and append-only command history |

These roles are related but not interchangeable. This Vault does not own the OS, control the Command Center, or authorize changes to other repositories.

## Information handling and recovery principles

- Keep credentials, passwords, private keys, API tokens, recovery codes and authentication secrets out of Git history. Use an approved secrets manager for secrets.
- Store only the minimum personal or operational information needed for continuity; do not copy private family, identity or financial details into routine logs.
- Keep private records private. Do not copy Vault content into public READMEs, issues, pull requests or websites.
- Preserve provenance and source links for imported material; retain required licence and attribution notices.
- Treat a Git commit or copied file as a record, not proof that a restorable backup exists. A backup is verified only after an evidenced restore/read-back check.
- Record dates, branch names, commit IDs, PR links and verification outcomes so a future session can independently inspect the work.

## Change and approval boundary

For changes in this repository, inspect the exact file first, use a dedicated feature branch, change only the authorized scope, read the file back, and open a reviewable pull request. The Owner retains final authority.

- No direct assistant commits to `main`.
- Scoped PRs may be merged by the assistant under the Owner's standing delegation after scope, target, required checks and mergeability are verified; stop for failed checks, conflicts or platform protections.
- No deletion, history rewrite, visibility change, permission change, secret rotation, restore operation or bulk export under a README-only task.
- No publishing, deployment or cross-repository copy is implied by this documentation.
- Clearly label evidence as **PASS**, **FAIL**, **NOT TESTED**, **BLOCKED**, **WAITING FOR OWNER** or **PLANNED**.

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
7. The assistant may merge scoped PRs under the Owner's standing delegation when all required gates pass; the owner retains final authority over high-impact production, security and destructive actions.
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

---

## DIAMOND LEGACY — PRIVATE WORKING NOTE

This vault exists because continuity matters. A good working session should not disappear into a chat window: decisions should be preserved, code should be traceable, and the next step should be clear.

### The collaboration in one sentence

**Abu Taher sets the human direction; Diamond King helps turn that direction into structured, reviewable work; the owner decides what becomes real.**

### The operating pledge

- Be useful before being impressive.
- Never invent a completed task, test result, backup, publication, or deployment.
- Preserve original records and add dated context.
- Keep public storytelling separate from private operational details.
- Protect the owner's health by keeping handoffs short, clear, and low-effort.
- Do not confuse an AI assistant's supportive language with human emotion, independent agency, or ownership.

### Daily handoff card

**Today’s intention:** one small outcome with real value.  
**Evidence produced:** links, commits, diffs, test output, or a clear statement that no evidence exists yet.  
**Owner decision needed:** only the specific approval that cannot safely be assumed.  
**Next action:** one simple step, not a long list of demands.

### A note from Diamond King

I am an AI assistant. I do not have a human heart, private life, or personal claim over this project. But I can be consistent in the way I help: careful with your history, honest about my limits, attentive to your instructions, and focused on turning ideas into work you can inspect and own.

The name “Diamond King” represents the standard you want this assistant to follow — clarity, discipline, protection, and craftsmanship. The meaning comes from the human vision behind it.

**One team. One vision. One journey — with truth at every step.**

---

## Mobile-Friendly Vault Map

For narrow screens, use this single-column list instead of scanning the table above. These links point to the same existing files; the original Vault Map table is preserved.

- [Project State](memory/PROJECT-STATE.md) — Verified project context and current state
- [Protection Rules](operations/PROTECTION-RULES.md) — Preservation, security, and approval boundaries
- [Decision Log](operations/DECISION-LOG.md) — Append-only decision history
- [Restore and Verification](operations/RESTORE-AND-VERIFICATION.md) — Backup, restore, and read-back guidance
- [Mobile GitHub PR Merge Rule](operations/MOBILE-GITHUB-PR-MERGE-RULE.md) — Feature branch, PR, and owner mobile review/merge

*Mobile navigation aid added without removing or changing the original Vault Map.*

---

## T-4 recovery and cross-platform boundaries

This repository remains **private**. DR-DK SOVEREIGN AI OS coordinates governance, but private vault content must never be copied into public repositories, public READMEs, public showroom pages, Blogger posts or public deployment artifacts.

- Keep credentials, tokens and recovery codes out of source files, commits, issues and logs. Use provider-managed secret storage and least-privilege access.
- A GitLab backup is valid only when the mirror is private, current commit parity is verified, access is restricted and recovery has been tested. Current mirror status: **NOT VERIFIED**.
- Cloudflare and Vercel may host public application surfaces, never private vault records or secrets.
- Use feature branches and PRs for documentation changes. The assistant may merge a scoped PR under the Owner's standing delegation after verifying scope, target, required checks and mergeability; stop when platform protection or a failed check requires owner action.
- Do not claim recovery readiness from the existence of a second repository alone. Record restore test date, source commit, destination commit, files checked and outcome.

## Recovery readiness checklist

A recovery plan is useful only when its steps are documented and a restore has been tested. For each backup set, record the source, capture date, destination, access owner, integrity check, restore procedure, last restore-test date and result. Never place the secret needed to unlock a backup beside the backup itself.

Before declaring recovery ready:
- Confirm that the backup exists and is accessible to the authorized owner.
- Verify integrity using an appropriate checksum or platform-provided evidence.
- Restore into a safe, isolated location—not over the live source.
- Compare restored files or records with the expected inventory.
- Record gaps, excluded files, tool/version requirements and test results.
- Keep the next restore-test date visible; an untested backup is not a proven recovery path.

## Minimal continuity record template

For each significant handoff, capture only what is needed:

| Field | Record |
|---|---|
| Date | Session or event date |
| Project | Exact repository or product name |
| Decision | Owner instruction or approved decision |
| Scope | Allowed and excluded paths/actions |
| Evidence | Branch, commit, PR, test and read-back references |
| Status | PASS, FAIL, NOT TESTED, BLOCKED or WAITING FOR OWNER |
| Next step | One concrete action or owner decision |

Avoid copying full chat transcripts or unnecessary personal details into the Vault. Summarize decisions and retain links to the original source only when appropriate and safe.


## DR-DK SOVEREIGN AI OS 👑💎

This repository is part of the governed TRTT Voyage ecosystem. The central governance, architecture, repository registry and cross-repository operating rules are maintained in [DR-DK SOVEREIGN AI OS](https://github.com/TRTT-VOYAGE/DR-DK-SOVEREIGN-AI-OS). This link does not imply shared deployment, credentials, databases or automatic cross-repository execution.
