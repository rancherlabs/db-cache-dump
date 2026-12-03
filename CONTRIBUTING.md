# Contributing

Thanks for contributing to db-cache-dump. This guide covers what you need to build, test, and submit a change. Design background lives in [HACKING.md](HACKING.md).

## Run tests

CI (`.github/workflows/e2e.yml`) builds the image, runs the smoke test, and runs the k3d end-to-end test on every pull request and push to `main`. Run the same locally:

```bash
make test        # docker build + smoke test (test/smoke.sh); needs Docker, ~1 min
make test-e2e    # docker build + k3d e2e (test/e2e-k3d.sh); needs Docker, k3d, kubectl, ~5 min
```

The e2e test creates a throwaway k3d cluster (`db-cache-dump-e2e`) and deletes it on exit. `make import` imports a locally built image into an existing k3d cluster.

## Write tests

There is no test framework; tests are plain bash scripts in `test/`:

- `test/smoke.sh` verifies the built image: sqlite3 present, `VACUUM INTO` produces a readable snapshot.
- `test/e2e-k3d.sh` runs the full `scripts/db-cache-dump.sh` flow against a Rancher-like pod in a k3d cluster.

Add to the script that matches the level of the change, and keep scripts hermetic apart from the documented exceptions (Docker runtime, k3d cluster, and k3d's install script in CI).

## Commit conventions

Commits and pull request titles follow the Conventional Commits format (e.g. `feat: add X`, `fix(scope): correct Y`); CI lints them. Pull request titles become release notes entries, so write them for users to read.

## Pull request process

1. Open a pull request against `main`.
2. CI must pass (image build, smoke test, e2e). Bots' PRs run the same checks.
3. Include tests for new behavior.
4. Squash commits into logical changes before review.

Renovate opens and merges dependency-update PRs automatically; don't bump dependency pins (GitHub Actions, BCI images, k3d) by hand.
