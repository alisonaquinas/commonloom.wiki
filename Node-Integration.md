# Node Integration

Reference application note for integrating Commonloom without a browser framework.

> [!NOTE]
> Verified against `alisonaquinas/commonloom` `develop` at `e1c88e6` on May 11, 2026.

## Result

![Node Commonloom example](screenshots/node.png)

| Item | Value |
| --- | --- |
| Example source | [`examples/node`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/node) |
| Runtime | Node.js static HTML builder |
| Content source | [`examples/shared/content`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/shared/content) |
| Build script | [`examples/node/src/build-static.mjs`](https://github.com/alisonaquinas/commonloom/blob/develop/examples/node/src/build-static.mjs) |
| Screenshot captured from | `http://127.0.0.1:4306` |

## Worked Run

```bash
npm install
npm run build
npm run build --workspace @commonloom/example-node
PORT=4306 npm run preview --workspace @commonloom/example-node
```

On Windows PowerShell, set the preview port like this:

```powershell
$env:PORT = "4306"
npm run preview --workspace @commonloom/example-node
```

The verified build wrote `examples/node/dist/index.html`.

## Integration Flow

```mermaid
flowchart LR
    Markdown["Shared Markdown + frontmatter"]
    Build["src/build-static.mjs"]
    HTML["dist/index.html"]
    Preview["src/preview.mjs"]
    Browser["Rendered static page"]

    Markdown --> Build --> HTML --> Preview --> Browser
```

## Commonloom Step

The Node example calls `compileCommonloom` directly inside its static build script:

```js
import { compileCommonloom } from 'commonloom';

const result = await compileCommonloom({
  copyRoot: contentRoot,
  mediaRoot: assetRoot,
  manifests: contentFiles.map((fileName) => ({
    id: fileName.replace(/\.md$/, ''),
    sourcePath: fileName,
  })),
  html: {
    allowInlineHtml: false,
  },
});
```

The script also compiles shared Sass and copies shared assets:

```js
const css = sass.compile(stylePath, { style: 'expanded' }).css;
await writeFile(join(outputRoot, 'styles.css'), css, 'utf8');

for (const assetName of await readdir(assetRoot)) {
  await copyFile(join(assetRoot, assetName), join(outputAssetRoot, assetName));
}
```

## Node Glue

Node renders the first compiled document into a full static HTML shell:

```js
const [document] = result.documents;
const body = document
  ? renderDocument(document, result.diagnostics.length)
  : '<h1>No Commonloom content generated.</h1>';

await writeFile(join(outputRoot, 'index.html'), html, 'utf8');
```

The HTML renderer uses Commonloom's body HTML and escapes frontmatter-derived text:

```js
<article class="commonloom-card commonloom-rendered">
${indent(document.bodyHtml, 12)}
</article>

<dd>${escapeHtml(document.sourceTrace.contentHash.slice(0, 12))}</dd>
```

## Adapter Notes

- This example is the clearest baseline for non-framework integration.
- Commonloom is called directly, not through a generated TypeScript module.
- The preview server is intentionally small and serves only files inside `dist/`.

