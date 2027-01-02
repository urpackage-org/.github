# Security Policy

Thank you for helping keep urPackage tools and renderers safe.

## Reporting a Vulnerability

Please report security issues privately through GitHub Security Advisories on the affected repository instead of opening a public issue:

- [Unrealizer advisories](https://github.com/urpackage-org/Unrealizer/security/advisories/new)
- [UrGLDrv advisories](https://github.com/urpackage-org/UrGLDrv/security/advisories/new)

If you cannot use GitHub advisories, email **urpackage@gmail.com** with:

- The repository and exact version (for example, `v0.3.38` or `v0.3.8`)
- Steps or command to reproduce the issue
- What happened vs. what you expected

Never attach copyrighted retail game files. Describe the game, patch version, and package path instead (small synthetic test files you created yourself are welcome).

## Supported Versions

Only the latest stable release of each project receives security fixes.

## Verifying Downloads

Every stable release ships `SHA256SUMS.txt`. Releases after `v0.3.38` (`Unrealizer`) and `v0.3.8` (`UrGLDrv`) also include GitHub build provenance attestations. Verify any attested release archive with the GitHub CLI:

```bash
gh attestation verify <downloaded-file> --owner urpackage-org
```
