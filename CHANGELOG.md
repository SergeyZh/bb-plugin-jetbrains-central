# Changelog

## 0.1.4 — 2026-12-03

- Fixed Central credits in Provider usage, the context card, and the banner with Central 2.11+, which switched `central limit --json` to snake_case keys. Both the new and the previous key styles are accepted.

## 0.1.3 — 2026-11-12

- The **Work provider profiles (JSON)** setting is now a multi-line field, and its default value is indented.
- Documented how to show Fable 5.2 in Claude Code JetBrains Air and how reloading affects running threads.

## 0.1.2 — 2026-11-03

- Fixed vertical alignment of Central credits when they are the only item in the thread context banner.
- Added the **Show credits in banner** setting (`showCreditsInBanner`), enabled by default. Changes apply immediately and affect only the banner; context card and Provider usage credits remain available.
- Added tests for banner visibility with the setting enabled and disabled, including preservation of context card credits.
