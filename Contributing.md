# Contributing

Use this page for contribution process, review expectations, and documentation
standards.

## Contribution Rule

Keep changes small, evidence-based, and inside the standalone Commonloom package
boundary.

Commonloom owns generic Markdown content-pipeline behavior. Consuming
applications own routes, components, navigation, generated modules, product
copy, and renderer-specific shapes.

## Before You Start

Use Node.js 24 or newer.

```bash
npm ci
npm run hooks:install
```

Run the full gate before merge:

```bash
npm run check
```

## Branch Workflow

Use the repository git-flow names:

| Branch | Purpose |
| --- | --- |
| `main` | Production release history. |
| `develop` | Integration branch. |
| `feature/<short-description>` | Feature work. |
| `release/<version>` | Release preparation. |
| `hotfix/<short-description>` | Urgent production fixes. |

The source repository explicitly does not use `codex/*` branch names.

## Review Expectations

Review for correctness first:

- The library boundary remains adapter-neutral.
- New behavior is covered by focused tests.
- `npm run check` passes.
- Public API changes are reflected in `README.md`.
- User-visible changes are reflected in `CHANGELOG.md`.
- Documentation matches implemented behavior.
- Security-sensitive content produces diagnostics instead of silent acceptance.

For parser, renderer, validation, diagnostics, source-trace, path, link, or
media changes, expect tests in `test/`.

For example changes, expect `npm run examples:check`.

## Documentation Standards

Documentation should be true to the current package.

- Document implemented behavior as current.
- Mark accepted but unfinished behavior as planned.
- Link to source evidence when the package has not caught up.
- Keep root docs concise and public-facing.
- Keep detailed design, requirements, ADRs, audits, and plans in `docs/`.
- Update `docs/index.md` when adding durable vault pages.

Avoid website-specific assumptions unless the page is clearly about an adapter
or example.

## Design Standards

Follow these defaults:

- Keep Commonloom adapter-neutral.
- Use callbacks or typed interfaces for project-specific routing.
- Preserve source paths, source positions, content hashes, and diagnostics
  where the parser can provide them.
- Treat path traversal, unsafe HTML, unresolved links, and unresolved media as
  diagnostic cases.
- Prefer narrow public types over exposing internal parser details.

## Pull Request Checklist

- [ ] The change keeps the library boundary generic.
- [ ] `npm run check` passes locally.
- [ ] Public API changes update `README.md`.
- [ ] User-visible changes update `CHANGELOG.md`.
- [ ] Relevant docs in `docs/` or this wiki are updated.
- [ ] Tests cover new parsing, rendering, validation, or diagnostic behavior.
- [ ] Example changes pass `npm run examples:check`.

## Related

- [[Getting Started]]
- [[Architecture]]
- [[Operations]]
- [[FAQ]]
- [CONTRIBUTING.md](https://github.com/alisonaquinas/commonloom/blob/develop/CONTRIBUTING.md)
