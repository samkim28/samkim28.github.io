# Technology Partner landing page

A standalone page for the exploratory business concept. It follows this site's plain HTML/CSS structure and adds no dependencies, build step, JavaScript or links to the personal site's navigation.

## Files and editing

- `index.html`: page metadata, copy, semantic sections and shared inline SVG icons. Edit the text directly in its labeled section; repeated services, examples, principles and plans use the same card structure.
- `../assets/css/technology-partner.css`: page-only styling, design tokens and responsive layouts. The original portfolio stylesheet is not loaded or changed.
- `favicon.svg`: the page's own geometric mark. “Technology Partner” is a descriptive working name, not an established business identity.

All three contact links use `/#contact`, the existing personal website contact section and its Formspree form. If a dedicated contact destination is added later, replace these three links. No email address or new contact form was invented.

## Preview

From the repository root:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open <http://127.0.0.1:4173/technology-partner>. The server redirects to `/technology-partner/`, whose `index.html` also supports direct navigation and refresh. Check the contact link at `/#contact` without submitting a test message.

## Validation

There is no package manifest, build command, automated test suite or custom deployment workflow in this repository. This is ready-to-serve static HTML and CSS.

Validated locally with a temporary Playwright script, Chromium (Brave), HTML Validate and axe-core; validation packages were installed outside the repository:

- HTML Validate's recommended rules pass; IDs are unique and all section anchors, SVG references and local resources resolve.
- `/technology-partner` redirects to `/technology-partner/`; direct navigation and refresh work.
- Layouts at 320, 390, 768, 1024 and 1440 pixels have no horizontal overflow.
- Desktop and mobile axe scans pass WCAG A/AA checks with no violations.
- Keyboard skip navigation, service navigation and reduced-motion support pass.
- All three contact CTAs resolve to the original Formspree-backed contact section.
- Metadata includes `noindex, nofollow`; the personal homepage and navigation are unchanged.
- Desktop and mobile screenshots were inspected for layout and typography.

These checks do not test message delivery or a live GitHub Pages deployment.

## Deploy

Commit and push these new files to the branch/folder configured in the repository's **Settings → Pages**. The current local branch is `master`; verify the Pages source before publishing. No routing configuration is needed: GitHub Pages serves `technology-partner/index.html` at <https://samkim28.github.io/technology-partner/> and redirects the path without the trailing slash. Once Pages finishes deploying, check direct navigation and refresh on the live URL.

The page deliberately includes `noindex, nofollow` metadata. This requests that search engines avoid indexing the page; it does not restrict access. Remove that tag only when ready for indexing.
