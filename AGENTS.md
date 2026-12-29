# AGENTS.md: localcloud-io/.github

Guidance for AI coding agents working in this repository. `CLAUDE.md` imports this file.

## What this is

The localcloud-io organization's shared configuration:

- `repos.yml`: the repositories blairham/.github's baseline governs here, and the ones also held to the OSS
  standards (localiam is the reference).
- `overrides/<repo>.yml`: a repository's reasoned departures from the baseline. None exist; a new one needs the
  maintainer's approval and a `reason`.
- `.github/workflows/drift.yml`: the weekly drift check. It calls blairham/.github's reusable `go-drift.yml`,
  pinned by SHA with a `# vX.Y.Z` comment, and keeps one drift issue in this repository.
- `profile/README.md`: the organization's profile page.
- The community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, CLA) every localcloud-io repository
  inherits unless it carries its own.

## Rules

- **The org uses its own GitHub Apps.** `localcloud-drift` (read-only, for drift) and `localcloud-release`
  (for release-please and the tap). Never an App from a personal account. This repository holds only the drift
  pair (`DRIFT_APP_CLIENT_ID` variable, `DRIFT_APP_PRIVATE_KEY` secret), which the maintainer sets.
- Render or check a repository from a blairham/.github checkout:

  ```sh
  go run ./cmd/baseline sync  -repo localcloud -dir ../../localcloud/localcloud -overrides ../../localcloud/.github/overrides
  go run ./cmd/baseline drift -repos ../../localcloud/.github/repos.yml -overrides ../../localcloud/.github/overrides
  ```

- Bump `go-drift.yml`'s pin with Renovate's pull request, or by hand to a tagged release, never a branch.
- Conventional Commit PR titles, squash-merge, signed commits.
