# Development and Release Workflow

OpenSocrates uses issue-driven development, protected-main pull requests, reproducible generation, explicit evidence levels, and clean-machine release acceptance.

## Choose the right place

| Need | Use |
|---|---|
| Reproducible defect or capability gap | GitHub Issue |
| Proposed code, content, schema, installer, or documentation change | Pull Request |
| Cross-cutting status and prioritization | GitHub Project |
| Stable conceptual or operational explanation | Wiki |
| Version-controlled procedure, fixture, or evidence receipt | `docs/` in the repository |
| Security vulnerability | Private process in `SECURITY.md` |

## Issue quality

A useful issue should include:

- the affected host and exact surface;
- OpenSocrates, host, operating-system, and architecture versions;
- expected behavior and observed behavior;
- minimal reproducible steps;
- the evidence level actually observed;
- privacy-safe diagnostics or receipts only;
- explicit acceptance criteria.

Never post credentials, raw private prompts, transcripts, proprietary workspace content, private paths, or unsanitized host logs.

Recommended title prefixes:

- `[P0]`: release-blocking security, privacy, or destructive failure;
- `[P1]`: major correctness, installation, rollback, or grounding failure;
- `[P2]`: meaningful reliability, UX, or documentation gap;
- `[P3]`: bounded improvement or cleanup;
- `[Feature]`: user-facing capability proposal.

## Branch and pull-request flow

1. Start from an issue or a clearly documented maintenance need.
2. Create a focused branch from the current protected `main`.
3. Modify canonical source files. Do not patch generated outputs without updating their source and generator.
4. Run the relevant focused tests, then the repository-wide gates.
5. Open a pull request with summary, claim boundary, validation performed, and known missing evidence.
6. Keep incomplete or unvalidated work as Draft.
7. Link the issue and add the PR to the OpenSocrates Development project.
8. Merge only after required checks pass and review/release conditions are satisfied.

Direct pushes to `main` are not the normal workflow. The branch is protected and repository changes should go through a pull request with its required status checks.

## Standard local checks

```sh
make bootstrap
make format-check
make lint
make generated-check
make content-check
make docs-check
make security-scan
make smoke
npm test
npm pack --dry-run
make release-check
```

Run focused selector, hook, schema, installer, lifecycle, and packaging tests when the change touches those boundaries. A generic green suite does not replace a required authenticated or clean-machine host probe.

## Generated content discipline

- Edit canonical schemas under `schemas/source/`, then regenerate `schemas/v1/`.
- Edit canonical authored content and templates, then regenerate host bundles.
- Include generated diffs in the same PR as their canonical source change.
- Keep release binaries and intermediate build output out of Git history; publish release assets through GitHub Releases.
- Verify generated files are deterministic with `make generated-check`.

## Pull request checklist

- [ ] The user need or defect is clearly stated.
- [ ] The change is scoped and linked to an issue when appropriate.
- [ ] Canonical sources and generated outputs agree.
- [ ] Privacy and trust-boundary implications are described.
- [ ] Capability claims use the correct evidence level.
- [ ] English and Korean content stay aligned when user-facing text changes.
- [ ] Failure, rollback, and cleanup paths are tested.
- [ ] Offline checks pass.
- [ ] Required authenticated or clean-machine evidence is attached or explicitly marked missing.
- [ ] Documentation and changelog are updated when behavior changes.

## Release workflow

A release candidate should:

1. freeze the intended source and generated content;
2. pass all offline repository and packaging gates;
3. build release assets from source without committing native binaries;
4. verify archive boundaries, checksums, manifests, and installed-file inventories;
5. execute the documented clean Apple-silicon Mac acceptance procedure for claimed live host surfaces;
6. preserve privacy-safe evidence receipts;
7. update README support wording, changelog, version, and release notes so each claim matches the captured evidence;
8. tag and publish only after blockers are resolved.

## Definition of done

A change is done when its requested behavior is implemented, deterministic tests pass, generated assets are synchronized, documentation is accurate, privacy and rollback boundaries are preserved, and every public support claim is backed by the stated evidence level. A merged implementation without required host evidence remains implemented, not automatically locally or release validated.

## Related material

- [CONTRIBUTING.md](https://github.com/ParkerHwang/OpenSocrates/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/ParkerHwang/OpenSocrates/blob/main/SECURITY.md)
- [Repository docs](https://github.com/ParkerHwang/OpenSocrates/tree/main/docs)
- [[Validation-and-Evidence]]
- [[Roadmap]]
