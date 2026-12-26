# Changelog

All notable changes to instancepage are documented here.

Since v26.10.23 this project uses [Date Versioning](https://datevers.ing) (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used Semantic Versioning.

## v26.12.25-1

### Added

- **`tests/sitemap.sh`**, which CI runs. It checks that `sitemap.xml` and the `/sitemap/` page list exactly the pages in `scripts/build-sitemap.py`, that every page's footer links "Boring Legal Stuff" and "Sitemap", that `robots.txt` allows all crawlers and names the sitemap, and that no live page says noindex. It also checks the local dev server keeps itself out of search results

### Fixed

- **"Boring Legal Stuff" and "Sitemap" in every footer.** Only the home page linked them; the changelog, the legal pages and the sitemap page now do too
- **The local dev server stays out of search results.** Every response now says `noindex, nofollow` (an `X-Robots-Tag` header and a robots meta tag in each page), and its `/robots.txt` allows crawling without naming the sitemap. The live site is unchanged. It also redirects `/sitemap` to `/sitemap/`, as GitHub Pages does

## v26.12.25

### Added

- **Checking in Safari's engine (WebKit)** in `CONTRIBUTING.md`: how to open the dev server in GNOME Web, a Safari-like browser on the same engine, under WSL on Windows

### Fixed

- **`dev-server.sh` under WSL.** It took the Windows `php74` from the Windows PATH, which can't serve a Linux folder, so every page failed. Under WSL it now skips Windows programs and uses Ubuntu's own PHP
- **Shell scripts keep LF line endings** in every checkout (a new `.gitattributes`), so `dev-server.sh` and `commit.sh` also run under WSL or Linux from a Windows checkout. A Windows checkout could turn them to CRLF, and bash then refuses to start them

## v26.11.17

### Added

- **RUNN1 (Germany) gets the wrapper too.** The Deploy wrapper workflow now also copies `wrapper/index.html` to RUNN1, the new server in Germany, and checks `https://runn1.servers.de.stux.cloud/` serves it. RUNN1 has its own deploy key (`DEPLOY_KEY_RUNN1`), which can only write into its Stux.Cloud wrapper folder.

## v26.11.15-1

### Added

- **A `staging` branch.** Changes now go `test` → `staging` → `main`, each through a pull request. `commit.sh` and `commit.bat` refuse to run on `staging` as well as `main`, and after tagging they print the push and both `gh pr create` commands. CI also runs on pushes to `staging`. `CONTRIBUTING.md` has a new "Branches and going live" section, and the README's Versioning section describes the flow

## v26.11.15

### Added

- **`--lan`** for `dev-server.sh` and `dev-server.bat`: the local server listens on every interface (`0.0.0.0`) instead of only `127.0.0.1`, so a phone or another device on the same network can open it, and it prints the address to open for each of this machine's IPv4 addresses (usually the `192.168.x.x` one). Without `--lan` it stays on `127.0.0.1` only. The README and `CONTRIBUTING.md` describe it

## v26.11.13-1

### Changed

- The registered office on the Imprint now ends in "England, United Kingdom": **124 City Road, London, EC1V 2NX, England, United Kingdom**

## v26.11.13

### Changed

- Stux Group Ltd's registered office is now **124 City Road, London, EC1V 2NX, England** on the Imprint page (`legal/imprint.html`), replacing the old Mildenhall address. The company number (13160574) and "registered in England and Wales" are unchanged

## v26.11.07-1

### Added

- `LICENSE`, stating the repository is not licensed for reuse or redistribution

### Changed

- The licence is now **All rights reserved**: the README's License section no longer says the project is open source and available for use and modification

## v26.11.07

### Added

- **The wrapper is in the repo and deploys itself.** `wrapper/index.html` is the small page each Stuxedo server's Stux.Cloud address serves (for example mixr2.servers.fi.stux.cloud); it frames instancepage.stux.cloud full-screen. The new **Deploy wrapper** workflow copies it to all seven servers once CI passes on a push to `main`, then checks each address serves it. It deploys only the commit CI tested, and only while that's still the tip of `main`. Each server has its own deploy key, restricted on the server to writing into `/var/www/instance-stuxcloud` (served through the symlink `/var/www/html/index.fallback.html`), and its host key is pinned. Before, the wrapper was only copied by hand when a server was set up

### Changed

- The GitHub Pages deploy leaves `wrapper/` out of the site, and the site tests skip it

## v26.11.06

### Added

- A `test` branch. Work happens there, and changes reach `main` only through a pull request from `test` that needs CI to pass and is reviewed and merged by Leo. Release commits and tags are made on `test`

### Changed

- `README.md` describes the page as what it is, the landing page on a Stux.Cloud instance, instead of a coming-soon page, and gains a **Tests** section. Its **Local preview** section moved up from below the footer
- The README footer's Stux.Cloud and Stuxedo icons follow GitHub's light or dark theme (`icon-light`/`icon-dark` from each brand's media CDN) instead of using their GitHub avatars
- `CONTRIBUTING.md` gains the Stux.Cloud logo, says the legal pages live in this repo (`legal.html` and `legal/`; it said they were external), and its closing note moved to the end
- CI runs on pushes to `test` as well as `main`
- The README's Versioning section and a new **Branches** section in `CONTRIBUTING.md` describe the `test` branch, and `commit.sh`/`commit.bat` suggest pushing to `test`

## v26.10.26

### Security

- CI uses Node.js 24 instead of the end-of-life Node.js 20, which has no fix for the Brotli decoder vulnerability CVE-2026-111497

## v26.10.23-1

### Added

- A Discord link preview: every page except the 404 page carries a `discord:component-embed` in its `<head>` (pre-built JSON, kept under Discord's 3,000-byte limit) showing what this server page is, in Stux.Cloud's colours with its icon. The Open Graph fallback is unchanged
- A full favicon set at the site root: `favicon.ico` (16, 32 and 48 px), `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` and `site.webmanifest`, all made from Stux.Cloud's own icon, and the matching tags in every page's `<head>`
- `tests/site.sh`, which checks every embed is valid JSON under 3,000 bytes with no stray `$1`, that the 404 page has none, that the favicon files exist at the right sizes, and that every `<head>` carries the tag set
- `.htmlvalidate.json` relaxes `valid-id` so the validator accepts the embed's required `discord:component-embed` id
- The local dev server (`dev-server.sh` / `dev-server.bat`) serves `site.webmanifest` as `application/manifest+json`, as GitHub Pages does

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v3.0.5
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## v3.0.5

### Changed

- The favicon follows the browser's light or dark theme: the deep icon (`icon-dark.png`) on light and the bright one (`icon-light.png`) on dark, straight from the brand's media host, so a brand colour change is just a new file there
- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## v3.0.4

### Changed

- The favicon follows the browser's light or dark theme: the deep icon (`icon-dark.png`) on light and the bright one (`icon-light.png`) on dark, straight from the brand's media host, so a brand colour change is just a new file there
- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## v3.0.3

### Fixed

- The footer's copyright line had a second, hidden copy of the © icon inside its screen-reader text; it's gone, leaving the visible icon and a plain "©" for screen readers. Nothing changes on screen

## v3.0.2

### Changed

- The footer no longer says "Stux.Cloud is operated by Stux Group Ltd."; that belongs on the Imprint, which still says it. The copyright line names Stux.Cloud ("© 2026 Stux.Cloud. All rights reserved.") instead of Stux.Group

## v3.0.1

### Fixed

- The light/dark choice was saved in the browser under `stuxedo-theme`, a name left over from the Stuxedo page this one was built from; it's now `stuxcloud-theme` on every page, and the Cookies Policy names it correctly. A theme picked before this update resets to the system setting once

## v3.0.0

### Changed

- Rebranded from Stux.Cloud's two-tone green to the single teal `#07878e`, which reads at about 4.1:1 on both the dark and light themes. Every green accent, gradient stop, floating-particle shade and site-banner accent is now `#07878e`; the dark and light backgrounds and text shift from green-tinted to teal-tinted (`#031d1e`, `#e6feff`, `#eef2f2`); button hover is a slightly brighter `#0a9ea6`
- The logo, icon and favicon pick up the new teal Stux.Cloud assets automatically from `global.media.stux.cloud`
- README links the archived earlier designs: [instancepage-v1](https://github.com/StuxCloud/instancepage-v1) (the original blue design); [instancepage-v2](https://github.com/StuxCloud/instancepage-v2) (the two-tone green design)

## v1.3.2

### Changed

- The footer's copyright year is worked out automatically: the start year alone in the first year, then START–CURRENT

## v1.3.1

### Changed

- The copyright line reads Stux.Group instead of Stux Group Ltd

### Fixed

- The footer's Created-with icons are optically sized, so the heart no longer looks bigger than the code and coffee icons

## v1.3.0

### Added

- A dev-mode banner, the shared Stux site banner, shown on every page while `dev-server.sh`/`.bat` runs; `?banner=soon,maintenance,site` previews the other banner types locally, and production never shows one (`assets/site-banner.css`, `assets/site-banner.js`, `assets/site-banners.js`, `assets/dev-mode.js`)
- A "Created with love / code / coffee by Stux.Cloud" line in the footer of every page
- `/sitemap` (an HTML page in the site's layout listing every page) and `sitemap.xml`, committed as static files and regenerated with `python scripts/build-sitemap.py` (`lastmod` comes from each page's last git commit); `robots.txt` points at it and the footer links to it

### Changed

- `dev-server.sh`/`.bat` serve the site the way GitHub Pages does (`/changelog` for `changelog.html`, the 404 page for missing paths) through `.github/dev-router.php`, turn DEV_MODE on by default (`--no-dev-mode` to preview production), and run on PHP 7.4 like the other Stux projects (`PHP_BIN`, `php74`, or `%LOCALAPPDATA%\Programs\PHP\7.4`, with a warning otherwise)
- The copyright symbol in the footers is an icon, with a visually hidden "©" so screen readers still read it

### Removed

- The "Powered by Stuxedo" badge in the footer: this page is served by GitHub Pages (see `CNAME`), not by Stuxedo hosting

## v1.2.0

### Added
- A "Boring Legal Stuff" legal hub (`legal.html` + `legal/`: privacy, terms, cookies, imprint, disclaimer, opt-out), matching the Stuxedo instance page

### Changed
- `changelog.html` now sorts each release's `###` sections into a fixed order — Added, Changed, Fixed, Removed, Security, Deprecated — at render time, rather than trusting the order `CHANGELOG.md` lists them in; unknown section types go last
- Changelog type badges now use the fixed family palette — Added `#2ecc71`, Changed `#3ba7ff`, Fixed `#ffa64d`, Removed `#ff4d4d`, Security `#b06bff`, Deprecated `#8a8a94` — as tinted badges (coloured text on a light tint of the same hue), with darker variants of each for the light theme

### Fixed
- The footer's "Boring Legal Stuff" link pointed at `https://stux.cloud/legal`, which returns a 404 — it now opens this page's own legal hub

## v1.1.3

### Fixed
- The footer's changelog/version link (and other footer links) turned accent-purple once visited — `a:visited` carries a pseudo-class, giving it higher CSS specificity than the plain `footer a` selector meant to keep footer links muted, so it kept winning regardless of source order. Every affected footer link now also styles `footer a:visited` explicitly.

## v1.1.2

### Fixed
- The header tagline still read the old "Powered by Stuxedo" line instead of the current org-wide tagline, "Powering everything, quietly & securely", used on the other Stux.Cloud pages (soonpage, maintenancepage). The "Powered by Stuxedo" hosting badge lower on the page is unrelated and unchanged.

## v1.1.1

### Fixed
- GitHub Pages was using the legacy branch-deploy build system, which can silently stop auto-deploying with no error recorded anywhere (discovered on SeasonalOverlaysLibrary — its live site served stale content for over an hour with no visible failure). Switched to GitHub Actions-based Pages deployment (`.github/workflows/pages.yml`), making every deploy an ordinary, observable CI run instead.

## v1.1.0

### Added

- Self-hosted Exo 2, Barlow and Inter font files under `assets/fonts/`, replacing the Google Fonts CDN link
- `changelog.html`, which fetches and renders `CHANGELOG.md` at runtime
- A version indicator in the footer, next to the existing "Boring Legal Stuff" link, fetched live from `VERSION.md`
- Cross-origin `postMessage` title sync, so a page embedding this one in an iframe can mirror this page's `<title>`
- A custom `404.html` error page

## v1.0.7

### Added
- Stux.Cloud's slogan, "Powering everything, quietly & securely!", added to `README.md`.

## v1.0.6

### Fixed
- `README.md`'s License section named `Stux.Group` (a brand, not a legal entity) as the copyright holder — corrected to `Stux Group Ltd`.

## v1.0.5

### Fixed
- `README.md`'s and `index.html`'s own Stux.Cloud logo/favicon (separate from the Stux.Group brand icon already fixed in v1.0.4) still pointed at the old `media.stux.cloud/global/logo.png` (and `/icon.png`) host — corrected to `https://global.media.stux.cloud/logo.png` and `/icon.png`

## v1.0.4

### Fixed
- `README.md`'s Stux.Group brand icon URL had a leftover duplicated `/global/` path segment (`global.media.stux.group/global/icon.png`) — corrected to `https://global.media.stux.group/icon.png`

## v1.0.3

### Changed
- `CONTRIBUTING.md`'s general contact address changed from `contact@stux.cloud` to `hello@stux.cloud`, matching the convention used across other Stux.Group brand repos

## v1.0.2

### Changed
- `README.md`'s footer/brand-attribution block updated to the new two-line format (Built & Maintained by Stux.Cloud, Hosted by Stuxedo / Stux.Cloud is a part of the Stux.Group brand of businesses), replacing the older single-line disclaimer and the redundant separate "Made by Stux.Cloud" line

## v1.0.1

### Added
- The Stux.Group icon now appears inline next to the "part of the Stux.Group Brand of Companies" line in `README.md`, alongside the existing Stux.Cloud logo

## v1.0.0

### Added
- `VERSION.md`, `CHANGELOG.md`, and `CONTRIBUTING.md`
- A `commit.sh`/`commit.bat` pair that reads the version from `VERSION.md` and tags the release accordingly
- A `dev-server.sh`/`dev-server.bat` pair to serve the page locally without hand-configuring a static server
- A "Boring Legal Stuff" footer link on the instance page, pointing to `https://stux.cloud/legal`
