# Recovery Verification

A repository copy is not a verified backup by itself.

A restore check should record:
1. Source repository and commit SHA.
2. Destination and copy method.
3. File/tree count and integrity result.
4. Restore/read-back test outcome.
5. Missing, excluded or sensitive paths.
6. Date and responsible reviewer.

Do not claim successful recovery until the read-back/restore test passes.
