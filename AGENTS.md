# AGENTS.md

## Setup
- No language toolchain to install; everything runs through Docker (`docker build` requires the `build` plugin) and—for e2e—Docker + k3d + kubectl.
- Build: `make build`

## Test & lint
- The minimal test battery is the CI battery in `.github/workflows/e2e.yml`: image build, smoke test (`test/smoke.sh`), and the k3d e2e (`test/e2e-k3d.sh`). CI runs it on every push and pull request to `main`, including bot-authored PRs. Run the battery after any dependency change (Dockerfile package bumps, k3d/kubectl pin bumps).
- CI battery gates releases: automated release tagging (see .github/workflows/check-tag.yml) refuses a candidate main SHA unless this battery succeeded on it.
- Locally: `make test` (build + smoke, needs Docker; ~1 min) and `make test-e2e` (build + k3d e2e, needs Docker + k3d + kubectl, ~5 min). `make import` imports the locally built image into an existing k3d cluster.
- Hermeticity exceptions (intentional): the battery needs a Docker runtime, and the e2e needs a real k3d cluster plus the network (k3d image import, local kubectl API access). Nothing else should touch the network.
- No lint/format tooling is configured for the shell scripts; keep them consistent with the existing style instead.

## Conventions
- Release notes and versions are machine-generated from commit history (git-cliff, .github/workflows/git-cliff.yml); never hand-write release notes. A release is cut by publishing the draft GitHub release (or through the gated tag workflow).
- All shell scripts (`.github`, `scripts/`, `test/`, `package/bin/`) run with `set -euo pipefail`; new scripts must, too.
- Dependencies (GitHub Actions, BCI images, k3d) are bumped by Renovate only; do not bump pins by hand. Version pins carry `# renovate:`, `# v...` comments—keep them when editing.
- The image ships sqlite3 from SLE BCI packages and runs it via `chroot` through `package/bin/safe-sqlite-copy.sh`; do not replace this with a downloaded static sqlite binary (see HACKING.md for why).
- Snapshots always use `VACUUM INTO`, never plain `cp` of a live database (see HACKING.md).
- Design notes live in HACKING.md; consult it before changing `package/`.
- Write commit messages and PR titles in the Conventional Commits format (e.g. `feat: add X`, `fix(scope): correct Y`); CI lints them.
