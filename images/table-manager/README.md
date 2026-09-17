# Table Manager wiki screenshots

These screenshots replace the Table Manager UI images in the GitHub wiki. The
wiki is a separate Git repository from `vpx-standalone-alp4k`.

- `review.html`: side-by-side original and replacement screenshots.
- `review.json`: inventory of every image URL, including responsive sources,
  its wiki pages, and whether it was replaced or retained.
- `*-capture.json`: development-server routes, stable track, and highlight boxes.

Captures use the real Vue frontend with its MSW fixtures, Chromium, a 1600 × 1000
viewport, and the dark theme. The Mock Settings drawer/handle and Vue development
controls are hidden. Uploads use the existing install-rehearsal mock; no table
files or installation requests are sent to a cabinet. File examples add the
optional global INI and table.ini template to the screenshot session only.

To recreate them, start the frontend development server from
`vpx-filebrowser/frontend` with `pnpm exec vite --mode development --host
127.0.0.1 --port 5174 --strictPort`. In another terminal, in the same directory,
run `node scripts/capture-wiki-screenshots.mjs PHASE` for each phase in order:
`wizard`, `updates`, `manual`, `files`, `extras`, `install`, `baywatch-guide`.

Set `SCREENSHOT_CHROMIUM_PATH`, `WIKI_SCREENSHOT_URL`, or
`WIKI_SCREENSHOT_OUTPUT` to override the local defaults. The capture script is
maintained in the frontend repository. It can also capture a few unlinked
reference views; only the images named in `review.json` are used by wiki pages.

Image URLs use the GitHub wiki raw-content host so they work in both GitHub Wiki
and the existing MkDocs mirror. Images and Markdown must be published together.
External websites, native operating-system dialogs, cabinet photos/gameplay,
code examples, and decorative artwork retain their original images.
