# Technology Partner landing page

A standalone page for the exploratory business concept. It follows this site's plain HTML/CSS structure and adds no dependencies, build step or JavaScript. The personal homepage links here through “Services” in its navigation and a small-business callout in its About section.

## Files and editing

- `index.html`: page metadata, copy, semantic sections and shared inline SVG icons. Edit the text directly in its labeled section; repeated services, examples, principles and plans use the same card structure.
- `../assets/css/technology-partner.css`: page-only styling, design tokens and responsive layouts. The original portfolio stylesheet is not loaded or changed.
- `favicon.svg`: the page's own geometric mark. “Technology Partner” is a descriptive working name, not an established business identity.

The theme follows the personal site: cream paper (`#f5f2e9`), cobalt blue (`#203cc5`), Arial, local Instrument Serif italic headings, monospace labels, square borders and offset shadows. Styling stays in the page-only stylesheet so the personal site is unaffected.

The header and hero contact links open `#contact` on this page. Its accessible, native HTML form reuses the personal website’s existing Formspree endpoint (`https://formspree.io/f/mgakzgyj`), with a subject identifying Technology Partner inquiries. No new contact service or email address is needed. If the endpoint changes, update the form’s `action` here and on the personal website.

The page introduces three illustrative problems, then groups services into finding better tools, making everyday work easier and keeping things running. A short introduction to Sam uses information already on the personal website. The stated support scope covers business software and workflows; hardware repair, network maintenance, specialist cybersecurity and emergency IT support are excluded.

## Preview

From the repository root:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open <http://127.0.0.1:4173/technology-partner>. The server redirects to `/technology-partner/`, whose `index.html` also supports direct navigation and refresh. Contact links stay on the landing page. Avoid sending test submissions to the live Formspree endpoint.

## Validation

There is no package manifest, build command, automated test suite or custom deployment workflow in this repository. This is ready-to-serve static HTML and CSS.

Validated locally with a temporary Playwright script, Chromium (Brave), HTML Validate and axe-core; validation packages were installed outside the repository:

- HTML Validate's recommended rules pass; IDs are unique and all section anchors, SVG references and local resources resolve.
- `/technology-partner` redirects to `/technology-partner/`; direct navigation and refresh work.
- Layouts at 320, 390, 768, 1024 and 1440 pixels have no horizontal overflow.
- Desktop and mobile axe scans pass WCAG A/AA checks with no violations.
- Keyboard skip navigation, service navigation and reduced-motion support pass.
- Contact CTAs reach the on-page form. Required fields and a POST submission were checked with the network request intercepted locally; no message was sent.
- Metadata includes `noindex, nofollow`. Homepage navigation and About links resolve to the landing page; their responsive layouts and accessibility were checked separately.
- Desktop and mobile screenshots were inspected for layout and typography.

These checks do not test message delivery or a live GitHub Pages deployment.

## Deploy

Commit and push these new files to the branch/folder configured in the repository's **Settings → Pages**. The current local branch is `master`; verify the Pages source before publishing. No routing configuration is needed: GitHub Pages serves `technology-partner/index.html` at <https://samkim28.github.io/technology-partner/> and redirects the path without the trailing slash. Once Pages finishes deploying, check direct navigation and refresh on the live URL.

The page deliberately includes `noindex, nofollow` metadata. This requests that search engines avoid indexing the page; it does not restrict access. Remove that tag only when ready for indexing.
