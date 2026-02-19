# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Version suffixes: `w` = website (HTML pages), `g` = Google Apps Script.

## [Unreleased] — 2026-02-19 17:13:23 EST

### Added
- `2026-02-19 16:15:58 EST` — Complete website revamp of PFC Associates (D.C. Police & Fire Clinic) in `live-site-pages/index.html`: modern single-page design with fixed navigation, hero section, stats bar, about/partnership section, 6 service cards, mission statement, confidentiality & ethics policies, 13-item FAQ accordion, quick links grid, bulletin section, Dr. Brownlee memorial, clinic hours & crisis resources, and footer. All original content preserved with image placeholders for manual replacement

### Fixed
- `2026-02-19 17:13:23 EST` — Fix version polling infinite reload loop when URL contains a hash fragment (e.g. `#faq`). The `basePath` derivation now strips both `?` and `#` before resolving the version file URL

Developed by: ShadowAISolutions


