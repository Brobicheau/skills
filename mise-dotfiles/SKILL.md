---
name: mise-dotfiles
description: Make changes to the user's dotfiles and machine setup, which are managed declaratively through ~/.config/mise (config.toml, per-profile config.*.toml, postinstall scripts, mise tasks, `mise dotfiles` tracking and sync, `mise bootstrap`). Use when adding or removing tools, packages, macOS defaults, tracked dotfile paths, bootstrap tasks, or work/personal profile settings, when dotfile sync shows conflicts or pending changes, or when the user says "update my dotfiles/setup/mise config".
---

# mise dotfiles

The machine is described by `~/.config/mise/`. Edit the declaration, preview, apply, then verify. Don't install things by hand (`brew install`, `npm -g`, `cargo install`) when the config can declare them.

## Layout

| File | Role |
| --- | --- |
| `config.toml` | Shared declaration: `[tools]`, `[bootstrap.*]`, `[tasks.*]`, `[dotfiles]`, `[history]` |
| `config.work.toml`, `config.personal.toml` | Profile overlays, selected by `MISE_ENV` or `-E <env>` (`env = [...]` in `miserc.local.toml`, not tracked here) |
| `config.local.toml` | Machine-local; currently holds `[history.origin]` (the sync remote). Don't move it into `config.toml` |
| `*-postinstall.sh` | Tool `postinstall` hooks (neovim aliases, nushell wrapper). Use `MISE_TOOL_INSTALL_PATH`; keep them idempotent |
| `link-pi-skills.sh` | Symlinks skills from `~/workspace/skills` into `~/.pi/agent/skills/brobicheau`; run via `mise run link-pi-skills` |

`config.toml` sections, in file order:

- `[tools]`: grouped under `# --- section ---` comments (runtimes, shell, files/search, git, editor+LSP, infrastructure, AI tooling). Put a new tool in the matching group. Use `"latest"` unless there is a reason to pin, and say why in a comment when pinning.
- `[bootstrap.packages]`: OS-level packages (`brew-cask:`, `brew:`, `pacman:`, herdr plugins). Use `{ os = "macos", adopt = true }` for casks already installed.
- `[bootstrap.macos.*]`, `[[bootstrap.macos.defaults_entries]]`: macOS preferences.
- `[bootstrap.repos]`: git checkouts (the skills repo).
- `[tasks.*]`: `bootstrap` runs after the declarative steps and must be safe to repeat.
- `[dotfiles]`: paths tracked in place with `mode = "track"`. Add `variants = [{ os = "macos" }]` for OS-specific paths.
- `[history]`: `exclude` globs for files never saved (histories, sockets, auth, node_modules).

## Choosing where a change goes

- A CLI or LSP: `[tools]` in `config.toml`. Only one profile needs it: the matching `config.<profile>.toml` `[tools]`.
- A GUI app or system package: `[bootstrap.packages]`.
- A config file or directory under `$HOME` that should sync across machines: `[dotfiles]` (`mise dotfiles track <path>` writes the entry).
- OS-specific only: `os = "macos"` or `"linux"` on the entry, or a dotfile variant.
- Needs a step mise can't express: a tool `postinstall` script, otherwise the `bootstrap` task.
- Secrets: never track or commit them. Check `[history].exclude`, use `fnox` or an env var, and never use `--allow-plaintext`.

## Workflow

1. **Orient.** Read `config.toml` and `mise dotfiles status`. Note pre-existing conflicts, pending incoming changes, or a stopped watcher before touching anything. Don't resolve other work's conflicts unasked.
2. **Edit** `~/.config/mise/config.toml` (or the profile or script file). Match the surrounding style and grouping. Prefer `mise dotfiles track <path>` over hand-writing a `[dotfiles]` entry. Use `--dry-run` first for directories.
3. **Format and validate.** `mise fmt --check` (don't run `mise fmt` over the whole file unasked, since it reorders and rewrites to TOML 1.1). Run `sh -n` and `shellcheck` if available on edited scripts. Run `mise config ls` to confirm the file parses.
4. **Preview.** `mise bootstrap --dry-run` (or `mise bootstrap plan` for packages/files, `mise bootstrap status --missing` for drift, `mise dotfiles diff` for deployed entries). Show the user the plan when it installs or removes anything notable.
5. **Apply the narrowest thing that covers the change:**
   - tools: `mise install <tool>`
   - packages, repos, dotfiles, macOS defaults: `mise bootstrap --only <part>` (see `mise bootstrap --help` for part names)
   - task change: `mise run <task>`
   - full run (`mise bootstrap`) only when asked. It runs hooks and the `bootstrap` task every time.
6. **Save.** The watcher normally checkpoints edits automatically. If status shows it isn't running, or the user wants a labelled checkpoint, run `mise dotfiles save --description "<what changed>" ~/.config/mise`.
7. **Verify** with observed output: `mise ls --current` / `which <tool>` for tools, `mise dotfiles status` for tracking and sync health, `mise bootstrap status` for the changed part.

Don't `git commit` in `~/.config`: it is not a git repo. History lives in mise's checkpoint store and syncs to the origin in `config.local.toml`.

## Sync, conflicts, and recovery

- `mise dotfiles sync` pushes and fetches. It never changes files. `mise dotfiles pull` writes incoming changes and checkpoints first, so `mise dotfiles undo` reverses it.
- A conflict pauses sharing for the **entire** setup. Inspect with `mise dotfiles conflicts <path>`. Choose `mise dotfiles pull --take-remote <path>` or `--keep-local <path>`, but ask the user which side wins. Either can discard work. Unsaved edits block resolution, so `mise dotfiles save <path>` first when the local version is wanted.
- To revert a bad change: `mise dotfiles undo --dry-run` then `undo`, or `mise dotfiles rollback --to <ref> <path> --dry-run`. Undo reverses tracked files only, not installed packages or service state.
- Incoming changes under plugin `.in-use` files and `nvim-pack-lock.json` are generated noise. Don't hand-edit them.

## Reporting

State which file changed and why, what the dry-run showed, what was applied, and the verification output. Report anything left unapplied (for example "declared but not bootstrapped") and any pre-existing conflicts or pending incoming changes you left alone.
