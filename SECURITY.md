# Security Policy

## Supported Versions

| Version | Supported |
| ------- | --------- |
| `0.4.x` | :white_check_mark: |
| `<= 0.3.x` | :x: |
| `<= 1.1.0` (legacy) | :x: |

## Security & Privacy Model

- **Direct HTTPS communication only**: AniMac connects directly over HTTPS to official upstream services with no intermediate backend, telemetry, or analytics:
  - **AniList GraphQL API & CDN** (`https://graphql.anilist.co`, `https://s4.anilist.co`) for library sync, discovery, search, and media metadata.
  - **JustWatch GraphQL API & CDN** (`https://apis.justwatch.com/graphql`, `https://images.justwatch.com`) solely when viewing an anime detail page to fetch regional legal streaming availability (title and region code only; no user credentials are ever sent).
  - **GitHub Releases API** (`https://api.github.com/repos/warkurr/AniMac/releases/latest`) for optional update checks and SHA-256 verified `.dmg` downloads.
- **Encrypted local token vault**: Your AniList OAuth 2.0 access token is encrypted at rest using **AES-256-GCM** inside your user-scoped `~/Library/Application Support/AniMac/` directory (`0700` directory permissions, `0600` owner-only file permissions, symlink guards, and atomic writes). It never leaves your Mac except to authenticate requests to AniList.
- **Minimal entitlements**: The application bundle only requests `com.apple.security.network.client`.

## Reporting a Vulnerability

If you discover a security vulnerability in AniMac, please report it privately via [GitHub Security Advisories](https://github.com/warkurr/AniMac/security/advisories/new) rather than opening a public issue.
