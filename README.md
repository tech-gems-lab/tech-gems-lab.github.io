# tech-gems-lab.github.io

Public policy pages for the tools published by Tech Gems Lab, served by GitHub Pages at <https://tech-gems-lab.github.io>.

| Page | URL |
|---|---|
| Index | <https://tech-gems-lab.github.io/> |
| Shelfmark Privacy Policy | <https://tech-gems-lab.github.io/shelfmark/privacy.html> |
| Shelfmark What's new | <https://tech-gems-lab.github.io/shelfmark/whats-new.html> |

<img src="shelfmark/logo.svg" alt="Shelfmark logo" width="48" height="48">

Shelfmark was called Save2Notion until December 2026; the old `save2notion/` pages now redirect to `shelfmark/`. The Shelfmark logo and favicon are `shelfmark/logo.svg` and `shelfmark/icon128.png`, copied from `public/icons/` in the Shelfmark repository.

The Shelfmark privacy policy URL is the one declared in the Chrome Web Store Developer Dashboard. Its text is kept in sync with `store/privacy-policy.md` in the Shelfmark repository.

Each tool gets its own folder. Static HTML with one shared stylesheet; no build step. Edit a file, commit, and GitHub Pages republishes. Privacy questions go to this repository's issues, so no personal email is published.

The Shelfmark What's new page is built from `store/whats-new.md` in the Shelfmark repository with `npm run store:whats-new`; it lists only versions published to the Chrome Web Store.
