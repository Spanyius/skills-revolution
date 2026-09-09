# Skills (R)Evolution — standalone static website

No WordPress, PHP, build step, database, or content API is required. Every page contains its own complete navigation, main content, and footer; JavaScript only enhances interactions.

## Deployment

Upload the complete repository contents to the domain's public web directory, with `index.html` at its root. Keep the `assets/` directory, root stylesheets, and page folders. Set the server directory index to `index.html` (usually the default).

Do not upload only `index.html`: styles, images, and linked pages are separate files. Paths are relative to each page, so the same folder works at a domain root, in a subdirectory, or when opening `index.html` locally. Navigation explicitly links to each page's `index.html`. For an HTTP preview: `python3 -m http.server 8000`, then open `http://localhost:8000/`.

Primary editable pages are `index.html`, `about-us/index.html`, `contact/index.html`, and `conference-2022/index.html`, `conference-2024/index.html`, `conference-2025/index.html`, `conference-2026/index.html`. Their links use `/`, `/about-us/`, `/contact/`, and `/conference-YYYY/`.

The older filenames below remain complete standalone copies for existing links. Keep them in sync with the primary pages when editing content.

## Pages

- `skills-revolution-2027-homepage.html` — 2027 Stuttgart homepage
- `skills-revolution-about-us.html` — About Us
- `skills-revolution-contact.html` — Contact
- `skills-revolution-conference-2022.html` — 2022 conference archive
- `skills-revolution-conference-2024.html` — 2024 conference archive
- `skills-revolution-conference-2025.html` — 2025 conference archive
- `skills-revolution-conference-2026.html` — 2026 conference archive

## Styling

- `skills-revolution-redesign.css` — shared component stylesheet.
- `assets/skills-revolution-redesign.css` — additional site styling. Pages link the root stylesheet first, then this file; keep both.
- `assets/navigation.css` and `assets/static-site.css` — navigation and no-JavaScript fallback.

`assets/site.js` enhances menus, archive programmes, and the contact form. Conference scripts enhance partner presentation and maps. No script fetches the main page content. External maps require an internet connection.

The contact form opens the visitor's email application, rather than sending through a server. The contact email link works independently of JavaScript. Server-side mail delivery would require a separate service.
