# Contributing to macstrap

Thanks for helping make macstrap better. This guide covers the local setup,
the checks CI runs, and the conventions the repo follows.

## Ground rules

- **The shell scripts are the source of truth.** The Go TUI renders state and
  delegates to the engine — it never reimplements setup logic. See
  [`docs/DECISIONS.md`](docs/DECISIONS.md) and
  [`docs/JSON-CONTRACTS.md`](docs/JSON-CONTRACTS.md) before touching either side
  of that seam.
- **Everything is idempotent and previewable.** New install behavior must work
  under `--dry-run` and be safe to re-run.
- **Nothing secret is ever committed.** Identity and keys live in machine-local
  chezmoi config; CI runs gitleaks-compatible checks via the pre-commit hook.

## Local setup

```bash
git clone https://github.com/XavierAgostino/macstrap.git
cd macstrap
brew bundle --file=brew/Brewfile.dev   # shellcheck, shfmt, vhs
go build ./...                         # Go version pinned in go.mod
```

## Checks CI runs (run them before pushing)

```bash
# Shell
shellcheck -x bin/macstrap scripts/*.sh scripts/lib/*.sh install.sh scripts/install-binary.sh
shfmt -i 2 -ci -d bin/macstrap scripts/*.sh scripts/lib/*.sh install.sh scripts/install-binary.sh

# Go
gofmt -l cmd internal        # must print nothing
go vet ./...
DOTFILES_DIR="$PWD" go test ./...

# Catalogs and contracts
bash scripts/check-catalog.sh
bash scripts/dev-doctor.sh --json | jq -e '.schema=="macstrap.doctor/v1"'
```

The full matrix (chezmoi renders for both profiles, Brewfile parsing, JSON
contract validation, markdownlint, actionlint) lives in
[`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Conventions

- **Commits** follow Conventional Commits: `feat:`, `fix:`, `docs:`, `ux:`,
  `chore:` — scoped where it helps (`fix(readme): …`).
- **Shell style** is `shfmt -i 2 -ci`; keep scripts `set -euo pipefail` and
  shellcheck-clean.
- **Go style** is plain `gofmt`; match the existing Bubble Tea patterns in
  `internal/tui`.
- **User-visible changes** get a line under `## [Unreleased]` in
  [`CHANGELOG.md`](CHANGELOG.md) (Keep a Changelog format).
- **Architecture changes** get an ADR in [`docs/adr/`](docs/adr/).

## Adding an app or CLI to a catalog

Edit [`brew/apps.catalog`](brew/apps.catalog) or
[`brew/cli.catalog`](brew/cli.catalog) and keep the row format the existing
entries use. Rules enforced by `scripts/check-catalog.sh`:

- The formula/cask must exist in Homebrew (CI verifies online).
- Optional CLIs must not duplicate anything in `Brewfile.core`.
- The CLI catalog is **discovery, not default install** — nothing added there
  ships with the base bootstrap.

## Regenerating demos

README GIFs are scripted and non-mutating. After a UI or flow change:

```bash
bash demo/record.sh        # re-records the VHS tapes in demo/tapes/
```

See [`docs/DEMOS.md`](docs/DEMOS.md) for how the demo system works.

## Releases (maintainer)

Tag `v*` on `main`. The release workflow runs GoReleaser, which publishes
darwin arm64/amd64 binaries plus `checksums.txt`; `install.sh` downloads from
the latest release.
