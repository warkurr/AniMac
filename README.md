<div align="center">
  <img src="Assets/Logos/AppIcon-1024.png" width="120" height="120" alt="AniMac app icon" />
  <h1>AniMac</h1>
  <p><strong>A fast, native macOS desktop &amp; menu bar client for <a href="https://anilist.co">AniList</a>.</strong><br />Crafted from scratch with SwiftUI &amp; AppKit — zero Electron, zero telemetry, zero bloat.</p>

  <p>
    <a href="https://github.com/warkurr/AniMac/releases/latest"><img src="https://img.shields.io/github/v/release/warkurr/AniMac?label=release&color=0A84FF&style=flat-square" alt="Latest Release" /></a>
    <img src="https://img.shields.io/badge/macOS-14.0%2B-1D1D1F?style=flat-square&logo=apple&logoColor=white" alt="macOS 14.0+" />
    <img src="https://img.shields.io/badge/arch-Universal%202%20(Apple%20Silicon%20%26%20Intel)-5856D6?style=flat-square" alt="Universal 2" />
    <img src="https://img.shields.io/badge/languages-7-34C759?style=flat-square" alt="7 Languages" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-Freeware-0A84FF?style=flat-square" alt="Freeware License" /></a>
    <a href="https://ko-fi.com/warkurr"><img src="https://img.shields.io/badge/Ko--fi-Support%20AniMac-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white" alt="Support AniMac on Ko-fi" /></a>
  </p>

  <p>
    <a href="https://github.com/warkurr/AniMac/releases/latest"><strong>⬇ Download Latest .dmg</strong></a>
    &nbsp;·&nbsp;
    <a href="#screenshots">Screenshots</a>
    &nbsp;·&nbsp;
    <a href="#features">Features</a>
    &nbsp;·&nbsp;
    <a href="#installation">Installation</a>
    &nbsp;·&nbsp;
    <a href="CHANGELOG.md">Changelog</a>
    &nbsp;·&nbsp;
    <a href="SECURITY.md">Security &amp; Privacy</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/warkurr/AniMac/issues">Report a Bug</a>
  </p>
</div>

---

## Screenshots

<table>
  <tr>
    <th width="50%" align="center">Discovery (Home · Dynamic Ambiance)</th>
    <th width="50%" align="center">Personal Library</th>
  </tr>
  <tr>
    <td><img src="Assets/Screenshots/discovery.png" alt="Discovery (Home · Dynamic Ambiance)" /></td>
    <td><img src="Assets/Screenshots/library.png" alt="Personal Library" /></td>
  </tr>
  <tr>
    <th align="center">Media Detail &amp; Inline Tracking</th>
    <th align="center">Global Search &amp; Tag Filters</th>
  </tr>
  <tr>
    <td><img src="Assets/Screenshots/detail.png" alt="Media Detail &amp; Inline Tracking" /></td>
    <td><img src="Assets/Screenshots/search.png" alt="Global Search &amp; Tag Filters" /></td>
  </tr>
  <tr>
    <th align="center">Sakura Ambiance (Light Mode)</th>
    <th align="center">Appearance &amp; Window Ambiances</th>
  </tr>
  <tr>
    <td><img src="Assets/Screenshots/theme_sakura.png" alt="Sakura Ambiance (Light Mode)" /></td>
    <td><img src="Assets/Screenshots/settings.png" alt="Appearance &amp; Window Ambiances" /></td>
  </tr>
  <tr>
    <th align="center">Menu Bar Companion (Light &amp; Dark)</th>
    <th align="center">Personal Statistics</th>
  </tr>
  <tr>
    <td><img src="Assets/Screenshots/menubar.png" alt="Menu Bar Companion (Light &amp; Dark)" /></td>
    <td><img src="Assets/Screenshots/statistics.png" alt="Personal Statistics" /></td>
  </tr>
</table>

---

## Features

### Personal Library & Tracking
- **Two-Way AniList Sync** — Seamless OAuth 2.0 synchronization for your anime and manga lists with instant optimistic `+1` episode/chapter updates.
- **Flexible Views & Search** — Switch between grid and table layouts, customize visible sidebar sections, preserve private entries, and filter across romaji, English, native titles, and synonyms.
- **All 5 AniList Score Formats** — Full support for `100-point`, `10-point decimal`, `10-point`, `5-star`, and `3-point smiley` scoring.

### Menu Bar Companion & Notifications
- **Live Airing Radar** — Lightweight macOS menu bar popover showing upcoming countdowns, episodes-to-catch-up badges, one-click `+1` progress, and adaptive popover sizing.
- **Native Background Integration** — Launch at Login (`SMAppService`), optional Dock icon hiding, background sync, and adjustable Liquid Glass styling.
- **Desktop Airing Notifications** — Native macOS notifications when new episodes of your watching or planned anime air, with configurable lead time and `animac://` deep links.

