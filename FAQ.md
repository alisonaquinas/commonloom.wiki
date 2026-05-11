# FAQ

Short answers to recurring Commonloom project questions.

## What is Commonloom?

Commonloom is an adapter-neutral TypeScript library for compiling Markdown into
validated, traceable, renderer-ready records.

## Is Commonloom a web framework?

No. React, Vue, Svelte, Next.js, Angular, Node, or another consuming app still
owns rendering. Commonloom prepares the content before rendering.

## What does Commonloom own?

Markdown parsing, frontmatter parsing, safe static HTML rendering, link and
image extraction, media validation, source traces, diagnostics, path
confinement, content hashes, and generic compiled document contracts.

## What does Commonloom avoid owning?

Product routes, website navigation, framework components, generated module
names, Svelte-specific behavior, product copy, and renderer-specific output
shapes.

## Which Node.js version should I use?

Use Node.js 24 or newer.

## What command should I run before merge?

Run:

```bash
npm run check
```

That is the full local quality gate.

## How do I run only tests?

Use:

```bash
npm test
```

For focused runs:

```bash
npm run test:unit
npm run test:integration
npm run test:e2e
```

## How do I check examples?

Run:

```bash
npm run examples:check
```

This verifies example package boundaries and builds the React, Vue, Svelte,
Next.js, Angular, and Node examples.

## How are app-specific links resolved?

Commonloom extracts links. The adapter resolves app-specific meaning through
link policy callbacks. This keeps project route decisions outside the core
library.

## Does Commonloom allow inline HTML?

That depends on the HTML policy passed by the caller. The examples set
`allowInlineHtml: false` so authored content stays Markdown-first.

## What happens when media is missing or unsafe?

Commonloom reports diagnostics. Local media references must stay inside the
configured media root.

## What happens when Markdown tries path traversal?

Path traversal and root escapes are rejected as diagnostics. Commonloom should
not silently read outside configured roots.

## How is Commonloom published?

The package publishes to npm through GitHub Actions trusted publishing with
OIDC. Production publishing should not use long-lived npm tokens.

## Where are design decisions recorded?

Durable decisions live in `docs/adr/` in the source repository. The wiki links
to the high-level pages for easier navigation.

## Where should new documentation go?

Use root docs for concise public usage. Use `docs/` for durable requirements,
architecture, ADRs, audits, tests, plans, and release notes. Use this wiki for
reader-friendly navigation and summaries.

## Related

- [[Getting Started]]
- [[Architecture]]
- [[Operations]]
- [[Contributing]]
- [Commonloom README](https://github.com/alisonaquinas/commonloom#readme)
