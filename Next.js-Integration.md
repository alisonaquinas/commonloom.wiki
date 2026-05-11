# Next.js Integration

Reference application note for integrating Commonloom with Next.js app routing.

> [!NOTE]
> Verified against `alisonaquinas/commonloom` `develop` at `e1c88e6` on May 11, 2026.

## Result

![Next.js Commonloom example](screenshots/nextjs.png)

| Item | Value |
| --- | --- |
| Example source | [`examples/nextjs`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/nextjs) |
| Framework runner | Next.js app router |
| Content source | [`examples/shared/content`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/shared/content) |
| Shared generator | [`examples/shared/scripts/generate-content.mjs`](https://github.com/alisonaquinas/commonloom/blob/develop/examples/shared/scripts/generate-content.mjs) |
| Screenshot captured from | `http://127.0.0.1:4302` |

## Worked Run

```bash
npm install
npm run build
npm run build --workspace @commonloom/example-nextjs
npm run preview --workspace @commonloom/example-nextjs -- -H 127.0.0.1 -p 4302
```

The verified production build prerendered `/` as static content.

## Integration Flow

```mermaid
flowchart LR
    Markdown["Shared Markdown + frontmatter"]
    Generator["generate-content.mjs"]
    Module["src/generated/commonloom-content.ts"]
    Page["app/page.tsx"]
    Next["Next.js production app"]

    Markdown --> Generator --> Module --> Page --> Next
```

## Commonloom Step

```json
{
  "scripts": {
    "generate": "node ../shared/scripts/generate-content.mjs .",
    "dev": "npm run generate && next dev",
    "build": "npm run generate && next build",
    "preview": "npm run generate && next start",
    "start": "next start"
  }
}
```

The generator emits a static TypeScript module that the app route imports:

```ts
export const commonloomAssetBasePath = "/commonloom-assets";
export const commonloomDocuments = [
  {
    "id": "integration-note",
    "title": "Integration Checklist",
    "bodyHtml": "<h2>Integration Checklist</h2>...",
    "trace": {
      "contentHash": "c82a2eb9dc90..."
    }
  }
] as const;
```

## Next.js Glue

The app route imports the generated content from `../src/generated/commonloom-content`:

```tsx
import {
  commonloomAssetBasePath,
  commonloomDiagnostics,
  commonloomDocuments,
} from '../src/generated/commonloom-content';

const [compiledDocument] = commonloomDocuments;
```

It renders the compiled HTML with React's `dangerouslySetInnerHTML`:

```tsx
<article
  className="commonloom-card commonloom-rendered"
  dangerouslySetInnerHTML={{ __html: compiledDocument.bodyHtml }}
/>
```

The example also exposes trace and diagnostic counts:

```tsx
<dd>{compiledDocument.trace.contentHash.slice(0, 12)}</dd>
<dd>{compiledDocument.trace.headings.length}</dd>
<dd>{compiledDocument.trace.links.length}</dd>
<dd>{commonloomDiagnostics.length}</dd>
```

## Adapter Notes

- Next.js owns routing, production serving, and the app route component.
- Commonloom content is generated before `next dev`, `next build`, or `next start`.
- `next.config.mjs` sets the Turbopack root to the repository root so the workspace layout is understood.