### Media Details, Discovery & Global Search
- **Inline Hero Tracking & Poster Lightbox** — Edit status, progress, and score directly from the hero banner, inspect cover art in a full-window blurred lightbox, and browse cast, staff, and relations.
- **Where to Watch** — Country-specific legal streaming availability on anime detail pages via JustWatch and AniList links, with automatic macOS region detection and manual country switcher.
- **Discovery & Global Search (`⌘F`)** — Explore trending, seasonal, upcoming, and top-rated charts, or run paginated search across anime, manga, characters, and staff with genre and 430+ localized AniList tag filters.

### Statistics, Demo Mode & Native Craft
- **Personal Statistics** — Clean visual breakdown of watch time, episodes, chapters, score distributions, and favorite genres.
- **Built-in Demo Mode** — Try the full interface with sample anime, manga, and statistics right away — no AniList account required.
- **Lightweight & Multilingual** — Universal 2 binary (`arm64` & `x86_64`), offline cache, zero third-party SDKs, automatic in-app updates, and instant restart-free switching across **7 languages** (English, French, Spanish, European Portuguese, Dutch, German, and Italian).

---

## Installation

### Option 1 — Homebrew (Recommended)

```bash
brew install --cask warkurr/tap/animac
```

To upgrade later via Homebrew:

```bash
brew upgrade --cask animac
```

### Option 2 — Direct Download (`.dmg`)

1. Download **`AniMac.dmg`** from the [**Latest Release**](https://github.com/warkurr/AniMac/releases/latest).
2. Open **`AniMac.dmg`** and drag **`AniMac.app`** into your **`Applications`** folder.
3. *(Optional)* Verify the download integrity using **`AniMac.dmg.sha256`**:
   ```bash
   shasum -a 256 -c AniMac.dmg.sha256
   ```

> [!NOTE]
> **First launch on macOS (Gatekeeper) / Premier lancement sur macOS**
>
> Because AniMac is distributed independently outside the Mac App Store without an Apple Developer ID notarization certificate, macOS Gatekeeper asks for confirmation on the first launch:
> - **English:** Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to *AniMac* — or run `xattr -cr /Applications/AniMac.app` in Terminal.
> - **Français :** Ouvrez **Réglages Système → Confidentialité et sécurité**, descendez en bas de la page et cliquez sur **Ouvrir quand même** à côté d'*AniMac* — ou exécutez `xattr -cr /Applications/AniMac.app` dans le Terminal.

### Automatic Updates

AniMac includes a built-in updater (**Settings → About → Check for Updates**) that checks GitHub Releases, verifies the `.dmg` SHA-256 checksum and code signature, and installs updates in one click.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :------: | ------ |
| `⌘1` | Discovery / Home |
| `⌘2` | My Anime |
| `⌘3` | My Manga |
| `⌘4` | Statistics |
| `⌘F` | Global Search |
| `⌘R` | Refresh Library |
| `⌘,` | Settings |

---

## Privacy & Security

- **Zero telemetry & zero ads** — No tracking, no analytics, and no intermediate backend servers.
- **Encrypted local storage** — Your AniList OAuth token is encrypted at rest with **AES-256-GCM** inside `~/Library/Application Support/AniMac/` (`0700`/`0600` owner-only permissions).
- **Minimal entitlements** — Only requests outbound network access (`com.apple.security.network.client`).

See [**SECURITY.md**](SECURITY.md) for the full list of endpoints and vulnerability disclosure instructions.

---

## Feedback & Support

- **Bugs & feature requests:** Open an issue on the [**Issue Tracker**](https://github.com/warkurr/AniMac/issues/new/choose).
- **Security vulnerabilities:** Report privately via [**GitHub Security Advisories**](https://github.com/warkurr/AniMac/security/advisories/new).

AniMac is free to download and use without ads or telemetry. If it makes tracking your anime & manga more enjoyable, you can support ongoing development on Ko-fi:

<a href="https://ko-fi.com/warkurr"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support AniMac on Ko-fi" /></a>

---

## Disclaimer

AniMac is an independent, unofficial third-party client and is not affiliated with, endorsed by, or partnered with AniList, AniChart, or JustWatch. All trademarks, logos, and media data belong to their respective owners.

## License

Copyright © 2026 [@warkurr](https://github.com/warkurr). All rights reserved.

AniMac is proprietary software distributed free of charge for personal use. See [LICENSE](LICENSE) for full terms.
