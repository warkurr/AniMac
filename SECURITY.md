# Security Policy

## Supported Versions

| Version | Supported |
| ------- | --------- |
| `0.5.x` | :white_check_mark: |
| `<= 0.4.x` | :x: |
| `<= 1.1.0` (legacy) | :x: |

## Security & Privacy Model

- **Direct HTTPS communication only**: AniMac connects directly over HTTPS to official upstream services with no intermediate backend, telemetry, or analytics:
  - **AniList GraphQL API & CDN** (`https://graphql.anilist.co`, `https://s4.anilist.co`) for library sync, discovery, search, and media metadata.
  - **GitHub Releases API** (`https://api.github.com/repos/warkurr/AniMac/releases/latest`) for optional update checks and SHA-256 verified `.dmg` downloads.
- **Local token storage**: Your AniList OAuth 2.0 access token is stored in your user-scoped `~/Library/Application Support/AniMac/` directory (`0700` directory permissions, `0600` owner-only file permissions, symlink guards, and atomic writes). It never leaves your Mac except to authenticate requests to AniList. The file is encrypted with AES-256-GCM, but its key is stored in the same directory: this keeps the token out of plain-text searches and copies of the vault alone, and does **not** protect it from another program running under your macOS account.
- **Hardened Runtime, no App Sandbox**: builds from `0.5.1` (build `11`) use the Hardened Runtime. AniMac is not sandboxed: its in-app updater must replace the application itself.
- **Not notarized by Apple**: AniMac is not signed with an Apple Developer ID, so macOS cannot vouch for its origin and asks for confirmation on first launch.
- **Updates**: downloads come only from the official GitHub repository and are checked against their published SHA-256 and announced version. From `0.5.1` (build `11`), they must also carry a valid Ed25519 signature made with a key kept off GitHub; an unsigned or wrongly signed update is refused.

## Reporting a Vulnerability

If you discover a security vulnerability in AniMac, please report it privately via [GitHub Security Advisories](https://github.com/warkurr/AniMac/security/advisories/new) rather than opening a public issue.
