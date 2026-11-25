# Append-Only Decision Log

This log is append-only. Add new dated entries below; do not rewrite or remove earlier entries.

## 2026-11-25 — Repository architecture baseline
- Decision: Keep a public-safe handbook separate from a private operational vault.
- Public repository: `Cocvghuj/trttvoyage-diamond-king-chatgpt-6`.
- Private repository: `Cocvghuj/trtt-diamond-king-private-vault`.
- Reason: Reusable public documentation should not expose private project state, while operational memory and recovery notes should remain private.
- Decision: Build on feature branches, not Main.
- Public branch: `feature/diamond-king-command-center-v1`.
- Private branch: `feature/diamond-king-private-vault-v1`.
- Decision: GPG signing is optional and is not a blocker for repository work.
- Approval boundary: No Main merge, live publishing, production deployment, DNS change, or security/visibility change without explicit owner approval.
