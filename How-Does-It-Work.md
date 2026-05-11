# How Does It Work?

Commonloom runs a compile step. That step reads Markdown files, checks them,
renders HTML, and returns records your app can use.

At a high level:

```mermaid
flowchart TD
    Manifest["Manifest entries"]
    Files["Markdown files"]
    Parse["Parse Markdown + frontmatter"]
    Trace["Create source trace"]
    Render["Render safe HTML"]
    Resolve["Resolve links + validate media"]
    Output["Compiled documents + diagnostics"]

    Manifest --> Files
    Files --> Parse
    Parse --> Trace
    Parse --> Render
    Trace --> Resolve
    Render --> Output
    Resolve --> Output
```

## The Main Function

Most integrations start with `compileCommonloom`.

```ts
import { compileCommonloom } from "commonloom";

const result = await compileCommonloom({
  copyRoot: "content",
  mediaRoot: "assets",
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

The result contains:

| Field | Meaning |
| --- | --- |
| `documents` | The compiled Markdown records. |
| `diagnostics` | Problems or notes found during the compile step. |

## Step 1: Tell Commonloom What To Compile

Commonloom uses manifest entries. A manifest entry says, "compile this source
file and give it this id."

```ts
{
  id: "welcome",
  sourcePath: "welcome.md"
}
```

The manifest does not have to describe your whole website. It only needs enough
information for Commonloom to find and identify the Markdown file.

## Step 2: Read Markdown Safely

Commonloom resolves Markdown paths inside `copyRoot`.

That matters because it helps prevent accidental reads outside the expected
content folder.

```ts
{
  copyRoot: "examples/shared/content",
  mediaRoot: "examples/shared/assets"
}
```

If a file is missing or outside the allowed root, Commonloom returns a diagnostic
instead of pretending everything worked.

## Step 3: Parse Frontmatter And Markdown

Markdown files can include frontmatter at the top:

```markdown
---
title: Commonloom Across Frameworks
summary: A shared Commonloom example rendered by multiple TypeScript stacks.
---

## Commonloom Across Frameworks

Commonloom compiles Markdown before a framework sees the content.
```

Commonloom separates:

- frontmatter, such as `title` and `summary`
- Markdown body content
- headings, links, and images found in the source

## Step 4: Render HTML

Commonloom turns the Markdown body into HTML.

Example:

```markdown
## Integration Checklist

1. Import Commonloom.
2. Compile shared Markdown.
```

Becomes:

```html
<h2>Integration Checklist</h2>
<ol>
  <li>Import Commonloom.</li>
  <li>Compile shared Markdown.</li>
</ol>
```

By default, the examples set `allowInlineHtml: false`. That keeps authored
Markdown focused on Markdown instead of arbitrary inline HTML.

## Step 5: Create Trace Data

Trace data connects the output back to the source.

Commonloom records:

| Trace field | Why it helps |
| --- | --- |
| `contentHash` | Detects whether content changed. |
| `headings` | Supports tables of contents or anchor lists. |
| `links` | Lets an adapter validate or rewrite links. |
| `images` | Lets an adapter verify media references. |

This is useful when debugging. You can see what Commonloom found, not just what
HTML came out.

## Step 6: Let The App Resolve App-Specific Links

Commonloom knows how to find links. Your app knows what those links should mean.

That is why link resolution is a hook:

```ts
links: {
  resolveLink({ rawTarget }) {
    if (rawTarget.startsWith("./")) {
      return {
        kind: "internal",
        resolvedTarget: `#${rawTarget.replace(/^\.\/|\.md$/g, "")}`
      };
    }

    return {
      kind: "external",
      resolvedTarget: rawTarget
    };
  }
}
```

This keeps Commonloom generic. One app might turn `./intro.md` into `/docs/intro`;
another might turn it into `#intro`.

## Step 7: Render In Your Framework

After compilation, your app renders `bodyHtml`.

React and Next.js use:

```tsx
<article dangerouslySetInnerHTML={{ __html: compiledDocument.bodyHtml }} />
```

Vue uses:

```vue
<article v-html="compiledDocument.bodyHtml" />
```

Svelte uses:

```svelte
<article>{@html compiledDocument.bodyHtml}</article>
```

Angular uses:

```html
<article [innerHTML]="document.bodyHtml"></article>
```

Node can write the HTML directly into a static file.

## The Short Version

```mermaid
flowchart LR
    Author["Author writes Markdown"]
    Compile["Commonloom compiles it"]
    Check["Diagnostics report issues"]
    Render["App renders bodyHtml"]

    Author --> Compile --> Check --> Render
```

Commonloom is the content compiler. Your framework is still the renderer.

