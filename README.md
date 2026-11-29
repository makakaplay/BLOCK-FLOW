# BLOCK FLOW

Source of truth for the BLOCK FLOW game. Target release: 5.1 Universal PWA, based on 5.0 Definitive Edition.

## Distribution
The Pages workflow deploys the complete web-only release from `BLOCK_FLOW_PWA.zip` in the repository root. It deliberately does not publish a placeholder when the game archive is absent. Enable GitHub Actions as the Pages source in Settings > Pages if necessary.

## Compatibility contract
- iPhone and iPad, portrait and landscape; support iPad resizing and multitasking.
- Android and desktop browsers; fixed gameplay viewport, scroll only in menus.
- Preserve the complete game (12 themes, 6 modes, audio, animations, local statistics and backups).
- Offline after the initial successful asset cache; keep existing save format and avoid forced updates during active play.
- Use relative resource URLs for project Pages. Do not commit signing keys, tokens, passwords or other private material.
- Update this repository for subsequent releases. Test orientation changes, touch, resource loading, offline startup and save recovery before releasing. Distinguish browser emulation from real iOS testing.

## Current status
Repository initialized; the release archive must be uploaded before Pages can deploy the game. No public game URL has been verified yet.
