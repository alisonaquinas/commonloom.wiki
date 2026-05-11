# What Is CommonLoom?

Commonloom is a TypeScript library for turning Markdown files into clean,
validated content records that an app can render.

If you are newer to web development, think of it as a content preparation step:

```mermaid
flowchart LR
    Markdown["Markdown files"]
    Commonloom["Commonloom"]
    Records["Content records"]
    App["Your app or framework"]

    Markdown --> Commonloom --> Records --> App
```

Commonloom does not replace React, Vue, Svelte, Next.js, Angular, or Node. It
prepares content before those tools display it.

## The Problem It Solves

Markdown is easy to write, but apps usually need more than raw Markdown text.

An app may need:

- the page title from frontmatter
- safe HTML to render
- links that match the app's routes
- image references that actually exist
- headings for tables of contents
- diagnostics when something is wrong
- a content hash for traceability

Commonloom collects that work into one reusable pipeline.

## What Commonloom Produces

Commonloom reads Markdown and returns records. A record is a plain JavaScript
object with the content and metadata your app can use.

Example shape:

```ts
{
  manifest: {
    id: "welcome",
    sourcePath: "welcome.md"
  },
  frontmatter: {
    title: "Commonloom Across Frameworks"
  },
  bodyHtml: "<h2>Commonloom Across Frameworks</h2>...",
  sourceTrace: {
    markdownPath: "welcome.md",
    contentHash: "de29887a...",
    headings: [],
    links: [],
    images: []
  },
  diagnostics: []
}
```

The exact app-facing shape can be adapted. In the examples, a small generator
turns Commonloom output into `src/generated/commonloom-content.ts`.

## What Commonloom Owns

Commonloom is responsible for generic content work:

| Commonloom handles | Meaning |
| --- | --- |
| Markdown parsing | Reads Markdown text and frontmatter. |
| HTML rendering | Produces static HTML from Markdown. |
| Source traces | Tracks headings, links, images, and content hashes. |
| Media checks | Verifies local image references stay inside the media root. |
| Diagnostics | Reports consistent errors, warnings, and info messages. |
| Adapter hooks | Lets your app decide how project-specific links resolve. |

## What Your App Owns

Your app still decides how the content appears.

| Your app handles | Example |
| --- | --- |
| Routes | `/docs/getting-started` |
| Components | React, Vue, Svelte, Angular, or plain HTML |
| Styling | CSS, SCSS, design system classes |
| Generated files | Where compiled records are written |
| Navigation | Menus, sidebars, breadcrumbs |

> [!IMPORTANT]
> Commonloom is intentionally adapter-neutral. It prepares content, but it does
> not decide your product routes or framework components.

## When To Use It

Commonloom is useful when:

- you keep content in Markdown
- more than one app or framework needs the same content
- you want consistent validation before rendering
- you need trace data for links, images, headings, or content hashes
- you want your framework code to stay focused on display logic

## Where To Go Next

- [[How Does It Work]]
- [[React Integration]]
- [[Vue Integration]]
- [[Svelte Integration]]
- [[Next.js Integration]]
- [[Angular Integration]]
- [[Node Integration]]

