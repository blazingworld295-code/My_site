# SiteSmith — Website Builder

A Google Sites-inspired, browser-based website builder built with React, Tailwind CSS, Vite, and Lucide icons.

## Run locally

1. Install [Node.js](https://nodejs.org/) (18+ recommended).
2. Extract this ZIP and open a terminal in the project folder.
3. Run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite (usually http://localhost:5173).

To create a production build, run `npm run build`. The output is written to `dist/`.

## Included

- Multiple pages: create, rename, duplicate, reorder, delete, and switch pages.
- Content blocks: headings, text, hero, image, button, divider, columns, forms, maps, video, iframe embeds, and Google Workspace embed placeholders.
- Block controls: select, move up/down, and delete.
- Theme panel: color presets, custom colors, top/side navigation, header styles, and font choices.
- Preview mode: desktop, tablet, and mobile viewport widths.
- Share dialog: internal/external access setting and copyable local share URL.
- Undo/redo for project changes.
- Automatic localStorage persistence.

## Important demo limitations

This is a front-end prototype. Changes are saved in the current browser only. The share URL is a convenient local link, not a hosted public website. Internal access is a UI preference only; real authentication, organization permissions, cloud publishing, and form submission require a backend. Some Google Workspace and third-party embed URLs may reject iframe embedding due to provider security settings. Use provider-generated embed URLs where available.
