# Тяма (Tiama): website

Static website for the Тяма app (English name: Tiama), served by GitHub Pages from `main`. No build step.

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

The app is called «Тяма» in Ukrainian and Russian text and "Tiama" in English text. Technical identifiers (repository name, bundle id `ua.servicefinder.app`, domains) keep the old name.

The browser tab title is set from each section's `<h1>`, prefixed with the app name in that language. The favicon is `favicon.png` (plus `apple-touch-icon.png`), made from the app icon.
