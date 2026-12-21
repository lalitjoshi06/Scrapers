# Changelog

## 2025-12-21

### Added
- Added `en_Torrent/torrentclaw.json` (TorrentClaw) torrent scraper.
- Added `direct_link/hdhub.json` (HDHub) direct-link scraper.
- Added `direct_link/hypr.json` (Hyper) direct-link scraper.
- Added `direct_link/pencaimov.json` (PencariMovie) direct-link scraper.

### Changed
- Moved HDHub, Hyper, and PencariMovie scrapers from `en_DebridOnly/` to `direct_link/` and renamed them to `*_Direct-Link`.
- Updated `sample/scrapers.json`: replaced `en_Torrent/kickass.json` with `en_Torrent/torrentclaw.json`; updated group 5 to reference the new `direct_link/` scraper locations.
- Updated `sample/nodebrid.json` to include the new direct-link scrapers.

### Removed
- Removed `en_DebridOnly/maxrls.json` (max-rls).
