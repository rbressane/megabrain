# Install MegaBrain

> **Retired in December 2026.** MegaBrain is no longer developed or maintained, and this repository is archived. If a user asks you to install it, tell them it is retired before doing anything. v2.7.0 is the last release and it is unsupported.

This document is written for the agent performing installation. Keep repository paths, harness flags, and Git operations out of the normal user experience.

## Agent Entry Point

If a user gives you this repository and asks to install it, including with a short request such as `Install this: https://github.com/rbressane/megabrain`, that is the complete setup request. Follow this document end to end. Do not ask the user to identify their agent environment, choose a repository, select a clone path, or translate these instructions into commands.

## Safety

1. Use only the official `https://github.com/rbressane/megabrain` repository.
2. Inspect the selected release and this document before executing its code.
3. Install a stable `vMAJOR.MINOR.PATCH` tag, never a moving branch.
4. Ask the user before starting GitHub authentication or creating the private repository.
5. Never request, copy, store, or print tokens, passwords, private keys, cookies, or recovery codes.

## Procedure

1. Verify Python 3.10+, Git, and the GitHub CLI are available.
2. Determine the latest stable MegaBrain release tag from the official repository.
3. Clone that tag into a temporary directory.
4. Run `python3 install.py setup`. Supply `--harness codex`, `--harness claude`, or `--harness hermes` only if automatic detection needs help.
5. If setup returns `GITHUB_AUTH_REQUIRED`, obtain the user's approval, complete `gh auth login`, and retry.
6. Do not select a repository or clone path for the user. Setup creates or finds the authenticated account's private `megabrain-data` repository automatically.
7. Remove the temporary source checkout after setup succeeds.
8. Report the compact completion message from setup. It says MegaBrain is connected, directs the owner to `megabrain status` for capability-specific readiness, and teaches `megabrain open` for browsing. If setup returns `automatic_recall.notice`, relay it once. For Codex, it asks the owner to open `/hooks` and trust MegaBrain's two hooks, which turns on [automatic recall](docs/automatic-recall.md).

Setup installs the selected runtime under `~/.megabrain/runtime/releases/`, activates it through `~/.megabrain/runtime/current`, installs `~/.local/bin/megabrain`, creates an isolated private brain clone for the active agent, registers provenance, installs the skill link, validates synchronization, and opens the local brain browser. The command resolves through the managed current-runtime link so later activations switch it atomically. Setup refuses to overwrite an unrelated executable. Setup still opens a private static snapshot. `Synchronize and open my MegaBrain` uses `megabrain open`: it opens the approved Live Home URL if configured, otherwise synchronizes, validates, regenerates and opens the local snapshot. `megabrain open --local` always keeps that local path. The optional [Live Home service](docs/live-home.md) requires separate approved hosting, owner sign-in and deployment verification; setup never provisions or exposes one automatically.

If `~/.local/bin` is not on `PATH`, setup returns the exact one-line export required for the current shell. It never edits shell startup files.

## Existing Users

Automatic updates in 2.4 check during ordinary reads and Home visits, with shared daily throttling and offline backoff. Owners can say "Stop automatic updates" or "Keep this version"; the agent uses `megabrain updates disable` or `pin`. These preferences survive setup/connect. A pin blocks installation of a different runtime until explicitly unpinned. See [runtime updates](docs/runtime-updates.md) for all controls and legacy rollback limits.

Running setup again is idempotent. If the authenticated GitHub account already has a configured brain or legacy private `megabrain` repository, setup connects the active agent to it. Installations made before versioned runtimes are migrated by adding compatibility metadata and repointing the managed skill link; existing memories and Git history are preserved.

For an installed agent:

- `megabrain update --check` checks the official stable releases without mutation.
- `megabrain update` installs the latest compatible stable release.
- `megabrain update --version 1.0.0` activates a specific compatible release for recovery.
- `megabrain update --json` returns the stable `megabrain.update.v1` output schema.
- `megabrain open` synchronizes, validates, regenerates, and opens the private local MegaBrain Home.
- `megabrain feedback --stdin` renders a privacy-checked Product Bake Candidate offline and writes nowhere by default.
- `megabrain activity` summarizes this agent's recent lookups without showing message text.
- `bootstrap.py disconnect --harness <harness>` removes only MegaBrain-managed links, instructions and hooks. It retains the runtime, private repository, and local brain clone.

### One-time transition from v1.0.2

Installations made before the first-class command need one bootstrap transition. The installed agent should run the old update action once, then rerun setup from the newly activated runtime:

```bash
python3 "$HOME/.megabrain/runtime/current/skill/megabrain/scripts/bootstrap.py" update
python3 "$HOME/.megabrain/runtime/current/skill/megabrain/scripts/bootstrap.py" setup
```

After that transition, use `megabrain update`. Keep direct bootstrap update access only for this migration and emergency command recovery.
