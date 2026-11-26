# My Personal Module — 3IN1

**Version:** 1.0.0  
**Target:** Shadowrocket on iOS  
**Apps:** Locket, Spotify, YouTube  
**Owner:** You

An original, privacy-first starter project. It is not based on or dependent
on another maintainer's repository.

## Structure

- `My-Personal-Module.sgmodule` — combined starter module
- `Modules/01-Locket.sgmodule` — Locket-specific module template
- `Modules/02-Spotify.sgmodule` — Spotify-specific module template
- `Modules/03-YouTube.sgmodule` — YouTube-specific module template
- `Rules/privacy-and-ads.list` — conservative shared rules
- `Scripts/README.md` — policy for future scripts

## v1.0 functionality and limits

- Includes a small set of common advertising/measurement domain rules.
- Includes separate templates for the three selected apps.
- Does not use MITM, remote JavaScript, or inspect credentials.
- Does not fake Locket Gold, Spotify Premium, YouTube Premium, receipts,
  or any other paid entitlement.
- Locket filter, widget, and video behavior is not modified yet. These need
  app-version-specific verification and must use supported settings/features.
- Domain-based ad blocking is imperfect; some services use shared domains for
  ads and normal content. Avoid blocking guessed API, login, playback, or CDN
  endpoints.

## Install

1. Save `My-Personal-Module.sgmodule` to the iPhone Files app.
2. Open Shadowrocket and import the local module from its Modules/Configuration
   area (labels can differ by app version).
3. Enable it and test Locket, Spotify and YouTube individually.
4. If an app malfunctions, disable the module and remove/review the last rule.
5. No HTTPS MITM certificate is required for this starter.

## Publish to your own GitHub

1. Create a private repository named `My-Personal-Module`.
2. Upload the contents of this folder.
3. Replace `YOUR-GITHUB-USERNAME` in the metadata.
4. Commit changes and keep a ZIP backup for every stable version.
5. For remote import, use the repository's GitHub Raw URL only after publishing.

Example:
`https://raw.githubusercontent.com/YOUR-GITHUB-USERNAME/My-Personal-Module/main/My-Personal-Module.sgmodule`

## Security

- Never commit account tokens, cookies, credentials, or private subscription URLs.
- Do not share raw traffic logs without redacting identifiers and query strings.
- Review every domain rule before release.
- Keep local ZIP backups; GitHub ownership does not replace backups.

## Versioning

- `v1.0.x`: fixes and documentation
- `v1.x.0`: verified new features or rules
- `v2.0.0`: breaking changes

## License

Copyright (c) 2026 You. All rights reserved.
