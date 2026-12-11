# AGENTS.md

This repository is a collection of small, single-file HTML tools, published with GitHub Pages at https://ricardogffcouto.github.io/tools/.

## Source

The approach follows Simon Willison's "Useful patterns for building HTML tools" (10 December 2025):
https://simonwillison.net/2025/Dec/10/html-tools

His collection, https://tools.simonwillison.net (source: https://github.com/simonw/tools), is the reference for style and scope. When a tool there already solves a similar problem, read its source before writing a new one.

## What belongs here

A tool earns a place when the same manual job has been done more than once in other projects (a script copied with small changes, the same Python/shell glue rewritten). Name the repeated work in the commit message that adds the tool.

It does not belong here if it needs a server-side secret, a logged-in session on a third-party site, or an API that blocks browser requests (no CORS). Those stay as scripts in their own projects.

## Rules for building a tool

1. **One file.** `name.html` at the repository root with inline CSS and JavaScript. No React, no JSX, no build step, no package.json.
2. **Dependencies from a CDN, pinned.** Only when a library saves real work. Use exact versions from cdn.jsdelivr.net or cdnjs.cloudflare.com (e.g. `@huggingface/transformers@3.8.1`), never a floating tag. A provider's official embed script (e.g. the YouTube IFrame API from youtube.com) is fine when the tool exists to use that provider.
3. **Small.** A few hundred lines. If a tool keeps growing, split it into two tools.
4. **Data in, data out.** Accept paste, file open (`<input type="file">`) or drag and drop. Give results back with a Copy button and/or a download. Files are read locally and never uploaded unless the tool says so.
5. **State.**
   - Shareable state goes in the URL (query string or hash).
   - API keys and work in progress go in `localStorage`, prefixed with the tool name (`transcribe.apiKey`). Wrap access in try/catch; the tool must work when storage is unavailable.
   - Never hard-code keys, tokens, client data or personal data.
6. **Calling APIs.** Only from the browser, only CORS-enabled endpoints, only with keys the user enters. Say on the page what is sent where.
7. **Works on a phone.** Viewport meta tag, fluid layout, 16px side gutters, no horizontal scroll. Respect `prefers-color-scheme` for dark mode.
8. **Plain look.** System font, CSS variables for colors, no frameworks. A heading, a one-line description of what goes in and what comes out, then the tool.
9. **Heavy work off the main thread.** Long computations (models, WebAssembly) run in a Web Worker so the page stays responsive, with visible progress and a way to cancel.
10. **Index.** Add every new tool to `index.html` and `README.md` with a one-line description.

## Verifying a change

Serve the folder (`python3 -m http.server`) and exercise the tool in a real browser with a real input before committing. Check the browser console for errors. For tools that load models or call APIs, test the path that runs without a key at least once.

## Publishing

Push to `main`. GitHub Pages deploys from the `main` branch root. The repository is public: review every diff for secrets and private data before pushing.
