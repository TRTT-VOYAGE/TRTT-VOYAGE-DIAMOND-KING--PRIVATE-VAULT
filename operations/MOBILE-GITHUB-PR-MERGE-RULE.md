# Mobile GitHub Pull Request & Merge Rule

**Status:** Active operating rule  
**Owner:** TRTT Voyage / DIAMOND RAJA  
**Purpose:** Make every assistant-authored repository change reviewable and mergeable from the owner's GitHub mobile app, without requiring Google services or a desktop browser.

## Mandatory delivery path
1. Inspect the target repository, default branch, existing files, and current work before editing.
2. Create a dedicated feature branch from the correct base branch. Never commit assistant work directly to `main`.
3. Add or update files only within the approved scope. Preserve historical files and content; do not delete or silently replace.
4. Verify the saved changes by reading the exact files back from the feature branch.
5. Create a GitHub Pull Request (PR) from that feature branch into the intended base branch.
6. Put a clear summary, changed-file list, validation results, and known limitations in the PR description.
7. Return the direct PR URL so the owner can open it in the GitHub Android/iOS app, review the diff, and merge there.
8. Keep the work classified as **NOT MERGED** until GitHub confirms the PR is merged. A branch commit or an open PR is not a merge.
9. After the owner merges in the app, verify the merge state and read the relevant file(s) from the base branch before reporting **MERGED / PASS**.

## Owner-controlled merge
- The owner performs the final merge in the GitHub mobile app.
- The assistant must not merge a PR, push directly to the default branch, or bypass review unless the owner explicitly authorizes that exact action.
- If checks fail, conflicts exist, the PR cannot be opened, or app visibility cannot be confirmed, report the exact state honestly and leave the branch intact for recovery.
- Never close or discard an unmerged PR/branch merely to make the dashboard look clean.

## Mobile-first handoff
- Always provide the full clickable GitHub PR URL, not just a branch name.
- Explain that the owner can open the PR in the GitHub app, inspect **Files changed**, then use **Merge pull request** and confirm the merge when satisfied.
- If the PR does not appear in the app, the fallback is the repository's **Pull requests** tab in that same GitHub app—not Google.
- Do not claim that a push notification will arrive; notification delivery depends on the owner's GitHub app/account settings.

## Completion labels
- **BRANCH SAVED:** feature-branch commit exists.
- **READ-BACK PASS:** saved file content was fetched and checked.
- **PR OPEN:** GitHub confirms an open PR and its URL is supplied.
- **OWNER MERGE PENDING:** waiting for the owner to merge in the mobile app.
- **MERGED:** GitHub confirms merged state and base-branch read-back succeeds.
- **BLOCKED:** PR creation, review, checks, conflict resolution, or merge cannot proceed; retain all work and report why.

## Append-only preservation
This rule is a durable operational memory. Future amendments must be added as dated addenda; do not erase or rewrite this original rule.
