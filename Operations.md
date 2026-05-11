# Operations

Use this page for deployment, configuration, monitoring, and maintenance notes.

## Operational Shape

Commonloom is operated as an npm package and validated through local gates plus
GitHub Actions. Runtime deployment belongs to consuming applications. The
Commonloom repository owns package build, test, release, and publishing safety.

## Required Environment

| Area | Requirement |
| --- | --- |
| Node.js | Version 24 or newer. |
| Install | `npm ci` from the committed lockfile. |
| Local gate | `npm run check`. |
| CI gate | Mirrors the local validation sequence. |
| Publishing | npm trusted publishing through GitHub Actions OIDC. |

## Configuration

Commonloom configuration is passed to the compiler by callers.

Key configuration areas:

- `copyRoot` confines Markdown source reads.
- `mediaRoot` confines local media references.
- `manifests` identify source files and stable document ids.
- `html` controls inline HTML behavior.
- `links` lets adapters resolve project-specific links.
- limits policies constrain risky or oversized content.

Do not put product routes, framework components, or generated module formatting
inside core configuration. Those remain adapter concerns.

## Validation Gate

Run this before merge or release work:

```bash
npm run check
```

The gate includes:

- documentation linting
- TypeScript ESLint
- boundary verification
- traceability verification
- phase and ticket process verification
- typecheck
- package build
- example verification and builds
- Vitest unit, integration, and end-to-end tests

## Release Operations

Production npm publishing uses GitHub Actions trusted publishing. Releases
should:

1. Prepare changes on a `release/<version>` branch.
2. Confirm `package.json` has the intended version.
3. Confirm `CHANGELOG.md`, root docs, and durable docs are current.
4. Merge to `main`.
5. Tag the current `main` commit as `vX.Y.Z`.
6. Let the npm publishing workflow rebuild, validate, dry-run, and publish.
7. Approve the protected `npm` environment only after validation passes.
8. Record release evidence in the active phase or release ticket.

The release workflow should reject publishing when the tag does not match the
package version or does not point at the current `main` head.

## Monitoring

Commonloom does not run as a hosted service. Monitor the health of the package
through:

- GitHub Actions status for validation and publish workflows.
- npm package version and dist-tags.
- dependency advisories and supply-chain alerts.
- failed local or CI checks from `npm run check`.
- diagnostics produced by adopter compile runs.

For consuming applications, monitor adapter behavior separately: generated
output, route mapping, renderer integration, and application runtime errors are
outside Commonloom core.

## Maintenance

Keep maintenance evidence close to the work that caused it:

- Update `CHANGELOG.md` for user-visible changes.
- Update `README.md` when public API usage changes.
- Update durable `docs/` pages when architecture, requirements, or release
  process changes.
- Add or update tests for parsing, rendering, validation, diagnostics, source
  traces, and security behavior.
- Keep examples aligned with the published package boundary.

## Failure Response

If validation fails, fix the cause before continuing release or merge work.

If publishing fails:

- do not approve or retry blindly
- check whether npm created the version
- remember npm package versions are immutable
- prefer a corrective release over history rewriting
- document the incident and recovery

## Related

- [[Getting Started]]
- [[Architecture]]
- [[Contributing]]
- [Release Operations](https://github.com/alisonaquinas/commonloom/blob/develop/docs/release.md)
- [Operational Requirements](https://github.com/alisonaquinas/commonloom/tree/develop/docs/requirements/operational)
