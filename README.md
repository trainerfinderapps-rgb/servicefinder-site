# GrandFix: website

The GrandFix website now lives on the company domain, at https://findinolab.com/grandfix/, in the repository `trainerfinderapps-rgb/trainerfinder-site` (folder `grandfix/`). Make every change there.

The pages in this repository only redirect old links (`trainerfinderapps-rgb.github.io/servicefinder-site/...`) to the same page on findinolab.com, keeping the language hash. Static, served by GitHub Pages from `main`, no build step.

| Page | File |
| --- | --- |
| Landing | `index.html` |
| Privacy Policy | `privacy.html` |
| Terms of Service | `terms.html` |
| Support | `support.html` |
| Account deletion | `delete-account.html` |

Each file holds three language sections, switched by the URL hash: `#uk` (default), `#ru`, `#en`.

## Editing rules

**Every wording change must be made in all three languages (uk, ru, en) in every affected file.** If you change a fact such as the contact email or the effective date, update it everywhere.

The app is called GrandFix (Latin letters) in all three languages; earlier names Service Finder and «Тяма» are no longer used. Bundle id is `com.grandfix.app`, contact email grandfix@findinolab.com. The repository name keeps the old name.

The browser tab title is set from each section's `<h1>`, prefixed with the app name in that language. The favicon is `favicon.png` (plus `apple-touch-icon.png`), made from the app icon.
