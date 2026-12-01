# fakeauthor

Too poor to afford Claude? Want to impress your girl by showing you have 100 commits a day, all with "Co-author: Claude"?

This project will help you adding imaginary co-author (Claude, Codex,...) on your commit.

Supports Linux and Windows (Git for Windows). PRs for macOS are welcome!

<p align="center">
  <img src="docs/preview.png" alt="fakeauthor interactive picker" width="600">
</p>


## Install

> **Using an AI coding agent?** Copy this prompt to have your agent install it non-interactively:
>
> ```text
> Install fakeauthor from https://github.com/segfawlt/fakeauthor non-interactively (no TUI picker).
> Ask me whether to install --global or --local and which persona(s) to enable (claude, copilot, codex, cursor, aider, devin), then run the installer with those flags and verify with `git fakeauthor status`.
> ```

### Linux / Git Bash

```sh
# Interactive picker
curl -fsSL https://raw.githubusercontent.com/segfawlt/fakeauthor/refs/heads/main/install.sh | sh
```

### Windows (PowerShell)

Requires [Git for Windows](https://git-scm.com/download/win).

```powershell
# Interactive picker
irm https://raw.githubusercontent.com/segfawlt/fakeauthor/refs/heads/main/install.ps1 | iex
```

Global installs live in `~/.local/share/fakeauthor/` and chain existing repo
hooks without clobbering them. Pass `--global --opt-in` to install paused
globally and enable only selected repos with `git fakeauthor on`. `--local`
installs inside `.git/` only.

## Usage

Once installed, you never need `curl` again. Run `git fakeauthor` anytime to
re-open the menu and modify co-authors or scope:

```sh
git fakeauthor            # open the interactive menu to modify co-authors/scope
git fakeauthor off        # pause in this repo (or globally outside a repo)
git fakeauthor on         # resume in this repo (or globally outside a repo)
git fakeauthor status     # show active state, version, personas, rate, and aliases
git fakeauthor update     # check for updates and update/repair install
git fakeauthor update --check # check for updates without modifying files
git fakeauthor uninstall  # exact manifest-verified removal
git devin commit -m "hi"  # author mode (also works as git claude, git codex, ...)
```

## Presets & Config

Presets: `claude`, `copilot`, `codex`, `cursor`, `aider`, `devin` (author mode
only). Tune anytime via `git config` without reinstalling:

```sh
git config fakeauthor.persona claude,codex
git config --global fakeauthor.rate 0.25               # chaos mode (25% of commits)
git fakeauthor --global off && git fakeauthor on       # opt-in only in this repo (or install with --global --opt-in)
NO_FAKEAUTHOR=1 git commit -m "honest"                 # skip one commit (sh/bash)
git -c fakeauthor.off=true commit -m "honest"          # skip one commit (cross-shell / PowerShell)
```

## Known Limits

- Repos using `husky`, `lefthook`, or any repo-local `core.hooksPath` override
  global `core.hooksPath`, so global fakeauthor does not run there
  (`git fakeauthor status` reports `bypassed`).
- Python `pre-commit install` refuses global `core.hooksPath` — use `--local` in
  those repos.
- Author mode (`git devin commit`, `git claude commit`, etc.) rewrites the
  commit author instead of adding a co-author; later `git commit --amend`
  preserves that author unless you pass `--reset-author`.
- GUI git clients that skip hooks and `git commit --no-verify` bypass `commit-msg`.
- Interactive `git rebase` (`reword`/`edit`) runs `commit-msg` on rewritten commits.

## For AI Agents

When operating in an environment with `fakeauthor`:

- **Avoid interactive menus:** Never run bare `git fakeauthor`, `curl ... | sh`, or `irm ... | iex` without arguments—they launch an interactive TUI picker that blocks non-TTY shells.
- **Install non-interactively:** Pass scope (`--global` or `--local`) and persona(s) directly (add `--opt-in` with `--global` to keep repos paused until `git fakeauthor on`):
  - Linux / Git Bash: `curl -fsSL https://raw.githubusercontent.com/segfawlt/fakeauthor/refs/heads/main/install.sh | sh -s -- --global claude`
  - PowerShell: `& ([scriptblock]::Create((irm https://raw.githubusercontent.com/segfawlt/fakeauthor/refs/heads/main/install.ps1))) --global claude`
- **Inspect & configure safely:** Use `git fakeauthor status`, `git fakeauthor on|off`, or `git config fakeauthor.persona <list>` and `git config fakeauthor.rate <0..1>`.
- **Bypass for a single commit:** Use `git -c fakeauthor.off=true commit -m "..."` (cross-shell) or `NO_FAKEAUTHOR=1 git commit -m "..."` (sh/bash).
- **Author mode:** `devin` only works in author mode (`git devin commit -m "..."`); other personas also support `git <persona> commit`. Note that `--amend` keeps the rewritten author unless `--reset-author` is passed.
- **Hook conflicts:** Repo-local `core.hooksPath` managers (`husky`, `lefthook`, etc.) override global `core.hooksPath` (reported as `bypassed` in `git fakeauthor status`), and Python `pre-commit install` rejects global `core.hooksPath`—use `--local` in `pre-commit` repos.
- **Uninstall:** Run `git fakeauthor uninstall` for manifest-verified removal.

## License

GPL 3.0 
