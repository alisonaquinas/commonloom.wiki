# React Integration

Reference application note for integrating Commonloom with React and Vite.

> [!NOTE]
> Verified against `alisonaquinas/commonloom` `develop` at `e1c88e6` on May 11, 2026.

## Result

![React Commonloom example](screenshots/react.png)

| Item | Value |
| --- | --- |
| Example source | [`examples/react`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/react) |
| Framework runner | Vite |
| Content source | [`examples/shared/content`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/shared/content) |
| Shared generator | [`examples/shared/scripts/generate-content.mjs`](https://github.com/alisonaquinas/commonloom/blob/develop/examples/shared/scripts/generate-content.mjs) |
| Screenshot captured from | `http://127.0.0.1:4301` |

## Worked Run

From a source checkout, build the Commonloom package first so workspace examples can import the package entrypoint:

```bash
npm install
npm run build
npm run build --workspace @commonloom/example-react
npm run preview --workspace @commonloom/example-react -- --host 127.0.0.1 --port 4301
```

The verified build generated `examples/react/src/generated/commonloom-content.ts`, then Vite produced the production `dist/` bundle.

## Integration Flow

```mermaid
flowchart LR
    Markdown["Shared Markdown + frontmatter"]
    Generator["generate-content.mjs"]
    Module["src/generated/commonloom-content.ts"]
    React["React component"]
    Browser["Rendered app"]

    Markdown --> Generator --> Module --> React --> Browser
```

## Commonloom Step

The React example does not parse Markdown in React. It runs the shared generator before dev, build, and preview:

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

The generator calls `compileCommonloom`, copies shared assets into `public/commonloom-assets`, and writes a TypeScript module:

```ts
export const commonloomAssetBasePath = "/commonloom-assets";
export const commonloomDocuments = [
  {
    "id": "integration-note",
    "title": "Integration Checklist",
    "bodyHtml": "<h2>Integration Checklist</h2>...",
    "trace": {
      "contentHash": "c82a2eb9dc90...",
      "headings": [{ "label": "Integration Checklist" }],
      "links": []
    }
  }
] as const;
export const commonloomDiagnostics = [] as const;
```

## React Glue

React imports the generated records and renders the compiled HTML with `dangerouslySetInnerHTML`:

```tsx
import {
  commonloomAssetBasePath,
  commonloomDiagnostics,
  commonloomDocuments,
} from './generated/commonloom-content';

const [compiledDocument] = commonloomDocuments;

<article
  className="commonloom-card commonloom-rendered"
  dangerouslySetInnerHTML={{ __html: compiledDocument.bodyHtml }}
/>
```

The metadata panel reads from the Commonloom trace:

```tsx
<dd>{compiledDocument.trace.contentHash.slice(0, 12)}</dd>
<dd>{compiledDocument.trace.headings.length}</dd>
<dd>{compiledDocument.trace.links.length}</dd>
<dd>{commonloomDiagnostics.length}</dd>
```

## Adapter Notes

- Commonloom owns Markdown, frontmatter, rendered HTML, diagnostics, and source traces.
- React owns component layout, asset URL composition, and the decision to render trusted generated HTML.
- The shared stylesheet is pulled through `src/styles.scss`, which uses `../../shared/styles/commonloom-example`.

