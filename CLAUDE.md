# Link4UE

Ableton Link + Link Audio integration for Unreal Engine: shared tempo/beat/phase, transport (start/stop) sync, and real-time audio channel streaming across Link peers on the local network.

Git-managed (independent repo). Use `git`, not `p4`. Contains Ableton Link as a submodule (which itself nests ASIO) — initialize with `--recursive`; do NOT modify the submodule. GPLv2+ licensed. Local commits on your own feature branch are allowed. Pushing a feature branch and opening a PR need no approval (the pre-push hook refuses `main`, force pushes and branch deletion, and requires a passing verify stamp). `main` moves only through a PR merged by the merge gate, or by the owner; a PR that moves the submodule pin or changes `.gitmodules` is always the owner's (gate exit 5), and so is one that deletes files (by rule: the gate does not detect it). Landing procedure: root `CLAUDE.md`, "Landing a change".

## Notes
- Modules: `Link4UE`, `Link4UEEditor`.
- Settings live on `ULink4UESubsystem` (Engine Subsystem) as `UPROPERTY(Config)`, stored per-user in `EditorPerProjectUserSettings.ini` (not version-controlled). Blueprint mutators apply at runtime but do not persist unless `SaveConfig()` is called.
- `SetTempo`/`SetQuantum`/`SetIsPlaying`/`RequestBeatAtTime` are session-only (not persisted).

## Documentation
Read [`Docs/INDEX.md`](Docs/INDEX.md) before non-trivial work. Decisions (immutable): `Docs/decisions/`. This repo follows the project doc-system convention.
