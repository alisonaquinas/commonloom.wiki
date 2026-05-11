# Architecture

Use this page for the system shape, major components, and data flow.

## Summary

Commonloom is an adapter-neutral TypeScript content pipeline. It compiles
Markdown source files into validated records that consuming applications can
render.

The architecture has two layers:

1. Commonloom core parses, renders, validates, and traces content.
2. A consuming adapter maps Commonloom records into framework-specific outputs.

## Boundary

| Layer | Owns | Avoids |
| --- | --- | --- |
| Commonloom core | Markdown, frontmatter, static HTML rendering, links, media validation, diagnostics, source traces, normalized records. | Product routes, framework components, generated module names, renderer-specific record shapes. |
| Adapter | Route ids, navigation, generated files, component rendering, framework integration, project-specific link policy. | Generic parsing, sanitization, media confinement, and source-trace behavior. |

This boundary is the main design rule. If route ids, Svelte components, product
copy, or generated TypeScript formatting move into Commonloom core, the package
stops being reusable.

## Data Flow

```mermaid
flowchart TD
    Manifest["Manifest entries"]
    Markdown["Markdown files"]
    Parse["Parse frontmatter + Markdown"]
    Render["Render safe HTML"]
    Trace["Extract headings, links, images, and hashes"]
    Resolve["Resolve links + validate media"]
    Diagnostics["Normalize diagnostics"]
    Adapter["Adapter maps records"]
    Output["Framework or static output"]

    Manifest --> Markdown
    Markdown --> Parse
    Parse --> Render
    Parse --> Trace
    Trace --> Resolve
    Render --> Diagnostics
    Resolve --> Diagnostics
    Diagnostics --> Adapter
    Adapter --> Output
```

## Core Modules

| Module | Responsibility |
| --- | --- |
| `src/compiler.ts` | Public compile entrypoint and orchestration. |
| `src/frontmatter.ts` | Frontmatter parsing and schema validation. |
| `src/markdown.ts` | Markdown parsing and heading extraction. |
| `src/html.ts` | Markdown-to-HTML rendering and HTML policy diagnostics. |
| `src/links.ts` | Markdown links, images, wiki links, and target classification. |
| `src/media.ts` | Local media existence and root-confinement checks. |
| `src/paths.ts` | Filesystem path resolution inside configured roots. |
| `src/source-trace.ts` | Content hashes, headings, links, images, and source trace data. |
| `src/diagnostics.ts` | Diagnostic helpers and normalized reporting. |
| `src/types.ts` | Public TypeScript contracts. |

## Public Surface

The current package exports functions such as `compileCommonloom`,
`parseFrontmatter`, `parseMarkdown`, `renderMarkdownHtml`,
`extractMarkdownReferences`, `resolveLinkReferences`,
`validateMediaReference`, `resolveInsideRoot`, `createSourceTrace`, and
`hashContent`.

Public types include `CommonloomConfig`, `CommonloomResult`,
`CommonloomDiagnostic`, `CommonloomSourceTrace`,
`CommonloomManifestEntry`, `CommonloomCompiledDocument`,
`CommonloomLinkPolicy`, `CommonloomHtmlPolicy`, and
`CommonloomLimitsPolicy`.

## Safety Model

Commonloom reports diagnostics instead of silently accepting unsafe content.
Important diagnostic areas include:

- invalid or oversized frontmatter
- unsafe inline HTML
- unresolved or unsupported links
- unresolved media
- missing image alt text
- path traversal outside configured roots
- symlink escape attempts
- compile resource limits

## Example Adapters

The examples prove that the core package stays independent from rendering
technology:

- React and Vue render generated records in Vite apps.
- Svelte renders the same shared content with Svelte components.
- Next.js renders the same shared content in the app router.
- Angular renders the same shared content with Angular binding.
- Node writes static HTML without a browser framework.

## Related

- [[Getting Started]]
- [[Operations]]
- [[FAQ]]
- [Architecture source](https://github.com/alisonaquinas/commonloom/blob/develop/docs/architecture/Commonloom%20Architecture.md)
- [ADRs](https://github.com/alisonaquinas/commonloom/tree/develop/docs/adr)
