---
name: apply-customization-patch
description: Load when asked to apply, update, check, or revert this fork's customized Vibe TUI on the local machine — build the `customized` branch's Rust client (footer prompt-cache gauge, transcript page keys) and swap it into the installed uv-tool vibe via scripts/patch-vibe-rs.sh.
---

# Apply customization patch

The `customized` branch of this repo carries this fork's local patches (see
the repo-root AGENTS.md, "Customization branch").

## Fleet hosts (managed by the fai repo's `mistral-vibe` role)

Hosts in the fai repo's `mistral_vibe` group (m13, i9, m11) do NOT use this
manual flow: the role (~/git/fai, `coding-agents/mistral-vibe/`) deploys
`~/.vibe/bin/vibe-repatch.sh` with `~/.vibe/etc/vibe-patch.refs` +
`vibe-repatch.conf` (base `customized`, repo `~/open/mistral-vibe`, per-host
build worktree), and the launcher shim re-applies the patch after any
upstream `uv tool upgrade` wipes it. There the update path is the converge:
`./ansible/mistral-vibe.yaml --limit <host>` from ~/git/fai; `vibe-repatch.sh
--disable` / `--enable` pauses or resumes the automatic workflow; `--dry`
reports the decision. Do not run `patch-vibe-rs.sh` by hand on these hosts —
the repatch machinery owns the binary.

## Manual apply / update (machines outside the fleet)

`scripts/patch-vibe-rs.sh` builds that branch's `vibe/cli-rust` and swaps the
resulting `vibe-rs` binary over the installed uv-tool vibe's bundled binary,
keeping a verified stock backup (`vibe-rs.stock`) beside it.

## Apply / update

1. Find a checkout on `customized` — usually a Vibe worktree (`git worktree
   list`). The shared main checkout sits on `main`, and its worktree guard
   refuses branch switches, so pass the checkout explicitly:
   `VIBE_PATCH_SRC=<customized-checkout> bash scripts/patch-vibe-rs.sh customized`
   Run the script from any checkout that has it; `VIBE_PATCH_SRC` decides what
   gets built — it defaults to `~/git/mistral-vibe`, which is on `main` and
   cannot switch branches.
2. Wait for the release build (the first build takes a few minutes; later
   builds are incremental). The script is idempotent: it no-ops when the
   installed binary already matches the build.
3. Restart the TUI: exit and `vibe --continue`. Running sessions keep the old
   binary until restarted.

## Check / revert

- `bash scripts/patch-vibe-rs.sh --check` — show the installed binary, its
  sha256 marker and the stock backup; changes nothing.
- `bash scripts/patch-vibe-rs.sh --revert` — restore the stock backup and
  remove the marker, then restart vibe.

## Gotchas

- Any uv tool upgrade or accepted `vibe update` restores the stock binary —
  re-run the patch afterwards (manual flow), or let the launcher shim's
  repatch kick handle it (fleet flow).
- The script replaces only the binary inside the uv tool's `vibe/_bin`
  directory; it never touches `~/.vibe` config or sessions.
- After new customization commits land on `customized`, re-run the same
  command (manual) or the converge (fleet) to rebuild and swap them in.
