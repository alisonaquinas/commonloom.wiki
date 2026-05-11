# Commonloom Wiki

Welcome to the Commonloom project wiki.

> [!NOTE]
> This page is a starter map. Replace placeholders as the project docs settle.

## Start Here

| Area | Purpose | Status |
| --- | --- | --- |
| [[What is CommonLoom]] | High-level introduction for newer developers | Draft |
| [[How Does It Work]] | Beginner-friendly compile pipeline walkthrough | Draft |
| [[Getting Started]] | Local setup, first run, and common development workflows | Planned |
| [[Architecture]] | System shape, major components, and data flow | Planned |
| [[Operations]] | Deployment, configuration, monitoring, and maintenance notes | Planned |
| [[Contributing]] | Contribution process, review expectations, and documentation standards | Planned |
| [[FAQ]] | Short answers to recurring project questions | Planned |

## Reference Application Notes

| Framework | Page | Example |
| --- | --- | --- |
| React + Vite | [[React Integration]] | [`examples/react`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/react) |
| Vue + Vite | [[Vue Integration]] | [`examples/vue`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/vue) |
| Svelte + Vite | [[Svelte Integration]] | [`examples/svelte`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/svelte) |
| Next.js | [[Next.js Integration]] | [`examples/nextjs`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/nextjs) |
| Angular | [[Angular Integration]] | [`examples/angular`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/angular) |
| Node | [[Node Integration]] | [`examples/node`](https://github.com/alisonaquinas/commonloom/tree/develop/examples/node) |

## Documentation Goals

- Make the project easy to understand without reading the whole codebase.
- Keep setup and troubleshooting steps reproducible.
- Capture decisions, tradeoffs, and operational knowledge while they are fresh.
- Link back to source files, issues, pull requests, and releases where useful.

## Suggested Wiki Structure

```mermaid
flowchart TD
    Home["Home"]
    Overview["Overview"]
    GettingStarted["Getting Started"]
    Architecture["Architecture"]
    Operations["Operations"]
    Contributing["Contributing"]
    FAQ["FAQ"]

    Home --> Overview
    Home --> GettingStarted
    Home --> Architecture
    Home --> Operations
    Home --> Contributing
    Home --> FAQ
```

## First Pass Checklist

- [ ] Define the project overview.
- [ ] Document local setup.
- [ ] Add a basic architecture map.
- [ ] Capture required environment variables and configuration.
- [ ] Add contribution and review guidance.
- [ ] Create a troubleshooting section from real issues.

## Page Template

Use this lightweight shape for new wiki pages:

```markdown
# Page Title

> [!TIP]
> One sentence explaining when to use this page.

## Summary

Short context.

## Details

Concrete steps, diagrams, tables, or examples.

## Related

- [[Home]]
- Link to relevant issue, pull request, release, or source file.
```

<details>
<summary>Maintenance Notes</summary>

- Prefer wiki links like `[[Getting Started]]` for internal pages.
- Prefer concrete examples over broad descriptions.
- Keep tables narrow enough to scan on GitHub.
- Use alerts sparingly for warnings, tips, and important project notes.

</details>
