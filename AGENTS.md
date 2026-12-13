# Repository guidance

## Layout and setup

- Each top-level directory is a `stowage` package; files inside mirror their destination paths under `$HOME`. The package manager is `bin/.local/bin/stowage`.
- Preview link changes with `bin/.local/bin/stowage --dry-run install <package>` before applying them. `--force` replaces existing files.
- `./bootstrap.sh [personal|work]` bootstraps the machine, requires `git` and `python3`, and clones a matching private dotfiles repo; it may require GitHub SSH access. Avoid running it unless machine setup is intended.

## Homebrew

- Edit `macos/.config/homebrew/Brewfile`; it is installed as `~/.config/homebrew/Brewfile`. The `update-brewfile` shell function runs `brew bundle check --global` followed by `brew bundle install --global`.

## Verification

- There is no repository-wide test runner configured. For shell changes, use `shellcheck <file>` and `shfmt -d <file>` where applicable.

## Commits

- Must contain the module where the change occurs as a prefix, e.g. "[zsh] fix function"
- Don't commit changes to multiple modules in one commit, separate commits for each
