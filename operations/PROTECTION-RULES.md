# Private Project Protection Rules

## Immutable and protected assets
- Treat `diamond-king-v7-final.html` as an immutable reference file. Never edit, overwrite, rename, move, delete, or publish over it.
- Preserve historical master documents and prior command records. Add a new version or dated addendum instead of replacing history.
- The active TRTT master work order is `docs/trtt-voyage-diamond/DR-TRTT-MASTER-004-DIAMOND-RAJA-MASTER-WORK-ORDER.md` on the designated feature branch. Older master versions remain historical records.

## Approval gates
Explicit owner approval is required before:
- Merging any change into Main.
- Publishing a Blogger post live.
- Deploying to production.
- Changing DNS, domain routing, account permissions, repository visibility, or security settings.
- Replacing an existing theme or production asset.

## Secret handling
Never store or request:
- SSH/GPG private keys
- Passphrases, passwords, API tokens, OAuth tokens, recovery codes, cookies, or session credentials

Public keys may be documented only when there is a clear operational need. Keep private keys on the user's device.

## Safe development
- Inspect the target branch and existing file before any edit.
- Work on a feature branch.
- Prefer additive new files and append-only logs.
- Never run destructive commands or delete repository assets.
- Do not claim a write, test, backup, or deployment succeeded without a returned result and a verification read-back.

## Incident response
If an unexpected file, branch, or permission state is found, stop before modifying it. Record the observed state and request owner direction for the protected action.
