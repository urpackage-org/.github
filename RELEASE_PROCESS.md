# urPackage Organization Release Process

All active software repositories in `urpackage-org` (`Unrealizer`, `UrGLDrv`, and future tools) follow one shared release workflow.

## 1. Release Cadence

- **Stable releases (`vX.Y.Z`)**: Batch routine fixes on the default branch and ship on a weekly cadence (or immediately for critical crashes/security fixes).
- **Pre-releases (`vX.Y.Z-rc.1`, `vX.Y.Z-beta.1`)**: Push a tag with a `-` suffix when playtesters need a build the same day. CI automatically marks it as a GitHub pre-release, skips public Discord fan-out, and leaves `/releases/latest` pointing at the last stable release.

## 2. Automated Versioning & Changelogs (Release Please)

Each repository uses `googleapis/release-please-action` with `.release-please-config.json` and `.release-please-manifest.json`:

1. Merge PRs to the default branch using Conventional Commit titles (`fix:`, `feat:`, `perf:`).
2. Release Please keeps one open **Release PR** that updates version files and `CHANGELOG.md`.
3. When ready to ship, review and merge the Release PR.
4. Merging the Release PR creates the `vX.Y.Z` tag and draft GitHub Release, and calls `.github/workflows/release.yml` directly via `workflow_call` (no extra PAT needed) to build, verify, attest, and attach all binaries.
5. Manual tag pushes (for example `v0.3.39-rc.1`) also trigger `release.yml` directly and create a pre-release draft automatically.

## 3. Automated Builds, Checksums & Build Provenance

Every `release.yml` builds release artifacts in clean GitHub Actions runners, runs smoke/binary checks, generates `SHA256SUMS.txt`, and attaches **GitHub Build Provenance Attestations** (`actions/attest-build-provenance`) for all releases after `v0.3.38` (`Unrealizer`) and `v0.3.8` (`UrGLDrv`).

Users can verify any downloaded archive with:

```bash
gh attestation verify <archive-file> --owner urpackage-org
```

## 4. Shared Discord Fan-Out & Zero-Touch Website Sync

- When a stable (non-prerelease) GitHub Release is published, each repo calls `urpackage-org/.github/.github/workflows/reusable-release-fanout.yml@main` to post a formatted embed to Discord `#releases` (using `DISCORD_RELEASES_WEBHOOK` — set as an org secret or per-repo secret).
- `urpackage.net` and profile READMEs no longer require bot commits or HTML regex rewrites:
  - Profile READMEs use dynamic `shields.io` badges and `/releases/latest` links.
  - `urpackage.net` uses `/releases/latest` fallback links and hydrates live version numbers and asset links from `https://downloads.urpackage.net/releases.json` (cached 10 minutes on Cloudflare).

## 5. Windows Code Signing (SignPath Foundation)

Unsigned Windows `.exe` installers trigger Microsoft Defender SmartScreen warnings. [SignPath Foundation](https://signpath.org/) provides free Authenticode code signing for qualifying open-source projects.

### Setup checklist (one-time owner step)

1. Apply at <https://signpath.org/> for `urpackage-org/Unrealizer` (GPL-3.0-or-later) and optionally `urpackage-org/UrGLDrv` (MPL-2.0).
2. Add a SignPath signing policy notice to the repository README (required by SignPath Foundation terms):
   > Free code signing provided by [SignPath.io](https://signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).
3. Configure the SignPath project, signing policy (GitHub Actions artifact origin), and `urpackage-org` approvers.
4. Add repository/org secrets and variables in GitHub Settings -> Actions:
   - Secret: `SIGNPATH_API_TOKEN`
   - Variables: `SIGNPATH_ORG_ID`, `SIGNPATH_PROJECT_SLUG`, `SIGNPATH_SIGNING_POLICY_SLUG`
5. `Unrealizer/.github/workflows/release.yml` includes a guarded signing hook that activates automatically as soon as `SIGNPATH_API_TOKEN` is configured (and cleanly skips until then).
