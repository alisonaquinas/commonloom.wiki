# Getting Started

Use this page for local setup, first run, and common development workflows.

## Requirements

- Node.js 24 or newer.
- npm, using the committed `package-lock.json`.
- A local clone of `alisonaquinas/commonloom`.

Commonloom is a TypeScript library for compiling Markdown into validated,
traceable, renderer-ready records. The package source lives in the adjacent
`commonloom/` repository; this wiki summarizes the durable project notes.

## Local Setup

From the repository root:

```bash
npm ci
npm run hooks:install
```

`npm ci` installs the pinned dependency tree. `npm run hooks:install` points Git
at the repository pre-commit hooks in `.githooks/`.

## First Validation Run

Run the full local gate before opening or merging work:

```bash
npm run check
```

The gate runs documentation linting, TypeScript linting, static verification,
typechecking, build, example validation, example builds, and the Vitest battery.

Use focused commands while iterating:

| Command | Use |
| --- | --- |
| `npm run lint` | Documentation and TypeScript lint checks. |
| `npm run verify` | Boundary, traceability, examples, and plan-process checks. |
| `npm run typecheck` | TypeScript contract check without emitting files. |
| `npm run build` | Compile the package into `dist/`. |
| `npm test` | Run all Vitest files. |
| `npm run test:unit` | Run focused unit tests. |
| `npm run test:integration` | Run compiler integration tests. |
| `npm run test:e2e` | Run content-pipeline end-to-end tests. |
| `npm run examples:check` | Verify and build all adopter examples. |

## First Compile Path

Most integrations start with `compileCommonloom`.

```ts
import { compileCommonloom } from "commonloom";

const result = await compileCommonloom({
  copyRoot: "examples/shared/content",
  mediaRoot: "examples/shared/assets",
  manifests: [
    {
      id: "welcome",
      sourcePath: "welcome.md"
    }
  ],
  html: {
    allowInlineHtml: false
  }
});
```

The result contains compiled documents and diagnostics. Adapters decide how to
map those documents into routes, components, generated modules, or static files.

## Common Workflows

| Workflow | Start With | Finish With |
| --- | --- | --- |
| Change parser, renderer, links, media, traces, or diagnostics | `src/` and focused tests in `test/` | `npm run test:battery` and `npm run check` |
| Change public API | `src/types.ts`, `src/index.ts`, and README examples | `npm run typecheck`, `npm run build`, and README update |
| Change framework examples | `examples/` and `examples/shared/` | `npm run examples:check` |
| Change docs only | `README.md`, `CONTRIBUTING.md`, or `docs/` | `npm run lint:docs` |
| Prepare package validation | root package metadata and release docs | `npm run pack:dry-run` and `npm run publish:dry-run:ci` |

## Repository Map

| Path | Purpose |
| --- | --- |
| `src/` | Commonloom library source. |
| `test/` | Unit, integration, end-to-end, and security tests. |
| `examples/` | React, Vue, Svelte, Next.js, Angular, and Node adopters. |
| `docs/` | Requirements, ADRs, DDD, BDD, audits, plans, and release notes. |
| `scripts/` | Static validation helpers. |
| `.github/workflows/` | CI and npm publishing workflows. |
| `.githooks/` | Local pre-commit gate. |

## Related

- [[Architecture]]
- [[Operations]]
- [[Contributing]]
- [[FAQ]]
- [Commonloom README](https://github.com/alisonaquinas/commonloom#readme)
