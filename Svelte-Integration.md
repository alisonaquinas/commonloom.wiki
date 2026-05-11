# Svelte Integration

Reference application note for integrating Commonloom with Svelte and Vite.

> [!NOTE]
> Verified against `alisonaquinas/commonloom` `develop` at `e1c88e6` on May 11, 2026.

## Result

![Svelte Commonloom example](screenshots/svelte.png)

| Item | Value |
| --- | --- |
| Example source | [`examples/svelte`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/svelte) |
| Framework runner | Vite |
| Content source | [`examples/shared/content`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/shared/content) |
| Shared generator | [`examples/shared/scripts/generate-content.mjs`](https://github.com/alisonaquinas/commonloom/blob/develop/examples/shared/scripts/generate-content.mjs) |
| Screenshot captured from | `http://127.0.0.1:4304` |

## Worked Run

```bash
npm install
npm run build
npm run build --workspace @commonloom/example-svelte
npm run preview --workspace @commonloom/example-svelte -- --host 127.0.0.1 --port 4304
```

The verified preview used the default Svelte Vite plugin configuration; the build completed successfully after generating Commonloom content.

## Integration Flow

```mermaid
flowchart LR
    Markdown["Shared Markdown + frontmatter"]
    Generator["generate-content.mjs"]
    Module["src/generated/commonloom-content.ts"]
    Svelte["Svelte component"]
    Browser["Rendered app"]

    Markdown --> Generator --> Module --> Svelte --> Browser
```

## Commonloom Step

```json
{
  "scripts": {
    "generate": "node ../shared/scripts/generate-content.mjs .",
    "dev": "npm run generate && vite",
    "build": "npm run generate && vite build",
    "preview": "npm run generate && vite preview"
  }
}
```

The generator compiles the shared Markdown and exports records like:

```ts
export const commonloomDocuments = [
  {
    "id": "integration-note",
    "title": "Integration Checklist",
    "bodyHtml": "<h2>Integration Checklist</h2>...",
    "trace": {
      "contentHash": "c82a2eb9dc90...",
      "headings": [{ "label": "Integration Checklist" }]
    }
  }
] as const;
```

## Svelte Glue

Svelte imports the generated content in the component script:

```svelte
<script lang="ts">
  import {
    commonloomAssetBasePath,
    commonloomDiagnostics,
    commonloomDocuments,
  } from './generated/commonloom-content';

  const compiledDocument = commonloomDocuments[0];
</script>
```

Svelte renders Commonloom HTML with `{@html ...}`:

```svelte
<article class="commonloom-card commonloom-rendered">
  {@html compiledDocument.bodyHtml}
</article>
```

The same trace fields drive the metadata panel:

```svelte
<dd>{compiledDocument.trace.contentHash.slice(0, 12)}</dd>
<dd>{compiledDocument.trace.headings.length}</dd>
<dd>{compiledDocument.trace.links.length}</dd>
<dd>{commonloomDiagnostics.length}</dd>
```

## Adapter Notes

- Svelte owns component state and the `{@html ...}` rendering boundary.
- Commonloom owns the generated `bodyHtml` and trace data.
- The example keeps content, assets, and SCSS shared with the other adapters.

