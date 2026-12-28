# AGENTS.md

Rules for human contributors and automated coding agents working in this repository.

## Project overview

- Zero-build static Progressive Web App (PWA) hosted on GitHub Pages.
- Core files: `index.html`, `sw.js`, `manifest.json`, and `icon.svg`.
- No bundler, package manager, or install step is required.

## UI & PWA conventions

- Arabic (`ar`, RTL) is the default language and direction.
- Mobile-first responsive layout supporting both light and dark modes (`color-scheme: light dark` and `@media (prefers-color-scheme: dark)`).
- **Service Worker cache:** Whenever `index.html` or any static asset changes, bump `CACHE_NAME` in `sw.js` (currently `'coop-hub-v17'`) so installed PWAs refresh cleanly.
- **iOS PWA external links:** Always use native `<a href="..." target="_blank" rel="noopener noreferrer">` elements instead of `window.open(...)` for external URLs to avoid iOS standalone white-screen overlays.

## Public repository security rules

- **This repository is public.** Never commit personal PII, email addresses, phone numbers, credentials, tokens, private contact lists, or sensitive application data here.
- Private runtime data belongs in a separate private repository loaded client-side via a user-supplied GitHub PAT stored only in browser `localStorage`.

## Communication

- Be direct, candid, and concise. Report exact checks performed and any limitations plainly.
