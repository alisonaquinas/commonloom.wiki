# Vue Integration

Reference application note for integrating Commonloom with Vue and Vite.

> [!NOTE]
> Verified against `alisonaquinas/commonloom` `develop` at `e1c88e6` on May 11, 2026.

## Result

![Vue Commonloom example](screenshots/vue.png)

| Item | Value |
| --- | --- |
| Example source | [`examples/vue`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/vue) |
| Framework runner | Vite |
| Content source | [`examples/shared/content`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/shared/content) |
| Shared generator | [`examples/shared/scripts/generate-content.mjs`](https://github.com/alisonaquinas/commonloom/blob/develop/examples/shared/scripts/generate-content.mjs) |
| Screenshot captured from | `http://127.0.0.1:4303` |

## Worked Run

```bash
npm install
npm run build
npm run build --workspace @commonloom/example-vue
npm run preview --workspace @commonloom/example-vue -- --host 127.0.0.1 --port 4303
```

The Vue build runs `vue-tsc -b` before `vite build`, so the generated Commonloom module is type-checked as part of the example.

## Integration Flow

```mermaid
flowchart LR
    Markdown["Shared Markdown + frontmatter"]
    Generator["generate-content.mjs"]
    Module["src/generated/commonloom-content.ts"]
    Vue["Vue SFC"]
    Browser["Rendered app"]

    Markdown --> Generator --> Module --> Vue --> Browser
```

## Commonloom Step

```json
{
  "scripts": {
    "generate": "node ../shared/scripts/generate-content.mjs .",
    "dev": "npm run generate && vite",
    "build": "npm run generate && vue-tsc -b && vite build",
    "preview": "npm run generate && vite preview"
  }
}
```

The generated module exports framework-neutral records:

```ts
export const commonloomAssetBasePath = "/commonloom-assets";
export const commonloomDocuments = [
  {
    "id": "integration-note",
    "title": "Integration Checklist",
    "summary": "The same checklist is rendered by every framework example.",
    "bodyHtml": "<h2>Integration Checklist</h2>..."
  }
] as const;
```

## Vue Glue

Vue imports the generated records in `<script setup>`:

```vue
<script setup lang="ts">
import {
  commonloomAssetBasePath,
  commonloomDiagnostics,
  commonloomDocuments,
} from './generated/commonloom-content';

const compiledDocument = commonloomDocuments[0];
</script>
```

The compiled Commonloom HTML is rendered with `v-html`:

```vue
<article
  class="commonloom-card commonloom-rendered"
  v-html="compiledDocument.bodyHtml"
/>
```

Trace metadata stays plain template data:

```vue
<dd>{{ compiledDocument.trace.contentHash.slice(0, 12) }}</dd>
<dd>{{ compiledDocument.trace.headings.length }}</dd>
<dd>{{ compiledDocument.trace.links.length }}</dd>
<dd>{{ commonloomDiagnostics.length }}</dd>
```

## Adapter Notes

- Vue owns the single-file component and the `v-html` rendering boundary.
- Commonloom output is generated before Vite starts or builds.
- Shared visual treatment is imported through `src/styles.scss`.

