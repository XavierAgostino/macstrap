## What & why

<!-- What changes, and what problem it solves. Link issues: Fixes #123 -->

## How it was tested

<!-- e.g. `macstrap install --dry-run`, `DOTFILES_DIR=$PWD go test ./...`, re-ran a demo tape -->

## Checklist

- [ ] Shell changes pass `shellcheck` and `shfmt -i 2 -ci -d` (see CONTRIBUTING.md)
- [ ] Go changes pass `gofmt`, `go vet`, and `DOTFILES_DIR=$PWD go test ./...`
- [ ] Setup logic lives in the shell engine; the TUI only renders/delegates
- [ ] User-visible changes have a `CHANGELOG.md` entry under Unreleased
- [ ] Docs/demos updated if behavior or UI changed
