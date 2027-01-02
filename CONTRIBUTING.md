# Contributing to urPackage

Thanks for helping improve urPackage tools and renderers. Repositories with their own `CONTRIBUTING.md` (such as `Unrealizer`) take precedence over this organization default.

## Ground Rules

1. **No copyrighted game files.** Never commit retail packages (`.u`, `.utx`, `.ukx`, `.usx`, `.uax`, `.unr`, `.upk`, `.pak`, `.utoc`), proprietary SDKs, or extracted game assets.
2. **No leaked builds or leaked source.** Do not cite, copy, or test against leaked code.
3. **Keep PRs focused.** One fix or change per pull request makes review and testing fast.

## Commit Messages (Automated Releases)

Repositories in `urpackage-org` use [Conventional Commits](https://www.conventionalcommits.org/) so Release Please can calculate version bumps and draft changelogs automatically:

- `fix: ...` — bug fix (bumps patch version `0.3.x`)
- `feat: ...` — new user-facing feature (bumps minor version `0.x.0`, or patch version `0.3.x` on pre-1.0 repositories configured with `bump-patch-for-minor-pre-major`)
- `perf: ...` — performance improvement
- `docs: ...` — documentation only
- `chore:` / `ci:` / `test:` — internal maintenance

When squash-merging a pull request, make sure the PR title follows this convention.

## Release Cadence

See [RELEASE_PROCESS.md](RELEASE_PROCESS.md) for how weekly stable releases, `-rc.N` pre-releases, CI builds, and build attestations work across the organization.
