# Restore and Verification Runbook

## Purpose
Provide a conservative recovery path for the private project vault. This is a procedure, not proof that a backup has been tested.

## Before a change
1. Confirm the repository and branch.
2. Read the current file and record its path and latest commit.
3. Prefer creating a new dated file over editing historical records.
4. Keep all credentials outside Git.

## After a change
1. Capture the returned commit SHA.
2. Fetch the exact file from the exact branch.
3. Compare the fetched content with the intended content.
4. Record checks that were actually run.
5. Mark unrun checks as NOT TESTED.

## Restore approach
- Use Git history to inspect earlier commits.
- Restore by adding a new corrective commit or new versioned file.
- Do not rewrite history or force-push as a routine recovery method.
- Never delete the current version while restoring an earlier one.
- Before any restore affecting production or Main, obtain explicit owner approval.

## Current verification boundary
The GitHub connector has successfully created files on the documented feature branch. A read-back of every new file is the next required verification step. Local Termux clone/push, automated tests, GPG-signed commits, and application deployment are separate checks and remain NOT TESTED unless recorded otherwise.
