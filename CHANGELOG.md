# Changelog

All notable changes to Home Page are documented in this file.

The project follows [Semantic Versioning](https://semver.org/).

## [1.0.3] - 2026-12-05

### Fixed

- Servers that already have a description (community servers) are now queued for the preview too, so their online count is loaded instead of staying at 0.
- The preview is loaded even when server descriptions are hidden in settings.

### Changed

- One direct `/guilds/{id}/preview` request per server comes first; the other ways are fallbacks only. This cuts requests per server from up to 4 to 1, so Discord rate limits are hit less often.
- A rate limit (429) from that request now pauses the queue and retries the same server instead of being ignored.

## [1.0.2] - 2026-12-05

### Fixed

- Online counts no longer show 0 for servers whose cached profile has a description but no presence count: the preview is fetched in that case.
- Online counts from server profiles (`online_count` / `onlineCount`) are recognised.
- The online count from the server preview now takes priority over client stores, which only know partial counts for servers whose member list was not opened.

## [1.0.1] - 2026-07-06

### Fixed

- Direct Messages now open correctly from the native sidebar and desktop notifications while the Home dashboard is visible.

## [1.0.0] - 2026-07-05

### Added

- Native-style Home dashboard opened from Discord's Direct Messages area.
- Native Direct Messages sidebar integration and selected Home state.
- Server search and sorting controls.
- Favorite Servers with drag-and-drop ordering.
- Recent Servers with automatic or fixed display counts and clearable history.
- Expandable Discord server folders.
- All Servers grid with icons, descriptions, online counts, and member totals.
- Separate unread and mention indicators and filters.
- In Voice and On Stage activity filters.
- Optional voice participant previews on server cards.
- Cached server descriptions with manual refresh support.
- Settings grouped into semantic sections with Discord-style switches.
- Support for Discord Light, Ash, Dark, and Onyx/Midnight themes.
- Compatibility handling for native window controls and third-party plugin popovers.
- Local persistence for settings, favorites, recent servers, and cached descriptions.

### Requirements

- BetterDiscord.

[1.0.1]: https://github.com/volocyuha/BetterDiscord-HomePage/releases/tag/v1.0.1
[1.0.0]: https://github.com/volocyuha/BetterDiscord-HomePage/releases/tag/v1.0.0
