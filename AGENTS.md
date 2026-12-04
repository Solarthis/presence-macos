# Presence (macOS)

`bash verify.sh` is the gate (build, Checks, and grep gates for layer purity, auth/login boundaries, timing isolation, zero deps, no networking, no stored credentials). Architecture: docs/architecture.md.

- Not a login replacement: never call it "Face ID for Mac"; restore only through LocalAuthentication.
- GPT stays outside the trust boundary: compiled policies are untrusted input to validation plus human approval.
- Fail safe: every protective state has an escape and never persists; kill -9 must recover.
- No fakery: a feature counts only when run and observed; never self-mark a human checklist item.
- Agents never click TCC dialogs, do Touch ID, film, or submit; those are human steps (CHECKPOINT_1.md).
- Live `codex exec` calls are capped and logged in logs/live-calls.log; checks use committed fixtures.
- Decided, do not reopen: Flow E uses the Codex compiler (docs/flow-e-mode.md); app hiding is cut.
