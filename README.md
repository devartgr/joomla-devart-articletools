# DevArt Article Tools for Joomla

Joomla 6 article suite for module positions inside articles, intro styling, editorial utilities, and administrator workflows — without template overrides.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Release](https://img.shields.io/badge/Version-2.3.8-orange)
![License](https://img.shields.io/badge/License-GPLv3-red)

---

## Overview

DevArt Article Tools is a production **package** for Joomla 6 editorial websites: news portals, magazines, publishers, and high-traffic content sites.

The suite ships one shell component, seven child components (including Listings), five plugins, and one administrator module. Positions and Intro still run through the familiar content plugin (`plg_content_devartarticletools`).

Designed for reliability, performance, Joomla-native architecture, and safe coexistence with legacy DevArt products.

---

## Version 2.3.8

DevArt Article Tools **2.3.8** is the current **public** release.

### Highlights in 2.3.8

**Listings**
- Cards layout: choose **1 or 2 columns** (Options, menu, native DevArt Fast Listing tab)
- Default remains **1 column** (same look as before)
- 2-column grid stacks image above text inside each card; small screens always use one column

### From 2.3.7

**Schema**
- Article / NewsArticle / BlogPosting `author` auto-filled: rule → Options default author (global override) → `created_by_alias` → DevArt Authors profile → Joomla user name
- Options: Default author free-text override (no Joomla user required); optional Default author URL
- `Person.url` always set (Authors profile URL → Options URL → site homepage) to avoid Google Rich Results missing-author-url warnings

### From 2.3.6

**Article Photo**
- Output is always the selected size (cover crop): smaller sources are upscaled, larger sources are downscaled
- Auto preview defaults to On
- JPEG EXIF Orientation is applied on the source image before cover crop (mobile portrait/landscape); PNG/WebP and overlays unchanged; EXIF/GPS are not copied into the output JPG

### From 2.3.5

**Recent Articles**
- Default created DESC (period All) uses primary-key id scan even when `idx_devart_state_created_id` exists (avoids FORCE INDEX filesort with `state IN (0,1)`)
- Sparse filters (search/category/tag/featured=1) disable id scan; featured=0 stays on the fast path; author-only keeps id scan with author index hint
- Never FORCE `state_created_id` with category/author filters; single-category uses cat index when present; FORCE hint fail-closed
- Performance hints + intro note that Date descending uses newest IDs for speed
- Recent/Authors optional indexes: `ALGORITHM=INPLACE, LOCK=NONE` with CREATE INDEX fallback
- Permanent delete: one batched images-column reference check per chunk

**Listings + Authors**
- Guest Joomla view cache only for the first page (no entries for `after`/`before`/`limitstart` or arbitrary `tmpl`)

**Hygiene**
- PHP 8.5: remove deprecated `ReflectionProperty::setAccessible()` from installer and tests

### From 2.3.4

**Positions**
- Optional `inside0` module position above the full article image (`onContentBeforeDisplay`; default Off)
- `inside1` / `inside2` unchanged

### From 2.3.3

**Authors**
- Admin list: pagination footer, list limit, searchtools filters (Author group, published status, Joomla user vs virtual)
- Dedicated author menu items SEF to clean aliases (no leftover `?view=author&profile_id=`)

### From 2.3.2

**Listings — native routing**
- Native Category Blog/List menus own public URLs and Itemid
- Optional DevArt Fast Listing on the same menu (`plg_system_devartarticletools_listings`, soft switch)
- Articles always use `com_content` / `ContentRouteHelper` (no custom article router)
- Subcategory pagination stays on the child path under a flagged parent
- Standalone DevArt Category / Multi-category / Tag / Multi-tag menus remain for special lists
- Operator guidance on the Listings dashboard (all locales)

### From 2.3.0

**Listings**
- Keyset pagination for created ordering; multi-category and tag / multi-tag menus
- Large-site query paths (FORCE INDEX with fallbacks; tag map vs content strategies; category visibility without hot-path JOINs)
- SEO: canonical / rel next|prev; subdirectory absoluteUrl fix; empty cursor “back to start”
- Guest listing cache + content-plugin invalidation; strategy counts in TTL group `com_devartarticletools_listings_data`

**Authors / Recent**
- Authors id-keyset + shared ancestor category visibility with Listings
- Content plugin clears Authors + visibility caches with Listings
- Recent / Picker without MySQL `FIELD()`; suite `createQuery()` alignment

**Schema / Open Graph**
- SchemaRuleCache; VisibleArticleLoader bounded fulltext excerpt
- NewsArticle + BlogPosting types (Article-family fields)
- OG locale/canonical notes behind Cloudflare Full Page Cache

**Photo / Social Cards**
- GdMemoryGuard soft checks against PHP `memory_limit` (hard byte/pixel caps unchanged)

**Platform**
- Suite-wide `createQuery()` (no remaining `getQuery(true)`)

Full item list: package `changelog.xml` version `2.3.0`.

### From 2.2.5

**Clean install**
- Recent / Authors load `SchemaIndexProbe` and `MediaPathHelper` via `SuiteShellHelperLoader` when shell PSR-4 autoload is not registered yet (fixes Class not found on Control Panel Recent module)
- Package postflight clears stale `ComponentHelper` / `_system` cache and warns only when child components are truly missing or disabled (fixes false incomplete-install warning and half-empty dashboard)

### From 2.2.4

**Recent Articles**
- Permanent Empty Trash delete continues in automatic chunks of 10 articles per request (avoids Cloudflare 524 while allowing any selection size)
- Unused-image cleanup checks only the images JSON field (not introtext/fulltext HTML LIKE scans) and caps paths per request
- Faster list ACL via Super User / component-level permission short-circuit (avoids per-row article asset checks when not needed)

### From 2.2.3

**Recent Articles**
- Optional delete of unused article images under `images/` when permanently deleting from Trash (Options, default Off; skips files still referenced by other articles)
- Fix: removed private `getRedirectUrlToList()` that conflicted with Joomla 6.1 `AdminController` (Compile Error on unpublish / trash / publish / featured / delete)

### From 2.2.2

**Security**
- Schema JSON-LD encoded with `JSON_HEX_*`
- Authors website/social links limited to http/https/mailto
- Photo / Social Cards media paths confined to `images/`
- Authors / Schema / Open Graph require published categories and matching access

**Performance and Joomla 7 prep**
- Content plugins use WebAssetManager + static `media/` CSS/JS (no inline declarations)
- Canonical article URLs without query/fragment for schema, Open Graph, and Social Share
- Shared `VisibleArticleLoader` with per-request memo for Schema + Open Graph
- Cached `information_schema` index probes (`SchemaIndexProbe`)
- Schema / Open Graph skip the loader when the suite shell component is missing
- Replaced LegacyErrorHandlingTrait `setError` / `getError` with `RuntimeException`

**Recent Articles**
- Control Panel module published on install/update by default (Installer opt-out remains)
- Requires `com_content` manage access; list/module filtered by view levels; per-article edit/state ACL

### From 2.2.1

**Social Share**
- Icons only display mode; color themes; human-readable hub status labels

**Authors / Joomla 7 prep**
- Admin list checkboxes; delete return-type fix; `getInput()` / `UserFactoryInterface`

### From 2.2.0

**Schema**
- Dedicated Schema app with Article / Service / Product / WebPage rules and suite ItemSelect picker

### From 2.1.x

**Core suite**
- Positions / Intro, Article Photo, Social Cards, Recent Articles, Social Share, Authors
- 15 language packs; legacy extensions detected but never silent-uninstalled

---

## Requirements

- Joomla **6.0+**
- PHP **8.3+**
- MariaDB / MySQL

---

## Package Contents

Package ID: `pkg_devartarticletools`

| Extension | Type | Purpose |
|-----------|------|---------|
| `com_devartarticletools` | Component | Suite shell: dashboard, settings, legacy migration |
| `com_devartarticletools_photo` | Component | Article Photo |
| `com_devartarticletools_socialcards` | Component | Social Cards |
| `com_devartarticletools_recent` | Component | Recent Articles |
| `com_devartarticletools_socialshare` | Component | Social Share and Open Graph options |
| `com_devartarticletools_authors` | Component | Authors |
| `com_devartarticletools_schema` | Component | Schema rules and defaults |
| `com_devartarticletools_listings` | Component | Fast category / multi-category / tag listings |
| `plg_content_devartarticletools` | Content plugin | Positions / Intro runtime |
| `plg_content_devartarticletools_socialshare` | Content plugin | Social Share buttons |
| `plg_system_devartarticletools` | System plugin | Article JSON-LD schema |
| `plg_system_devartarticletools_opengraph` | System plugin | Open Graph metadata |
| `plg_system_devartarticletools_listings` | System plugin | Native-menu → Listings HTML swap |
| `mod_devartarticletools_recent` | Administrator module | Recent Articles Control Panel widget |

---

## Installation

Download the latest release:

[`pkg_devartarticletools_v2.3.8.zip`](https://github.com/devartgr/joomla-devart-articletools/releases/download/v2.3.8/pkg_devartarticletools_v2.3.8.zip)

SHA-256: `1a87fd3de029830e7277337ae2dcbf00ca3e7d0c4388451aa0f21718f51bd812`

Install via **System → Install → Extensions**.

Do **not** install the old standalone `plg_content_devartarticletools_v*.zip` on new sites.

### Upgrade from 2.3.x

Install **`pkg_devartarticletools_v2.3.8.zip`** over the previous suite package (or Joomla Update).

### Upgrade from 2.2.x

Install **`pkg_devartarticletools_v2.3.8.zip`** over 2.2.x (or update stepwise via Joomla Update).

### Upgrade from 2.1.x

Install **`pkg_devartarticletools_v2.3.8.zip`** over 2.1.x (or update stepwise via Joomla Update).

### Upgrade from plugin 1.0.3

Install the suite package ZIP once (Extensions → Install, or Joomla Update if offered on the legacy plugin channel).

- Positions / Intro plugin parameters migrate automatically to the suite component
- After the first package install, future updates use Joomla native **package** updates (`pkg_devartarticletools`)
- No manual database fixes are required

If legacy DevArt Article Photo, Social Cards, or Backend Tools are still installed, open **Article Tools → Settings → Legacy Migration** for guidance. Migration is optional and never automatic.

---

## Updates

Updates are **package-only** after the first suite install. The package manifest owns the Joomla update server:

`https://raw.githubusercontent.com/devartgr/joomla-devart-articletools/main/update.xml`

Sites still on plugin-only **1.0.3** may discover the suite package through the legacy content-plugin update channel; the offered download is the same suite package ZIP.

All suite extensions update together as one package.

---

## Perfect For

- News websites and editorial portals
- Magazine and publishing platforms
- Content-heavy Joomla installations
- High-traffic and Cloudflare-powered sites
- Professional Joomla deployments without template overrides

---

## Performance

- Lightweight frontend rendering for Positions / Intro
- No external CSS dependency for core plugin output
- No jQuery or external frontend frameworks
- Joomla cache and CDN friendly

---

## Security

- Joomla ACL on all child components
- Published-state and access-level checks on schema and Open Graph loaders
- CSRF-protected administrator workflows
- GPL open source

---

## Repository Layout

- `source/` — development source (single source of truth)
- `scripts/validate.php` — repository validation
- `scripts/build.php` — validation-first packaging with SHA-256
- `builds/` — generated development packages
- `releases/` — verified release packages
- `update.xml` / `changelog.xml` — Joomla update server files (repo root)
- `docs/` — architecture and release documentation
- `qa/checklist.md` — Joomla QA checklist

---

## Validate and Build

```shell
php scripts/validate.php
php scripts/build.php
```

Repository validation does not replace Joomla runtime QA.

---

## Documentation

- `docs/architecture.md` — suite structure
- `docs/jed-github-archive-flow.md` — GitHub release checklist
- `qa/checklist.md` — installation and functional QA

---

## Integrity (2.3.8)

| | |
|---|---|
| **File** | `pkg_devartarticletools_v2.3.8.zip` |
| **SHA-256** | `1a87fd3de029830e7277337ae2dcbf00ca3e7d0c4388451aa0f21718f51bd812` |

---

## Developer

**Stathopoulos Kostas – DevArt**  
https://devart.gr

GitHub repository:

https://github.com/devartgr/joomla-devart-articletools

---

## License

GNU General Public License version 3 or later.

---

## Disclaimer

This software is provided "as is", without warranty of any kind.

DevArt shall not be held liable for any damages, data loss, downtime, security issues, or other problems resulting from the use or misuse of this software.

Users are responsible for testing in their own environment and maintaining proper backups before installation or upgrades.

Always test on a staging environment before using in production.
