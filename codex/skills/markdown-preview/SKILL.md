---
name: markdown-preview
description: Open a local Markdown file as a styled HTML preview in the browser, including tables, code blocks, and Mermaid diagrams. Use for $markdown-preview, Markdown 미리보기, or requests to preview a document just created. Produces a static snapshot rather than a live editor or PDF.
license: Apache-2.0
---

# Markdown Preview

Preview a Markdown file using the bundled rp1-derived HTML templates.

## Workflow

1. Resolve the file explicitly named by the user. If no path is given, use the
   user-facing Markdown document most recently created or discussed in this
   conversation, excluding this skill's setup files unless explicitly requested.
   Ask only if the target is still ambiguous.
2. Resolve this skill directory from the loaded `SKILL.md` path. Run the bundled
   script from the user's workspace so relative input paths keep their meaning:

   ```bash
   python3 /absolute/path/to/markdown-preview/scripts/preview.py "/path/to/document.md" --no-open
   ```

3. Use `ego-browser` for browser opening and refresh. Run `ego-browser skill`
   and follow its installed guide, then execute browser operations through
   `ego-browser nodejs`. This is a shell CLI: the absence of browser MCP tools
   does not mean it is unavailable. See [Ego browser tab reuse](#ego-browser-tab-reuse).
   Read `previewUrl` from the JSON result and find a tab with that exact URL
   (ignore only a fragment). Do not match by title or Markdown basename.
   - If found, reload that tab so it reads the updated HTML; retain it for the user.
   - If absent, open `previewUrl` once and retain the resulting tab for the user.
   - Only after an actual `ego-browser` command fails and the installed guide's
     applicable diagnostics have been followed, report the command and concrete
     failure. An existing tab in Dia or another browser is not an Ego Lite tab;
     explain that distinction rather than claiming no browser connection exists.
     For an initial preview, the script without `--no-open` can launch the default browser. For a repeated preview, leave the updated HTML
     at the same path and report that the existing tab needs a manual refresh;
     do not invoke the launcher again merely to refresh it.
   The standalone launcher cannot guarantee tab reuse. Do not treat the presence
   of an HTML file as evidence that a browser tab is still open.
4. Report the source and actual outcome: opened, refreshed, or generated with
   manual refresh required. `browserOpened: false` from `--no-open` describes
   only the script, not subsequent connector actions. Verify updated page
   content after a connector refresh before claiming it succeeded.
5. After edits, repeat the generation and tab lookup. This is a static HTML
   snapshot, not a live-reloading server or the Neovim `:MarkdownPreview` command.

## Ego browser tab reuse

Keep one TaskSpace for the preview goal and record its `spaceId` in conversation
context. On subsequent invocations, reuse that space using the installed guide's
entry procedure (`listTaskSpaces`, then claim a previously finished user-owned
space belonging to this goal). Do not create a new space on every preview.
After claiming, adopt the retained tab again because old page labels have ended.
Search `task.tabs()` within that space; it does not enumerate Dia or all spaces.
If a prior space cannot be identified from context, report that limitation rather
than declaring the browser disconnected or claiming an unrelated user's space.

After resolving `task` and `previewUrl`, use the documented APIs:

```javascript
const match = (await task.tabs()).find(t => t.url.split("#")[0] === previewUrl);
let page;
if (match) {
  page = match.label ? task.page(match.label) : await task.adopt(match.page);
  await page.reload();
} else {
  // A newly created space already contains a blank p1; reuse it.
  const blank = (await task.tabs()).find(t =>
    t.label && t.openedBy !== "unknown" &&
    ["about:blank", "chrome://newtab/"].includes(t.url));
  page = blank ? task.page(blank.label) : await task.newPage();
  await page.goto(previewUrl);
}
console.log({ spaceId: task.spaceId, page: page.label });
console.log(await page.snapshot());
```

Check that the snapshot contains the updated document content. In a separate
last browser call, follow the guide's `finish({ keep: [pageLabel] })` procedure
so the result remains visible and can be reclaimed on the next invocation.
`--no-open` is for HTML generation; it is not a reason to skip these browser steps.

## Options

- `--theme github` (default), `--theme dark`, or `--theme minimal`.
- `--title "Document title"` sets the browser tab title.
- `--no-open` creates the preview without launching the browser, for validation
  or when the user only requests the HTML artifact.

For pasted Markdown, write it to a temporary `.md` file and preview that file.
Wrap standalone Mermaid source in a `mermaid` code fence before previewing it.

## Behavior

- Requires Python 3; no Python packages or rp1 CLI installation are needed.
- Reuse `scripts/preview.py` and [TEMPLATES.md](TEMPLATES.md), rather than building
  a new renderer for each invocation.
- Source files are read without editing or saving an open editor buffer. Output
  is an HTML file in the system temporary directory, with mode 0600. Its stable
  path is keyed by the resolved source path and user home; reruns atomically
  replace it, including theme/title changes. Symlink aliases reuse the same
  preview; identically named documents in different directories remain separate.
  Temp cleanup or moving the source can invalidate an earlier preview URL.
- HTML rendering uses version-pinned marked.js, DOMPurify, Mermaid, and, for
  GitHub/dark themes, Prism from jsDelivr. Network access is needed to load them;
  do not describe the preview as fully offline or as containing embedded libraries.
- Mermaid validation happens during browser rendering. Do not claim a separate
  CLI validation happened, or rewrite the user's diagrams merely to preview them.
- Relative links and images resolve from the source document's directory.
- If generation fails, report the actual error. If the browser cannot be opened,
  provide the generated HTML path instead of claiming it was shown.

## Provenance

Adapted from [rp1-run/rp1 markdown-preview](https://github.com/rp1-run/rp1/tree/main/plugins/base/skills/markdown-preview).
See [NOTICE](NOTICE) for the source revision and changes, and [LICENSE](LICENSE)
for the upstream Apache-2.0 license.
