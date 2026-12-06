# Wiki authoring instructions

These guidelines apply to all pages in the Ezra Bible App wiki.

## Page structure and links

- Write concise, task-focused Markdown and use descriptive headings.
- Link to other wiki pages with relative page links, such as `[Startup sequence](Startup-sequence)`. Use external URLs for resources outside the wiki.
- Keep page links aligned with the actual wiki page names. When adding, renaming, or removing a page, update every affected link in `Home.md`, `_Sidebar.md`, and related pages.
- Keep `Home.md` as a concise introduction and outline of top-level wiki pages. List each top-level page from `_Sidebar.md` once, in the same order, but do not include second-level or deeper sidebar items.
- Keep `_Sidebar.md` as the complete navigation: include child pages indented beneath their parent page and maintain a clear hierarchy.
- When a page has related subpages, make its landing page summarize the topic and link to those subpages.

## Accuracy and maintenance

- Base technical descriptions on the source repository and current wiki content; do not invent behavior or silently leave outdated links.
- Use the current source repository URLs under `https://github.com/ezra-bible-app/ezra-bible-app/` when linking to source files.
- Preserve existing useful content when reorganizing pages, and avoid unrelated edits.
- For documentation-only changes, verify internal links and run `git diff --check`; do not run application builds or tests unless the change requires them.
