# Angular Integration

Reference application note for integrating Commonloom with Angular.

> [!NOTE]
> Verified against `alisonaquinas/commonloom` `develop` at `e1c88e6` on May 11, 2026.

## Result

![Angular Commonloom example](screenshots/angular.png)

| Item | Value |
| --- | --- |
| Example source | [`examples/angular`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/angular) |
| Framework runner | Angular CLI |
| Content source | [`examples/shared/content`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/shared/content) |
| Shared generator | [`examples/shared/scripts/generate-content.mjs`](https://github.com/alisonaquinas/commonloom/blob/develop/examples/shared/scripts/generate-content.mjs) |
| Screenshot captured from | `http://127.0.0.1:4305` |

## Worked Run

```bash
npm install
npm run build
npm run build --workspace @commonloom/example-angular
npm run preview --workspace @commonloom/example-angular -- --host 127.0.0.1 --port 4305
```

The verified Angular build wrote `dist/commonloom-angular-example`.

## Integration Flow

```mermaid
flowchart LR
    Markdown["Shared Markdown + frontmatter"]
    Generator["generate-content.mjs"]
    Module["src/generated/commonloom-content.ts"]
    Component["Standalone Angular component"]
    Browser["Rendered app"]

    Markdown --> Generator --> Module --> Component --> Browser
```

## Commonloom Step

```json
{
  "scripts": {
    "generate": "node ../shared/scripts/generate-content.mjs .",
    "dev": "npm run generate && ng serve",
    "build": "npm run generate && ng build",
    "preview": "npm run generate && ng serve --configuration=production"
  }
}
```

The generated module is imported by Angular like any other TypeScript dependency:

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

## Angular Glue

Angular imports the generated records into a standalone component:

```ts
import {
  commonloomAssetBasePath,
  commonloomDiagnostics,
  commonloomDocuments,
} from './generated/commonloom-content';

class CommonloomExampleComponent {
  readonly assetBasePath = commonloomAssetBasePath;
  readonly compiledDocument = commonloomDocuments[0] ?? null;
  readonly diagnosticsCount = commonloomDiagnostics.length;
}
```

The template renders the Commonloom body with Angular property binding:

```html
<article
  class="commonloom-card commonloom-rendered"
  [innerHTML]="document.bodyHtml"
></article>
```

Trace values are displayed with normal Angular interpolation:

```html
<dd>{{ document.trace.contentHash.slice(0, 12) }}</dd>
<dd>{{ document.trace.headings.length }}</dd>
<dd>{{ document.trace.links.length }}</dd>
<dd>{{ diagnosticsCount }}</dd>
```

## Adapter Notes

- Angular owns the standalone component and `[innerHTML]` binding.
- `angular.json` copies `public/` assets, so generated Commonloom assets are served from `/commonloom-assets`.
- Production preview uses `ng serve --configuration=production`.

